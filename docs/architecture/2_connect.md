---
sidebar_position: 2
---

# Connect mode

As shown in the diagram below, both computers can connect to the same cluster network using `kubevpn connect`, enabling
them to access cluster resources locally.

KubeVPN creates a bidirectional network tunnel between the local machine and the Kubernetes cluster. All IP traffic
(TCP, UDP, ICMP) flows through a TUN device on the client, gets encapsulated over TCP, and is forwarded via
`kubectl port-forward` to a traffic manager pod running a userspace network stack (gVisor).

## Architecture

```text
┌────────────────────────────────────────────────────────────────────────┐
│ Local Machine                                                          │
│                                                                        │
│  ┌────────┐    ┌──────────────┐    ┌────────────┐    ┌──────────────┐ │
│  │  App   │───►│  TUN Device  │───►│  Client    │───►│ port-forward │ │
│  │(curl..)│    │ (utun/tun0)  │    │  Engine    │    │ (TCP tunnel) │ │
│  └────────┘    └──────────────┘    └────────────┘    └──────┬───────┘ │
└─────────────────────────────────────────────────────────────┼──────────┘
                                                              │
                                                  kubectl port-forward
                                                              │
┌─────────────────────────────────────────────────────────────┼──────────┐
│ Kubernetes Cluster                                          │          │
│                                                             ▼          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Traffic Manager Pod (kubevpn-traffic-manager)                   │   │
│  │                                                                  │   │
│  │  ┌──────────────┐   ┌──────────────┐   ┌──────────────────────┐│   │
│  │  │  TCP Server  │──►│ Gvisor Stack │──►│  TCP/UDP Forwarder   ││   │
│  │  │ (port 10801) │   │ (userspace)  │   │ (dial real service)  ││   │
│  │  └──────────────┘   └──────────────┘   └──────────────────────┘│   │
│  └─────────────────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────────────────┘
```

A **single traffic-manager process** in that pod owns all cluster-side coordination:

- the VPN endpoint and per-client gVisor data plane;
- the xDS control plane and DHCP address allocation;
- the built-in DNS server;
- aggregate component health and lifecycle supervision;
- route and Service discovery streamed to clients; and
- desired attachment publication and derived per-node xDS configuration.

For proxy, run, sync, and explicit Service targets, the manager publishes desired state for the
[node-boundary traffic agent](12_node_agent.md). It does not modify source workloads or trigger source rollouts.

## Key Features

- Uses the `gVisor` userspace network stack to access Kubernetes `service-cidr` and `pod-cidr` networks
- The traffic manager's packet-forwarding process needs neither `Privileged: true` nor cap `NET_ADMIN`
- Node-agent interception has a separate privileged DaemonSet requirement (see [Node-boundary traffic agent](12_node_agent.md))
- Supports connecting to multiple clusters simultaneously
- Full DNS resolution for Kubernetes service names
- Supports SOCKS5 proxy mode (`--socks`) for nested VPN cases

## Dual Daemon Architecture

KubeVPN uses a dual-process architecture, and the two local daemons hold **different session
types** (not one struct with a mode flag):

- **User Daemon** (unprivileged, control plane): Handles SSH jump, traffic-manager
  create/upgrade, file sync, health checks, and connection-state persistence. For `proxy`/`leave`,
  it publishes desired attachment and rule state through the traffic manager's gRPC API; the shared
  node-agent reconciles host interception (see [Proxy mode](3_proxy.md)). Holds a `ConnectOptions`
  (a.k.a. `ControlSession`).
- **Root Daemon** (root privileges, data plane): Manages TUN device creation, TUN IP
  allocation, routing-table operations, DNS configuration, port forwarding, and the **local gVisor
  stack attached to the TUN device**. This local stack is distinct from the traffic manager's
  cluster-side per-client gVisor stacks. Holds a `DataSession`.

The two daemons communicate via gRPC over Unix sockets. This local user/root split is independent of the single
cluster-side traffic-manager process.

### Server-side route & service discovery

The client no longer runs its own cluster-wide pod/service informers. The traffic manager
watches pods and services (scoped to the workload namespace) and pushes the aggregated pod
CIDRs and service records to the client over the gRPC `WatchNamespaceRoutes` stream; the
client feeds them into the route table and DNS. If the manager is too old or lacks the RBAC
for it, the client degrades to CIDR-only routing (the cluster pod/service CIDRs already cover
routing).

![connect_gvisor.svg](img/connect_gvisor.svg)

## Detailed Architecture

![connect_arch.svg](img/connect_arch.svg)
