---
sidebar_position: 6
---

# Run mode

As shown in the figure below, `User A` and `User B` use the `kubevpn run` and `kubevpn proxy` commands respectively to
develop the same service `authors`:

- User A: `kubevpn run deployment/authors --headers user=A`
- User B: `kubevpn proxy deployment/authors --headers user=B`

When the `authors` service in the cluster receives traffic:

- Traffic with `user: A` in the `HTTP header` will hit `User A`'s local Docker container.
- Traffic with `user: B` in the `HTTP header` will hit `User B`'s local computer.
- Unmatched traffic returns to the original `authors` workload in the cluster.

The difference from the ordinary proxy flow is that `User A` uses Docker to simulate the Pod runtime locally. The Pod's
storage volumes, environment variables, and network configuration are reproduced locally in a Docker container, allowing
faster code debugging.

Run uses the same [node-boundary traffic agent](12_node_agent.md) attachment path as proxy. The traffic manager publishes
the desired state, the node-agent installs host DNAT to a direct Envoy listener, and matching traffic is forwarded over
the tunnel to the local Docker container. Unmatched traffic returns to the explicit original pod or Service endpoint.
The source workload is not modified or restarted.

Without `--headers`, only the workload's **declared container ports** are routed to the local container; undeclared ports
continue to the real application in the cluster. Port mappings select the corresponding local container listening ports.

![run.svg](img/run.svg)
