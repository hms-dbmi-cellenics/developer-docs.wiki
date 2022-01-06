# How to upgrade EKS cluster version

Guide: https://docs.aws.amazon.com/eks/latest/userguide/update-cluster.html

**Requirements**: The Kubernetes minor version of the managed and Fargate nodes in your cluster must be the same as the version of your control plane's current version before you update your control plane to a new Kubernetes version.

## Steps

1. Go to aws/eks dashboard.
2. Click update cluster and wait for it to finish.
3. Run `eksctl upgrade nodegroup --name=nodegroup-post-scaling-x86-v2 --cluster=biomage-production --kubernetes-version=1.19`.
   a. You can get the nodegroup name with: `aws eks list-nodegroups --cluster-name=biomage-production`
   b. The kubernetes version should be the one you just upgraded to.
4. At this point, all the cluster nodes should be upgraded to the new version but the fargate nodes probably will not. Fargate nodes will updated automatically when they are empty. However, pods using them will prevent that from happening. In staging, you can just delete nodes but **do not delete them in production** because it will cause user pipelines / workers to fail suddenly.
