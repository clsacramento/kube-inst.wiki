# Talk proposal

## Live demo for the beginners
Basically take the demo part from the workshop, make it fit in 30 minutes presentation and do a live demo.
Risk is: demo may not work because of network or something.
May be too basic so there might be competitors... But we can still submit...

### Abstract
If you've been meaning to take a look at Kubernetes but haven't had the chance to get your hands dirty yet, then this session is for you. Learn about some of the coolest Kubernetes features and how to perform basic operations whilst watching a live demo. The presentation will include an overview of Kubernetes and its architecture. Features which will be shown/demonstrated are:
- Creating an app from the Dashboard
- Kubernetes CLI overview
- Self healing
- Scaling - manual and automatic
- Rolling updates
- Assigning Pods to Nodes


## Kubernetes Federation
sounds more like an exciting topic but will require some work on our side. Should not be too difficult as I already tested the federation between Azure and Google... If we could run that on 1.8 we could show pods being deployed according to conditions that you specify like price performance of the cloud provider.

### Abstract
Have you ever bought the idea of an Hybrid Cloud that would allow you to run your workload anywhere and you ended up confused and not finding a way to implement it? Cloud burst, high availability, multi-cloud, all so nice, but how do you do it in practice? Fear no more, Kubernetes Federation is what you've been looking for.

Kubernetes Federation makes it easy to manage multiple clusters. Federation provides the ability to keep resources in multiple clusters in sync. For example, you can ensure that the same deployment exists in multiple clusters. 
In this session we will show how to setup kubernetes federation to interconnect to kubernetes clusters running in different clouds. Then we will show how to use federation for the following scenarios:
- Run the backend and the frontend of an application in different clouds but managing them from a single control plane
- Improve fault tolerance by spreading an application across two clouds.
- Scale your application to deal with increased load by using resources from a different clouds (cloudburst)
- Schedule workload to an specific cloud based on cloud provider conditions such as price, performance, capabilities

### Federation abstract v2

Hybrid Cloud is awesome, but running applications across multiple clouds can be difficult. Features like Cloud bursting, high availability, federation etc. require highly skilled technical experts to deploy and manage - wouldn’t it be great if there was a tool that could help? Fear no more, Kubernetes Federation is what you've been looking for. 

Kubernetes Federation makes it easy to manage and synchronise multiple clusters, enabling businesses to efficiently and cost-effectively deploy and manage applications across cloud providers and physical data centers.

In this session we will show how to setup Kubernetes Federation to interconnect Kubernetes clusters running in different clouds and  also demonstrate how to use Federation for the following scenarios:
- Run the backend and frontend of an application in different clouds whilst managing them from a single control plane
- Improve fault tolerance by distributing an application across two clouds
- Scale your application to deal with increased load by using resources from a different clouds (cloudburst)
- Schedule workload to an specific cloud, based on cloud provider conditions such as price, performance, capabilities


## Deep-dive on something
Select one kubernetes topic and present deep dive showing everything with a lot of details, for example:
### RBAC
how to configure, how to use, main options etc...
### Configmpas and secrets
how to use, options, best practices, etc...
### Scaling and resource allocations
Show a lot of stuff about scheduling, give details about the behaviors to expect...
Investigate about the custom metrics, advanced parameters, pod affinities etc.


# Ignite talk proposal

## How to dockerize an application (basic)

##