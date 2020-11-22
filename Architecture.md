The document describes the current architecture of the Biomage Single Cell analysis pipeline. It contains an architecture diagram and describes what each of the components does.

# Architecture Diagram
![Architecture Diagram](https://github.com/biomage-ltd/developer-docs/blob/master/architecture_diagram.png)

# Components

All main code components are: the UI, the API and the resources needed by workers are deployed via a CI/CD pipeline set up in Gitlab. The EKS cluster, the databases and the SNS topic are deployed via cloudformation templates.

UI

The user interface is written in React and uses the Ant Design component framework and ready components from Vitessce. It communicates with the API via http requests (fetch cell sets) or events (give me an embedding for clusters X and Y).

API

The API is written in Node.js and uses Express, a web application framework with very good support for event-driven applications. The API does “simple” tasks itself (tasks that do not require significant memory resources and only need the data from Dynaomdb) or submits “heavyweight” tasks (tasks that involve manipulation of the Anndata file) to the worker. Task submission to the worker happens by pushing the respective task to the SQS queue associated with the worker. The task is defined in a json format. The API also handles the creation of the worker and the SQS queue by using the Javascript AWS SDK (for the queue) and the Kubernetes API (for the worker).The API receives the results of the completed tasks from the SNS topic and sends them back to the UI using a web socket event.

Worker

The worker is a python module that listens on an SQS queue and picks up work from it. The work involves various data analysis and machine learning tasks like data processing, computing embeddings, etc. The first time when the worker receives a task, it downloads the relevant Anndata file from S3 and loads it in memory. Because Anndata files are usually big, we have set up the worker infrastructure to include nodes that have enough memory. In that way, once the worker has the contents of the Anndata file loaded in memory, it can use them for any subsequent tasks. 

We have one worker per Anndata file. Each worker has its own SQS queue it listens to. 

Deletion of Worker resources is taken care of by the Kubernetes cluster and happens after the worker hasn’t received any tasks for “a while” (currently set for 20 minutes).

SNS

This is an AWS managed publish-subscribe topic. Multiple workers connect to this topic and send the results of their finished tasks to it. The API receives these results without the need to poll for them. We haven’t set the SNS topic yet.

SQS

SQS is an AWS managed FIFO queue. It gets deployed dynamically by the API and gets deleted by a resource cleaner that is running in our AWS account.

DynamoDB

This is a key-value store that holds state, for example cell sets. We don’t have a particular schema of what and how will get stored in that database. We need it, because we don’t want to use the Anndata files as a data store.

S3 bucket

This bucket holds all Anndata files available for analysis.

