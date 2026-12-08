---
sidebar_position: 18
---

# Using KubeVPN with AI coding agents

KubeVPN gives an AI agent access to Kubernetes cluster networking and optional header-scoped traffic interception. If the agent host supports MCP, configure [`kubevpn mcp`](../commands/22_kubevpn_mcp.md); otherwise use the CLI workflow below.

## Canonical workflow

1. Inspect existing state and reuse a connected session instead of connecting twice:

   ```shell
   kubevpn status --output json
   ```

2. Connect to the intended workload namespace:

   ```shell
   kubevpn connect --namespace <namespace>
   ```

3. Proxy the workload with an agent-specific header. Always use `--headers` for an unattended agent unless intercepting all traffic is explicitly intended:

   ```shell
   kubevpn proxy --namespace <namespace> --headers X-KubeVPN-User=<agent-id> <type>/<name>
   ```

4. Verify the service through cluster DNS or its Service ClusterIP, sending the same header.

5. Remove the attachment before ending the VPN session:

   ```shell
   kubevpn leave --namespace <namespace> <type>/<name>
   kubevpn disconnect
   ```

## Machine-readable status and errors

Use `kubevpn status --output json` for connection state and `kubevpn version` for the client version. Treat a nonzero exit code as failure. Retry a transient operation at most once, then surface the error and relevant `kubevpn logs` output to the user.

## Safety rules

- Never run `uninstall`, `reset`, or `quit` without explicit user approval.
- Always leave proxy resources before disconnecting.
- Prefer header-scoped proxy over bare proxy.
- Use one intended namespace per session.
- Do not repeatedly retry privilege-elevation prompts.

## Privilege-elevation handoff

The first TUN operation can start the privileged daemon and prompt for sudo or administrator approval. If unattended execution cannot complete the prompt, ask the user to run the **original KubeVPN operation** interactively and complete its elevation prompt. Only if that interactive attempt did not complete the operation—or, for a connection, did not establish the session—may the agent retry the original operation once. If the connection succeeded, the agent must reuse the established session rather than reconnecting. Do not start a long-running daemon command just to hand off elevation.
