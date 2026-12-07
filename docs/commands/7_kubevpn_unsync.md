---
sidebar_position: 7
---

# KubeVPN unsync

Remove the selected sync session

This command removes the selected independent sync session created by `kubevpn sync`. Either the source workload identity
(for example, `deployment/authors`) or its clone identity (for example, `deployment/authors-sync-108ce`) selects the same
session. Only selected sessions are removed; unselected sessions remain active.

# Examples

## Remove the selected sync session

```shell
kubevpn unsync deployment/authors-sync-108ce
```

# Options

```text
--debug=false:
enable debug mode or not, true or false
```
