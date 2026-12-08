---
sidebar_position: 19
---

# KubeVPN connection

连接管理命令。别名：`conn`。

当同时连接到多个 Kubernetes 集群时，使用这些子命令列出和切换活跃连接。

`connection list` 和 `route search` 是只读操作。与 `status` 和 `logs` 一样，它们仅报告持久化或观测到的状态，不会启动守护进程、重放连接或修复资源。

# 子命令

## connection list

列出所有已连接的集群网络连接。别名：`ls`。

```shell
kubevpn connection list
# 或使用别名
kubevpn connection ls
kubevpn conn ls
```

## connection use

切换当前活跃连接。`sync`/`unsync` 等命令将使用当前连接。

```shell
kubevpn connection use 03dc50feb8c3
```
