---
sidebar_position: 15
---

# KubeVPN upgrade

Upgrade kubevpn client to the latest version, automatically download and install the latest kubevpn from GitHub.
Before installation, upgrade asks both daemons to quit through their `Quit` RPCs. Quit attempts connection, proxy, and
sync cleanup, but this cleanup is **best-effort**: failures are logged and do not block installation. After upgrading,
check for remaining resources and manually leave proxy resources, unsync sync resources, and disconnect as necessary.

## Examples

### Upgrade kubevpn to the latest version

```bash
kubevpn upgrade
```