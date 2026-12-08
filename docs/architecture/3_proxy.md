---
sidebar_position: 3
---

# Proxy mode

As shown in the diagram below, the user runs `kubevpn proxy deployment/authors` to intercept the workload's inbound
traffic on the local computer. Traffic to the `authors` workload's declared container ports can therefore be routed to
the local application.

Proxying a resource also connects to the cluster network automatically. Start the application locally and wait for
inbound traffic.

## How it works

1. Connect to the cluster network (same as connect mode).
2. The user daemon sends the desired attachment to the traffic manager over gRPC (`ProxyInject`). The manager records
   the workload identity, Pod-declared ports plus any `--portmap`-added ports, OwnerID, optional headers, and port
   mappings without modifying or rolling the source workload.
3. The manager resolves the target pods and publishes per-node direct-listener assignments. The shared
   [node-boundary traffic agent](12_node_agent.md) installs marked host-network-namespace `PREROUTING` DNAT rules for
   the original pod IP/container port and directs that traffic to its local direct Envoy listeners.
4. Envoy applies the xDS rules:
   - **without `--headers`** — every request on each attached declared or `--portmap`-added container port is forwarded
     to your machine over the tunnel; other undeclared ports are not attached and continue to the real app;
   - **with `--headers k=v`** — only matching requests go to your machine. Unmatched traffic returns to the explicit
     pod IP/container port (or Service ClusterIP/ServicePort for an explicit Service target), and multiple users can
     proxy the same workload with different headers.
5. Because the routing target lives in the derived Envoy xDS config, a client TUN-IP change is picked up automatically
   (TCP + UDP) with **no source workload restart**.
6. `--portmap` can add container ports to the attachment and map attached container ports to different local listening
   ports without changing the explicit origin return path.

"VPN-only" proxy (no `--headers`) is this same node-agent path with an empty-header catch-all rule; there is no separate
attachment mechanism.

```text
Proxy intent → traffic manager desired state → node-agent host DNAT → direct Envoy listener
                                                                    ├─ match   → user TUN → local app
                                                                    └─ no match → explicit original endpoint
```

![proxy.svg](img/proxy.svg)
