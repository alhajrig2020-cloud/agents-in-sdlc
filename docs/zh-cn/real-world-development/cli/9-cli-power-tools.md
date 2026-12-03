---
title: "第 9 课 - GitHub Copilot CLI 中的斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话和可选 cloud 委托的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

与其他优秀的 CLI 工具一样，GitHub Copilot CLI 也提供许多斜杠命令来实现交互。这些命令可以访问高级功能、后台信息和其他配置选项。你已经使用过 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr` 等命令。现在来探索其中几个其他实用命令。

在本课中，你将：

- 使用 `/context` 和 `/compact` 探索 Copilot 如何管理对话上下文。
- 使用 `/model` 查看可用模型。
- 了解 `/share` 如何导出或共享会话。
- 探索用于并行工作、worktree 和委托给 cloud agent 的可选命令。

## 场景

核心 CLI 工作流已完成。现在来看几个附加功能：管理上下文、切换模型、共享会话，以及可选择地委托工作给 [Copilot cloud agent][about-cloud-agent]。

## 探索 Copilot CLI 上下文

处理较大或更复杂的任务时，可能会接近模型的最大上下文窗口。Copilot CLI 会在必要时自动压缩对话，也可以通过斜杠命令自行检查或压缩。

1. 返回 Codespace；如果 Copilot CLI 尚未打开，请在存储库根目录启动。
2. 输入：

   ```plaintext
   /context
   ```

3. 查看模型、当前令牌用量，以及系统说明、工具、消息和可用空间如何划分上下文。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context` 并比较结果。如果对话本来就很短，变化可能不会很明显。

> [!NOTE]
> 上下文窗口填满时，Copilot CLI 会自动压缩上下文。如果希望自己选择压缩时机，请使用 `/compact`。切换到无关任务并希望从新对话开始时，请使用 `/clear` 或 `/new`。

## 选择模型

不同模型具有不同优势，不同开发人员也有不同偏好。Copilot CLI 可让你列出并选择要使用的模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 探索可用模型及其使用信息。
3. 保持当前模型不变，选择另一个模型，或按 <kbd>Esc</kbd> 关闭列表。

## 共享会话

团队协作并分享经验有助于每个人更好地使用 AI 工具。`/share` 命令可以将会话导出为 Markdown 或 HTML 文件、创建可共享链接，或发布 GitHub gist。

1. 输入 `/help`，并查看已安装版本中的 `/share` 选项。
2. 如果希望共享此会话，请选择符合需求的目标，例如使用 `/share file` 导出到本地 Markdown 文件。
3. 发送给他人或发布之前，审阅导出的内容。会话导出可能包含提示、响应和项目详细信息。

发布链接或 gist 是可选操作。不要发布团队不打算共享的存储库或对话内容。

## 可选：横向扩展或委托

核心工作坊已完成。Copilot CLI 还提供适用于较大任务的命令：

- `/fleet` 可将独立子任务分配给子智能体并并行运行。
- `/worktree` 可为独立任务创建隔离的 Git worktree。
- `/delegate` 可将任务发送给 Copilot cloud agent；该智能体异步工作，并可能打开拉取请求。

这些命令是可选的，因为它们可能会创建额外的 worktree 或远程工作。在尝试之前，请先开始一个范围明确的新任务，并通过常规工作流审阅结果。如果希望深入了解异步智能体工作，请继续学习 [cloud agent 工作坊][cloud-workshop]。

## 总结与后续步骤

在 Copilot CLI 中使用斜杠命令，可以配置工具、共享会话并查看后台动态。在本课中，你：

- 使用 `/context` 和 `/compact` 探索了 Copilot 如何管理对话上下文。
- 使用 `/model` 查看了可用模型。
- 了解了 `/share` 如何导出或共享会话。
- 探索了用于并行工作、worktree 和委托给 cloud agent 的可选命令。

Copilot CLI 中还有更多斜杠命令等待探索！现在，通过[回顾我们学到的内容][next-lesson]和一些后续学习建议来结束本次旅程。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 中的上下文管理][context-management]
- [关于 Copilot cloud agent][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
