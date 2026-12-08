---
sidebar_position: 22
---

# KubeVPN mcp

`kubevpn mcp` starts a Model Context Protocol (MCP) server over stdio. It lets an AI coding agent use KubeVPN's connection and traffic-interception workflow without parsing terminal output.

## Configure an MCP client

Point the client at the KubeVPN binary. Global kubeconfig options can be passed after `mcp`:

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

Replace `/path/to/kubeconfig` and `default` with your values. Do not put credentials in a shared client configuration.

## Available tools

| Tool | Purpose |
| --- | --- |
| `kubevpn_status` | Read connection, proxy, and sync state. |
| `kubevpn_connect` | Establish a cluster connection. |
| `kubevpn_proxy` | Attach a workload, optionally scoped by HTTP headers. |
| `kubevpn_leave` | Remove proxy attachments owned by the session. |
| `kubevpn_disconnect` | Disconnect and clean up dependent resources. |
| `kubevpn_logs` | Read daemon logs for troubleshooting. |
| `kubevpn_version` | Report the KubeVPN version. |

`uninstall`, `reset`, `quit`, and `upgrade` are intentionally not exposed as MCP tools.

## Safety and privileges

Prefer header-scoped proxy rules. A proxy without `--headers` intercepts all traffic on declared workload ports. Always leave proxy resources before disconnecting.

The first operation requiring a TUN device can require interactive sudo or administrator approval. An agent must surface that prompt to the user rather than retrying blindly.

See [Using KubeVPN with AI coding agents](../functions/18_ai_agents.md) for the recommended workflow.
