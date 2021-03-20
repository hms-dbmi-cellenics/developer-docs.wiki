Cellscope Infrastructure
========================

Biomage Cellscope is a single-cell RNA sequencing data analysis platform that is served in a Software-as-a-Service manner. As such, we use and embrace the [cloud-native](https://en.wikipedia.org/wiki/Cloud_native_computing) development paradigm in order to provide our users with a scalable, resilient, and highly available service to the greatest extent possible.

Design paradigms
----------------

We try to abide by the a set of paradigms when designing Biomage infrastructure. You can see this reflected in the architecture we currently have as well as the direction in which future development goes. When designing a new piece of infrastructure for Biomage, we have found it easy to narrow down potential options by observing a few key considerations. Make sure you observe the following paradigms, in order from most to least important.

The Cellscope technology stack should:

* __be AWS-native__: Engineering work at Biomage is done by a small team of engineers, bioinformaticians, managers, and other professionals. We have really good in-house knowledge of Amazon Web Services. In order to scale a platform to the extent we want to, we need everyone to write code instead of managing complex infrastructure. As such, infrastructure should be native to AWS unless it is absolutely unavoidable. AWS has a rich set of native tools that should be suitable for most tasks. When multiple AWS-native tools meet requirements, choose the one that is fully managed and requires the least configuration. For example, prefer [DynamoDB](https://aws.amazon.com/dynamodb/) over[DocumentDB](https://aws.amazon.com/documentdb/).

* __be cloud-native__: When no AWS tool meets the requirements, or they need to be augmented in a custom way, the infrastructure should be cloud-native. As a good rule of thumb, it should be able to be deployed using a container orchestrator like Kubernetes and provide high availability, scalability, and resiliency out of the box while it is deployed.

* __use what's popular__: If in doubt, use the tool that most people use. Tools with larger, active, vibrant communities have better support, with an extensive knowledge base available on the internet. It is better to use a more popular and less technologically advanced solution than one with fewer users that meet your requirements perfectly.

* __put user experience first__: Existing tools will often have bad performance or unacceptable drawbacks when it comes to serving an interactive application with large data sets. When choosing a piece of infrastructure, remember to understand the needs of the user and put their needs first. It is better to design a system that is more complicated but provides a better experience for the end user in a critical part of the system.

* __come together nicely__: The paradigms above already encompass this somewhat: AWS-native, clud-native and popular tools are often easy to integrate and work with, but sometimes different tools integrate with existing infrastructure in a better, more coherent way. If this happens, use the technology that will integrate better into the existing system.

