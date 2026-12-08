---
sidebar_position: 14
---

# KubeVPN logs

Print the logs for the kubevpn daemon gRPC server. It will show both the sudo daemon and user daemon gRPC server logs.

## Examples

### Show logs for the kubevpn daemon server

```bash
kubevpn logs
```

### Follow more logs

```shell
kubevpn logs -f
```

### Show recent 50 lines of log

```shell
kubevpn logs -l 50
```

### Only show logs for a specific connection

```shell
kubevpn logs --connection-id 7689bab91b63
```

### Only show logs for a specific TUN device

```shell
kubevpn logs --tun utun5
```

# Options

```text
--connection-id='':
Only show logs tagged with this connection id (untagged/shared lines are kept).

-f, --follow=false:
Specify if the logs should be streamed.

-l, --lines=10:
Lines of recent log file to display.

--tun='':
Only show logs tagged with this TUN device name, e.g. utun5 (untagged/shared lines are kept).
```
