---
sidebar_position: 23
---

# KubeVPN completion

Generate shell completion for Bash, Zsh, Fish, or PowerShell.

## Bash

```shell
source <(kubevpn completion bash)
```

On macOS with Homebrew, persist completion for every new session:

```shell
kubevpn completion bash > $(brew --prefix)/etc/bash_completion.d/kubevpn
```

## Zsh

```shell
source <(kubevpn completion zsh)
```

If completion is not already enabled, run `autoload -U compinit && compinit` first.

## Fish

```shell
kubevpn completion fish | source
```

## PowerShell

```powershell
kubevpn completion powershell | Out-String | Invoke-Expression
```

To persist completion, add the command for your shell to its startup profile. See `kubevpn completion <shell> --help` for shell-specific instructions and the `--no-descriptions` option where supported.
