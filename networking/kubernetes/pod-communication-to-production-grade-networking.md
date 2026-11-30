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
