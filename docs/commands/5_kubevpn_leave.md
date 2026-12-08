---
sidebar_position: 5
---

# KubeVPN leave

Remove the caller's proxy attachment

This command removes only the current connection OwnerID's attachment and derived rules from the selected workloads.
Other users' attachments and rules are preserved. Leave does not change or restart the original workload, including its
PodTemplate or containers.

# Examples

## Remove the caller's proxy attachment

```shell
kubevpn leave deployment/authors
```

# Options

```text
--debug=false:
enable debug mode or not, true or false
```
