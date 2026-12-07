---
sidebar_position: 14
---

# KubeVPN logs

打印 kubevpn 守护进程 gRPC 服务器的日志。同时显示 sudo 守护进程和用户守护进程的日志。

## 示例

### 显示守护进程日志

```bash
kubevpn logs
```

### 持续输出日志

```shell
kubevpn logs -f
```

### 显示最近 50 行日志

```shell
kubevpn logs -l 50
```

### 仅显示指定连接的日志

```shell
kubevpn logs --connection-id 7689bab91b63
```

### 仅显示指定 TUN 设备的日志

```shell
kubevpn logs --tun utun5
```

# 选项

```text
--connection-id='':
仅显示带有此连接 ID 标签的日志（保留无标签/共享日志行）。

-f, --follow=false:
指定是否持续输出日志流

-l, --lines=10:
显示最近日志文件的行数

--tun='':
仅显示带有此 TUN 设备名称标签的日志，例如 utun5（保留无标签/共享日志行）。
```
