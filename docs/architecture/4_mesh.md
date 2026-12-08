---
sidebar_position: 3
---

# Proxy with service mesh

As shown in the diagram below, `User A` and `User B` use the `kubevpn proxy` command to proxy the same service `authors`
respectively:

- User A: `kubevpn proxy deployment/authors --headers user=A`
- User B: `kubevpn proxy deployment/authors --headers user=B`

When the `authors` service in the cluster receives traffic:

- Traffic with `user: A` in the `HTTP header` will hit `User A`'s local computer.
- Traffic with `user: B` in the `HTTP header` will hit `User B`'s local computer.
- Traffic with unmatched headers returns to the original `authors` workload in the cluster.

Envoy is the data plane and the traffic manager provides its xDS control plane. Both users share the same
[node-boundary traffic agent](12_node_agent.md) on each affected node; the source workload is not modified or rolled.

## Multi-user OwnerID and header rules

Each desired rule carries the caller's OwnerID, header matcher, TUN endpoints, and port mappings:

- Rules from different OwnerIDs with different headers coexist on the shared workload and node-agent.
- Re-proxying with the same OwnerID updates that owner's rule instead of duplicating it.
- A different OwnerID attaching with identical headers takes over that header match.
- Header-specific matches are ordered before an empty-header catch-all, so one user's full proxy does not shadow another
  user's header rule.
- Leaving removes only the caller's rule and derived routing state; other users remain attached.

A client TUN-IP change is applied through an xDS update (TCP + UDP) with no source workload restart. A proxy without
`--headers` uses the same path with an empty-header catch-all over every declared port.

## Node-agent interception (privileged)

The traffic manager publishes the desired attachment and derived per-node configuration. The node-agent then reconciles
marked host-network-namespace `PREROUTING` DNAT rules before `KUBE-SERVICES`, sending each original pod IP/container
port (or explicit Service ClusterIP/ServicePort) to a direct Envoy listener.

Envoy routes matching headers—or the empty-header catch-all—to the corresponding user's TUN IP. Unmatched traffic goes
to the explicit original endpoint, preserving normal workload or Service behavior.

This interception requires the privileged node-agent DaemonSet with host PID and host network-namespace access; it does
not create per-workload proxies or change workload controllers.

```shell
kubevpn proxy deployment/authors --headers user=A
```

![mesh.svg](img/mesh.svg)
