---
sidebar_position: 1
---

# Security

This document covers security considerations, permissions, and best practices when using KubeVPN.

## Local Permissions

KubeVPN requires elevated privileges for certain operations:

- **TUN device creation**: Creating a virtual network interface requires root/administrator privileges
- **Routing table management**: Modifying system routes to route cluster traffic through the TUN device
- **DNS configuration**: Updating system DNS settings to resolve cluster domains

On first use, KubeVPN will request privilege escalation (sudo on macOS/Linux, UAC on Windows) to set up these components. The daemon process runs with elevated privileges to maintain the network connection, while the CLI itself runs unprivileged after the initial setup.

## Cluster RBAC

KubeVPN uses Kubernetes RBAC with separate client and traffic-manager identities. The required permissions include:

- Read/write ConfigMaps for IPAM allocation, Envoy configuration, attachment state, and reset operations
- Read/write Secrets for TLS certificate management
- Create/update/delete Deployments and DaemonSets with the client kubeconfig when bootstrapping, upgrading, or uninstalling the traffic manager and node agent
- Read pods, namespaces, Services, Endpoints, and target controllers for discovery, DNS configuration, local proxying, and attachment/sync resolution
- Publish node-agent attachments and sync routes through the manager; create/delete sync clone controllers with the client kubeconfig when sync is requested

The traffic manager runs with its own ServiceAccount rather than automatically using the developer's credentials. A central install retains the wildcard proxy ClusterRole for cross-namespace target resolution and attachment publication; per-namespace installs use namespaced Roles. Treat the central wildcard grant as a broad trust boundary. It is not full cluster-admin, but it does authorize create/update/patch/delete across arbitrary resource types; those mutations are not normal proxy behavior.

## Network & DNS

- **TUN Device**: KubeVPN creates an isolated TUN device that only routes traffic to/from the Kubernetes cluster
- **DNS Isolation**: Cluster DNS queries are routed through the cluster, while other DNS queries continue using the system resolver (except on Linux where `resolvectl` sets per-link DNS)
- **Traffic Encryption**: All data-plane traffic between the client and cluster is encrypted via TLS with obfuscation enabled by default (see [Obfuscation](https://github.com/kubenetworks/kubevpn/blob/master/docs/54-traffic-obfuscation.md))

## Node-agent capabilities

KubeVPN runs one node agent per node through the `kubevpn-nodeagent` DaemonSet. Its pod and container security settings are exactly:

- `hostNetwork: false`: the agent uses its own Pod IP as the DNAT target
- `hostPID: true`: the agent can access host process namespaces
- `privileged: true`: the agent container runs privileged
- The host `/proc` is mounted **read-only** at `/host/proc`

The agent enters host network namespaces and manages host DNAT rules and local Envoy processes. `hostPID` and privileged mode therefore form a significant **node-level trust boundary** even though the host `/proc` mount is read-only and `hostNetwork` is disabled. Protect the manager namespace, review the agent image, and audit changes to this DaemonSet.

The manager namespace must allow privileged pods through its admission and Pod Security policy. **No sidecar or Fargate fallback exists**: clusters that cannot admit this privileged DaemonSet cannot use the node-agent attachment path.

## Shared Cluster Best Practices

When using KubeVPN on a shared cluster:

1. **Use dedicated namespaces**: Create a specific namespace for KubeVPN (e.g., `kubevpn`) instead of using `default`
2. **Limit permissions**: Use Kubernetes RBAC to restrict what KubeVPN can do in other namespaces; prefer per-namespace installs when a central wildcard grant is unnecessary
3. **Audit activity**: Monitor pod, Deployment, DaemonSet, ConfigMap, and RBAC creations/updates/deletions in the cluster
4. **Clean up properly**: Always use `kubevpn leave` and `kubevpn disconnect` instead of killing the process to ensure resources are cleaned up
5. **Avoid production clusters**: Prefer staging or development clusters for daily development

## Minimal Permissions & Cleanup

KubeVPN is designed to:

- Use your existing kubeconfig for cluster access
- Clean up proxy/sync resources, including attachment state and requested sync clones, through `kubevpn leave`, `kubevpn unsync`, and `kubevpn disconnect`
- Clean up local network resources when using `kubevpn disconnect`
- Keep only the traffic manager and its namespaced, per-node `kubevpn-nodeagent` DaemonSet running after setup; `kubevpn uninstall` removes both
- Use ephemeral TLS certificates that rotate automatically

For DNS troubleshooting, see:
- [Linux DNS](../faq/linux-dns.md)
- [Windows VMP](../faq/windows-vmp.md)

## Implementation Details

For deeper technical understanding:

- [Data-Plane Stream Obfuscation & TLS Enforcement](https://github.com/kubenetworks/kubevpn/blob/master/docs/54-traffic-obfuscation.md)
- [Traffic Manager Architecture](https://github.com/kubenetworks/kubevpn/blob/master/docs/01-traffic-manager.md)
