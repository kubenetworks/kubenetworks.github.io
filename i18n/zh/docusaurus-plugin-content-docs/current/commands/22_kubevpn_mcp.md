---
sidebar_position: 22
---

# KubeVPN mcp

`kubevpn mcp` 会通过 stdio 启动 Model Context Protocol（MCP）服务器，让 AI 编程代理无需解析终端文本即可使用 KubeVPN 的连接与流量拦截流程。

## 配置 MCP 客户端

将客户端指向 KubeVPN 可执行文件。全局 kubeconfig 选项可以放在 `mcp` 之后：

```json
{
  "mcpServers": {
    "kubevpn": {
      "command": "kubevpn",
      "args": ["mcp", "--kubeconfig", "/path/to/kubeconfig", "--namespace", "default"]
    }
  }
}
```

请将路径和命名空间替换为实际值，不要在共享配置中写入凭据。

## 可用工具

| 工具 | 用途 |
| --- | --- |
| `kubevpn_status` | 读取连接、代理和同步状态。 |
| `kubevpn_connect` | 建立集群连接。 |
| `kubevpn_proxy` | 附加工作负载，可按 HTTP 请求头限定范围。 |
| `kubevpn_leave` | 删除当前会话拥有的代理附加规则。 |
| `kubevpn_disconnect` | 断开连接并清理依赖资源。 |
| `kubevpn_logs` | 读取守护进程日志以排查问题。 |
| `kubevpn_version` | 查询 KubeVPN 版本。 |

MCP 不会暴露 `uninstall`、`reset`、`quit` 和 `upgrade`。

## 安全与权限

优先使用带请求头的代理规则；不带 `--headers` 的代理会拦截工作负载已声明端口上的全部流量。断开连接前务必先执行 leave。

首次创建 TUN 设备可能需要交互式 sudo 或管理员授权。代理应将提示交给用户处理，不能盲目重试。

推荐流程请参阅[在 AI 编程代理中使用 KubeVPN](../functions/18_ai_agents.md)。
