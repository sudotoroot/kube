# kube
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

  
