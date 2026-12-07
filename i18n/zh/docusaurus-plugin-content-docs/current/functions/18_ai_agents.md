---
sidebar_position: 18
---

# 在 AI 编程代理中使用 KubeVPN

KubeVPN 可以为 AI 代理提供 Kubernetes 集群网络访问，并可按请求头拦截流量。代理宿主支持 MCP 时，请配置 [`kubevpn mcp`](../commands/22_kubevpn_mcp.md)；否则使用下面的 CLI 流程。

## 标准工作流程

1. 检查现有状态；如果已有正常连接，直接复用，不要重复连接：

   ```shell
   kubevpn status --output json
   ```

2. 连接到目标工作负载所在命名空间：

   ```shell
   kubevpn connect --namespace <namespace>
   ```

3. 使用代理专属请求头附加工作负载。除非明确要求拦截全部流量，无人值守代理必须带 `--headers`：

   ```shell
   kubevpn proxy --namespace <namespace> --headers X-KubeVPN-User=<agent-id> <type>/<name>
   ```

4. 通过集群 DNS 或 Service ClusterIP 验证服务，并携带相同请求头。

5. 先移除附加规则，再断开 VPN：

   ```shell
   kubevpn leave --namespace <namespace> <type>/<name>
   kubevpn disconnect
   ```

## 机器可读状态与错误

使用 `kubevpn status --output json` 获取连接状态，使用 `kubevpn version` 查询版本。非零退出码表示失败；临时性操作最多重试一次，之后应向用户报告错误及相关的 `kubevpn logs` 输出。

## 安全规则

- 未经用户明确批准，绝不执行 `uninstall`、`reset` 或 `quit`。
- 断开连接前始终先执行 leave。
- 优先使用按请求头限定范围的代理。
- 每个会话只使用目标命名空间。
- 不要反复重试提权提示。

## 提权交接

首次 TUN 操作可能启动特权守护进程，并提示进行 sudo 或管理员授权。无人值守环境无法完成提示时，请让用户以交互方式运行**原始 KubeVPN 操作**并完成提权提示。只有当交互尝试未完成该操作时（连接操作则指未建立会话），代理才可以重试一次原操作。如果连接成功，代理必须复用已建立的会话，而不是重新连接。不要为了交接提权而启动长期运行的守护进程命令。
