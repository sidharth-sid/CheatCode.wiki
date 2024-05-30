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

