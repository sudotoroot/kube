# kube Notes


Learning K8s


Docker 
Container 

Docker vs Kubernetes : 


Docker --> Container platform
Kubernetes --> Container orchestration platform



Containers are ephemeral in nature --> Short life - Die and revive anytime





**Problems with Docker container platform:**

  **Single host**  --> relies on one single host
  
  **Auto Healing** --> the capability of the platform to automatically detect and remediate failed containers, pods, or nodes to maintain a desired system state
 
  **Auto scaling** --> the automated adjustment of cluster resources—pods and nodes—to meet demand, ensuring application performance while minimizing costs
  
 **Enterprise level support** --> doesnt support Load balancer / firewall / etc


**How K8 overcomes these problems:**
  
 **Single host**  --> By default Kubernetes is a cluster (Group of nodes) - Master, Node architecture. So if there is any problem with one node, k8 will spinup the pods automatically on another node
 
  **Auto Healing** --> Replication controller (old name) / Replica set (new)  , using yaml or HPA (horizontal pod scaler ) feature will auto scale
  
  **Auto scaling** --> K8 will Control & Fix damage

  **Enterprise level support** --> Enterprise level container orchestration platform





Commands:
docker run 


Similar to java requires Java runtime to run java. Container requires "container run time" --> Docker runtime component is "Docker Shim"



Master 
Worker 

In prod, we will have multiple master and multiple worker

Request always goes through control plane (Master)

The smallest level of deployment is nothing but POD

POD is a wrapper over container 

Kubelet is responsible for running and maintaining pod.

Container run time examples:  docker shim, containerd, crio or any other container runtime.

Kube Proxy: Provides Networking, IP address, load balancing



Components of a Worker nodes:
   1. Container Run time ---> provides execution environment, responsible for running your container 
   2. Kube Proxy ---> Networking, generating IP address, load balancing
   3. Kubelet ---> responsible for creation of the PODS, ensures pod is always in running state if not it will take necessary action using control plane.



Control Plane : 
whether pod has to create on node1 / node2 /node3

API server: Takes requests from extenal world. Component basically exposes the kubernetes core compononet. Takes all incoming request. Who decides the information/

Scheduler: Responsible for scheduling POD / Resources of your kubernetes. Who acts on the information

etcd: Key value store. backing store of entire cluster information as key value pair.

controller manager: replica set maintains the state of kubenete

cloud controller manager: 



controller examples: Replica Set is

 ===================================================================
**CONTROL PLANE ( Brain of the cluster ):**

**Kube-API Server :**
       The front door to the cluster
       All commands (Kubectl, UI, CI/CD Tolls) talk to the API Server
       Validates and process requests 
       Takes requests from external world

**ETCD:**
    A Distributed Key Value store
    Stores all cluster data ( Configs/Secrets/State)
    Critical for backups and recovery

**Kube-Scheduler:**
    Decides which node on a pod should run
    Considers resources, constraints, affinity/anti-affinity,taints, etc

**Kube-Controller Manager:**
     Runs controllers that keeps the cluster in desired state.
     Ex: Node controller, Replicaset controller, Job Controller

**Cloud Controller Manger:**
      Integrates with cloud provider (AWS/Azure/GCP)
      Manages load balancers, volumes, node lifecycle.

 ===================================================================
**DATA PLANE ( runs on every worker node ):**

  **Kubelet:**
         Agent running on each node
         Ensures pods are running as defined.
         Talks to API Server

  **Container runtime**: 
    Runs container ( ex: Containerd, CRIO )
    Pulls images, starts/stops containers

**Kube-Proxy:**
     HAndles networking and service discovery
     Manages iptables, rules for traffic routing

 
























   

  
