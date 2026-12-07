---
sidebar_position: 10
---

# Support multiple protocol

support OSI model layers 3 and above, protocols like:

- TCP
- UDP
- ICMP
- gRPC
- Thrift
- WebSocket
- HTTP
- ...

:::note
Full protocol coverage (including UDP and ICMP) applies to the VPN data path — `kubevpn connect` and proxying a non-Service workload (e.g. `kubevpn proxy deployment/xxx`), which uses a TUN device.

Explicit Service proxying (`kubevpn proxy service/xxx`) uses the same node-boundary DaemonSet, node-agent direct listeners, and host DNAT, leaving the Service and backend workloads unchanged. It intercepts declared TCP and UDP Service ports; ICMP is not a Service-port protocol. Without `--headers`, all declared ports are intercepted. With `--headers`, only matching traffic goes local and unmatched traffic returns to the original pod or Service ClusterIP/ServicePort. There is no Fargate or restricted-cluster sidecar fallback. See [Node-boundary traffic agent](../architecture/12_node_agent.md).
:::