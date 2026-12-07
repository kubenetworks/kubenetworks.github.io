---
sidebar_position: 4
---

# Proxy with gVisor service mesh

As shown in the diagram below, `User A` and `User B` use the `kubevpn proxy` command to proxy the same service `authors`
respectively:

- User A: `kubevpn proxy deployment/authors --headers user=A`
- User B: `kubevpn proxy deployment/authors --headers user=B`

When the `authors` service in the cluster receives traffic:

- Traffic with `user: A` in the `HTTP header` will hit `User A`'s local computer.
- Traffic with `user: B` in the `HTTP header` will hit `User B`'s local computer.
- Unmatched traffic in the `HTTP header` will hit the original `authors` service in the cluster.

The principle is to use Envoy as the data plane and the traffic manager as its xDS control plane. As with workload mesh,
the client publishes desired state and interception runs on the shared
[node-boundary traffic agent](12_node_agent.md).

## gVisor forwarding and explicit Service attachment

For an explicit Service target such as `service/authors`, the manager publishes the Service identity and a direct
listener assignment for its original ClusterIP/ServicePort—for example, `172.21.5.157:9080`. On each affected node, the
agent installs an exact host `PREROUTING` DNAT rule to that direct Envoy listener.

Envoy sends matching-header traffic to the selected user's TUN IP. Unmatched traffic returns explicitly to the same
Service ClusterIP/ServicePort, so kube-proxy/IPVS still performs normal Service routing. The Service's `targetPort`,
selector, and endpoints are not rewritten.

This path applies to clients accessing the Service ClusterIP or name. Direct pod-IP interception uses the workload
attachment described in [Proxy with service mesh](4_mesh.md).

```shell
kubevpn proxy service/authors --headers user=A
```

The traffic manager's gVisor userspace packet-forwarding path is unprivileged, but that does **not** remove the
node-agent's privileged host-interception requirement. There is no Fargate or workload-sidecar fallback for clusters
that cannot run the privileged node-agent DaemonSet.

![gvisor-mesh.svg](img/gvisor-mesh.svg)

## Per-client gVisor stack (data plane internals)

The gVisor data plane is designed around three goals: **session continuity** (a dropped tunnel connection must not kill
in-flight gVisor TCP sessions like SSH/SCP), **client isolation** (one slow client must not stall other clients), and
**liveness independence** (data-plane congestion must not starve heartbeat probes and trigger false reconnects).

### Per-client stack (manager side)

Each client — identified by its TUN IP — gets an **independent gVisor stack** on the traffic manager, whose lifetime is
the client session rather than an individual connection. A data-connection drop only removes that connection from the
routing table; the client's gVisor TCP state (sequence numbers, window, congestion) survives, so the session resumes
when the data connection reconnects. One slow client can only stall its own stack; other clients are unaffected.

```text
Client A (1 data + 1 control connection) ─┐
                                          ├→ Stack-A (lifetime: client A session) → TCPForwarder → cluster
Client A reconnects ──────────────────────┘

Client B (1 data + 1 control connection) ─┐
                                          ├→ Stack-B (lifetime: client B session) → TCPForwarder → cluster
Client B reconnects ──────────────────────┘

Inter-client (A→B): direct forwarding via RouteHub (no manager-side gVisor stack involved)
```

A stack is created on the first cluster-bound packet from a new client IP and torn down after a grace period (3×
heartbeat cycle ≈ 180 s) once that client's data connection is gone — long enough to cover a brief network glitch or
laptop sleep, short enough to reclaim memory from genuinely disconnected clients.

### Control / data plane separation (client side)

The client opens one business/data connection and a separate control connection to the server. Concurrent business flows
share the single data connection; this does not limit the client to one application flow.

| Connection | Prefix | Server behavior |
|---|---|---|
| Data connection (×1) | raw IP → inject into gVisor stack | route-registered, carries all user traffic |
| Control connection (×1) | control frame (heartbeat ICMP) | not route-registered, handles heartbeat replies independently of data congestion |

Heartbeats travel on the dedicated control connection, so even when the data connection is congestion-blocked the
heartbeat still flows and the liveness watchdog does not misjudge the tunnel as dead. Data packets use **blocking**
channel sends instead of silent drops, so backpressure propagates to OS TCP rather than triggering RTO exponential
backoff stalls. All outbound packets go directly to the single data connection.
