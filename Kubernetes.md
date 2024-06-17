# Why need Kubernetes, when we have Dockers?
1. Docker containers have ephemeral storage, meaning they are short lived. Example example, if there are 100 containers in a single hosts, when one  of the containers has a burst in memory, all the other containers are affected, and the Linux kernel might decommission some containers to accommodate the burst. This is not an ideal scenario.
2. No auto-healing in Docker containers. Suppose a container is killed, it doesn't restart itself without manual intervention. There are 100's of reasons that can bring down a container, so a DevOps engineer who is handling 1000's of containers might not be able to monitor it.
3. No load Balancer and auto-scaling facility to handle the incoming requests when there is a spike.
4. Minimalist platform with one host and no enterprise level support (standards) like Load balancer, Firewall, scaling, API gateways.

## How Kuberenetes Solves the above problems
1. By default Kuberenetes is a cluster (group of nodes). So have a master-node architecture. So don't have to deal with sharing resources like memory, CPU, I/O Buffers as they are multiple instances.
2. Controls or Fix the Damage by roll=out a new container
3. Replication Controller has ability to scale manually using a rule set in deployment YAML or BY HPA (Horizontal Pod Auto Scaler) does auto scaling.
4. Enterprise level container Orchestration Platform

# Kubernetes Architecture
https://media.licdn.com/dms/image/D4E22AQF72k_FdedzEA/feedshare-shrink_800/0/1718286569361?e=1721260800&v=beta&t=pMhXmJ_06bweOecnfPCed9uUP80HhsvX5nC8TqKr-Wk
Two Levels
1. Control Plane(Master): API server, etcd, scheduler, CCM
2. Data Plane (Worker): Kubelet, Proxy, Container Runtime 

For an application to run in containers, we need a runtime. For example a Java Application needs a Java runtime. In docker we call such a container runtime as DockerShim. And in Kubernetes for container runtime, they can either use DockerShim, cri-o, or containerd.
Kubelet: ensures that pod is running; on finding a faulty pod communicates the damage to another component 
Kube-Proxy: used for networking, it allocates ip address for pods, default load balancing capabilities.

API server: exposes kubernetes to the external world, and also decides which to which node pod has to deployed
Scheduler: responsible for scheduling the pod on to a node server when the API server says to do so
etcd: key-value store, stores all the metadata and cluster information
Controller manager: Replica set controller which does the scaling
Cloud Control Manager: Utility for managing kubernetes based on the cloud provider example amazon EKS, azure AKS . On premise doesnt need this component.

# Pods
Definition of how to run a container. In pod.yml, we will have scripts to run the container image like the port, memory, etc.
So this abstracts the commands as specification in pod.yml. A pod can be single container or multiple containers.
In Kuberenetes, we deal with YAML files as it is a declarative/standard enterprise approach, unlike Docker containers. So the YAML file contains docker commands in specification form like port, volume , network information

## Why we put group of containers in one pod?
As a sidecar or init container config. (service mesh). Suppose you have an application container which is dependent on other container example API gateway rules for load balancing. 
They will have shared networking, shared storage, they can talk to each other localhost
Pod is wrapper for container so pod will have the clusterip assigned by kube-proxy.

# Kubectl
command line for kubernetes

# Kubernetes Deployment
Pod can only run containers or multiple containers based on YAML.
Pod cannot do auto healing or scaling capabilities. Deployment does this for Kuberenetes. Instead of deploying a pod if you deploy a deployment , it will create a deployment resource and also an intermediate resource called replica set (Kuberenetes controller), which actually creates the pod
I deployment manifest YAML file we will say the replica count .
As a replica set is a Kuberenetes controller, it always ensures there are two controllers, even if one container gets deleted or damaged.It maintains the desired state and actual state.

# Kubernetes Service
* Load Balancing
* Service Discovery
* Expose the App to World
if there is no service in k8s, when we have auto scaling, new pods are created which will have anew ip address. So the IP addresses of pods are never constant or reliable to access the pod application. So what we implement is the Kubernetes service, which creates a service namespace through which the requests are directed to the respective pods using a Load balancer provided by the Kube-proxy.
K8sservice does service discovery, so whenever ip changes due to scaling or auto-healing, it tracks the change by looking the labels & selectors. labels are in deployment.yaml manifest.

* Cluster IP: Pods are accessible only within cluster.
* NodePort : Inside organization, people who have worker node ip address access or VPC access  
* Load Balancer: External world
