# Supervisor Management, Frontend, and Workload IP Ranges

When enabling the Supervisor, you need to plan for **3 IP ranges**:

- Management Network
- Workload Network
- Frontend (VIP) Network

---

## Management Network

This is the network used by the Supervisor Control Plane VMs. It needs a total of **5 IPs**:

- 3 IPs for the control plane nodes
- 1 floating IP for the load balancer
- 1 IP reserved for cluster upgrades

### What is the Supervisor Control Plane?

The vSphere Supervisor control plane is essentially a Kubernetes management layer built directly into VMware ESXi hosts. Think of it as the master cluster that oversees vSphere Pods, TKG clusters, and VMs. It runs as three control plane VMs and works alongside vSphere DRS to handle resource allocation — letting developers interact with infrastructure using standard Kubernetes APIs.

**Key things to know:**

| Aspect | Details |
|---|---|
| **Also known as** | Supervisor Cluster, vSphere IaaS control plane, TKGS control plane |
| **What it does** | Monitors process states, maintains cluster config, handles API requests |
| **Core components** | etcd (state storage), kube-apiserver (API access), kube-scheduler (pod placement) |
| **Networking requirement** | Needs a dedicated LB — either HAProxy or NSX Advanced Load Balancer |


### Where do the Management Network IPs come from?

Typically from a VDS port group and subnet you configure on your network. Alternatively, you can pull them from an NSX Overlay T1.

You'll have two options for IP assignment:

- **DHCP**
- **Static** ← recommended for production


## Frontend (VIP) Network

This is the entry point into your Kubernetes clusters. It acts as the front-facing interface that external clients use to reach Kubernetes services running on the Supervisor, and handles communication between users and the TKG clusters under it.

IPs for this network are typically handed out by a load balancer — one of:

- AVI
- HAProxy
- NSX

You'll need to define a dedicated IP range for this.

---

## Workload Network

The Supervisor Workload Network is a dedicated networking component — usually a distributed port group on a vSphere Distributed Switch (VDS) — that provides connectivity for Tanzu Kubernetes clusters, VMs, and container workloads running under the Supervisor Cluster. It segments Kubernetes traffic at the namespace level, keeping it isolated from other traffic.

**Key things to know:**

| Aspect | Details |
|---|---|
| **Purpose** | Connects containerized apps, TKG clusters, and VMs within vSphere Namespaces |
| **Primary Workload Network** | The designated network for Kubernetes control plane VM connectivity |
| **Infrastructure requirement** | All hosts in the Supervisor Cluster must be on the same VDS |
| **Load Balancing** | Handled via NSX Advanced Load Balancer (Avi) or HAProxy |