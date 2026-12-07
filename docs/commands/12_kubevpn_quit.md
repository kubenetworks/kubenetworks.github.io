---
sidebar_position: 12
---

# KubeVPN quit

Disconnect from the cluster, leave proxy resources, quit the daemon gRPC server and clean up dns/host.

Before quitting, KubeVPN removes proxy attachments and sync resources, disconnects from the cluster, and cleans up DNS
and hosts settings. This cleanup does not change or restart original workloads.

# Examples

```bash
kubevpn quit
```

# Options

```text
--debug=false:
enable debug mode or not, true or false
```