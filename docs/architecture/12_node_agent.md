---
sidebar_position: 12
---

# Node-boundary traffic agent

KubeVPN attaches proxy, run, sync, and explicit Service targets through a node-boundary agent. It does not inject workload sidecars, mutate workload PodSpecs, or trigger rolling restarts. There is no sidecar or Fargate fallback.

## Components

- **Traffic manager:** one cluster-side process providing the VPN endpoint, xDS/DHCP, DNS, and lifecycle coordination. It publishes desired attachments and derived per-node xDS configuration.
- **Node-agent DaemonSet:** one agent per node. Each agent owns one node tunnel, reconciles marked host DNAT rules, and supervises local Envoy processes.
- **Client data plane:** the root daemon owns the local TUN device, routes, DNS, and port forwarding. The user daemon sends control-plane intent.

## Attachment and traffic flow

1. `kubevpn proxy` publishes an attachment containing workload identity, ports, OwnerID, and optional headers.
2. The manager resolves target pods and explicit Services, then publishes direct-listener assignments for each affected node.
3. The node-agent installs marked host `PREROUTING` DNAT rules before `KUBE-SERVICES`, directing original pod IP/port or Service ClusterIP/ServicePort traffic to its direct Envoy listeners.
4. Traffic matching the configured headers is forwarded to the user's TUN IP through the node tunnel. Unmatched traffic returns to the explicit pod IP/container port or Service ClusterIP/ServicePort.
5. The attach operation waits for the required direct listeners to exist before reporting success.

Explicit Service attachment does not rewrite the Service's `targetPort`; preserving the ClusterIP/ServicePort return path also preserves kube-proxy/IPVS behavior.

## Lifecycle

- Pod rescheduling and agent restarts converge from manager-published state; no per-target-pod Job or DHCP lease is created.
- Leaving removes the caller's attachment and derived routing state. It does not restore or roll a workload because the workload was never changed.
- Uninstall deletes the DaemonSet; agent termination flushes its marked host DNAT rules.
- Sync uses the same attachment path, but derived routes resolve matching traffic to the newest Ready sync clone pod. Only the sync clone contains the Syncthing helper.

## Security and limitations

The agent uses `hostNetwork: false`, `hostPID: true`, a privileged container, and host `/proc` mounted read-only at `/host/proc`. The manager namespace must allow this privileged DaemonSet. These permissions are required for host-network-namespace DNAT and are a significant trust boundary.

`hostNetwork` workloads and legacy sidecar-injected workloads are rejected rather than migrated. Clusters that cannot permit the node-agent cannot fall back to workload sidecars or Fargate attachment.
