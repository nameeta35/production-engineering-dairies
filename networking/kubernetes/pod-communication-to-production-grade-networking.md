**Working title : Networking for an e-commerce app**

In this article, I want to understand Kubernetes networking fundamentals by deploying a real-world application and progressively evolving its architecture to handle increasing traffic and availability requirements.

Rather than looking at Kubernetes networking components in isolation, I'll follow how application requests travel between services, Pods, worker nodes, and eventually Kubernetes clusters.

**The scenario: Building an e-commerce application**
We'll use a simplified e-commerce application with three services.

|Service | Responsibility |
| --- | --- |
|Frontend	| Handles incoming user requests |
|Checkout |	Processes customer orders |
|Inventory	| Checks product availability |

The objective is to deploy these services in Kubernetes and progressively evolve the infrastructure into a scalable app with below SLA's:

-1,000+ Requests per second
- 99.9% availability target
- Multi-node Distributed workloads
-Multi-cluster Production architecture

Let's start by understanding how two Pods communicate within a Kubernetes node, explore the underlying Linux networking components, and gradually introduce the networking capabilities required as our application grows.

**Pod to Pod Communication through Linux components**

The host node's Linux kernel handles the networking mechanism through below components, while a pod only sees a simple virtual interface (eth0). 

|Component | Responsibility |
| --- | --- |
|iptables and nftables|	Linux firewall and packet rules |
|conntrack	| keeps track of network connections and their state |
|MTU — Maximum Transmission Unit |	MTU is the maximum size of a packet that can be transmitted over a network link without fragmentation at that layer.A common Ethernet MTU is 1500 bytes.|
|BGP — Border Gateway Protocol | It helps routers exchange information about which IP networks they can reach and which paths to use to reach them.|

Now's trace how a request travels from one pod to another through these linux components.

Let's have one pod per service 
- Frontend pod: `10.1.1.10` on Worker Node 1
- Inventory pod: `10.1.2.20` on Worker Node 2
- Checkout pod: `10.1.2.30` on Worker Node 2