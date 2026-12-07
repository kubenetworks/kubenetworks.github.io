---
sidebar_position: 23
---

# KubeVPN completion

为 Bash、Zsh、Fish 或 PowerShell 生成命令补全脚本。

## Bash

```shell
source <(kubevpn completion bash)
```

在使用 Homebrew 的 macOS 上，可执行以下命令让每个新会话都加载补全：

```shell
kubevpn completion bash > $(brew --prefix)/etc/bash_completion.d/kubevpn
```

## Zsh

```shell
source <(kubevpn completion zsh)
```

如果尚未启用补全，请先执行 `autoload -U compinit && compinit`。

## Fish

```shell
kubevpn completion fish | source
```

## PowerShell

```powershell
kubevpn completion powershell | Out-String | Invoke-Expression
```

如需持久生效，请将对应命令加入 shell 启动配置。具体说明和支持 `--no-descriptions` 的 shell，请查看 `kubevpn completion <shell> --help`。
