---
sidebar_position: 3
---

# KubeVPN disconnect

Disconnect from Kubernetes cluster network

This command is used to disconnect from the cluster. After using the `kubevpn connect` command, you can use this command
to disconnect from a specific cluster.

- Before disconnecting, it will leave the proxy resource and sync resource if the resource depends on this cluster.
- After disconnecting, it will also clean up the DNS and hosts.

Disconnect removes dependent proxy and sync resources before removing the connection data plane. If only part of cleanup succeeds, successfully removed resources stay removed and failed resources remain available for retry. Fix the reported error and repeat `kubevpn disconnect [CONNECTION_ID]`; ordinary disconnect does not uninstall the shared traffic manager.

# Examples

## Disconnect from a specific connection ID

```shell
kubevpn disconnect 03dc50feb8c3
```

## Disconnect from all cluster

```shell
kubevpn disconnect --all
```

# Options

```text
--all=false:
Disconnect all clusters, disconnect from all cluster networks

--debug=false:
enable debug mode or not, true or false
```
