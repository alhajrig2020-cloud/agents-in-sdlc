---
title: "第 8 课 - 创建并合并功能 PR"
description: "统一审阅筛选、说明、技能更新、QA 配置和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选实现、说明更新、技能更新、质量保证（QA）配置和测试都保存在同一个分支上。现在可以统一审阅这些更改并打开拉取请求。星级评分拉取请求（PR）由你亲手合并；这次将允许 **Agent Merge** 管理后续流程。

> [!NOTE]
> 通常，我们会将功能、说明更新、技能更新和 QA 智能体拆分到几个不同的 PR 中。为了简化工作坊，你已将完整的筛选和质量工作流保存在同一对话和分支中，并将全部工作纳入此 PR。

在本课中，你将：

- 了解 Agent Merge 是什么以及它如何自动化合并生命周期。
- 检查完整的功能更改和验证证据。
- 创建筛选 PR。
- 仅在审阅后启用 Agent Merge，并确认 PR 已合并。

## 场景

在整个筛选工作流中，你一直使用 Copilot 规划、实现和验证功能。Tailspin Toys 希望自动化剩余的 PR 工作，同时将合并授权保留在开发人员手中。

## Agent Merge 简介

**Agent Merge** 会自动处理合并拉取请求所需的剩余工作。启用后，Copilot 会处理阻碍 PR 的问题，包括修复失败的持续集成（CI）检查、响应审阅评论，并在需要时进行变基；随后，在存储库允许的情况下启用 GitHub 自动合并。

到目前为止，你一直选择 **合并拉取请求**。Agent Merge 可以接手此职责。在启用 Agent Merge 前，请审阅工作并确认其已准备就绪。

## 使用 Agent Merge 管理 PR

代码已经创建完毕，现在统一审阅、创建 PR，并允许 Agent Merge 管理其余流程。

1. 返回 Codespace。
2. 输入 `/agent` 打开智能体对话框。
3. 从选项列表中选择 **Default**，然后选择 <kbd>Enter</kbd>。
4. 使用 `/pr create` 命令创建新 PR。
5. 使用 `/pr agentmerge` 激活 agent merge。
6. Copilot 会监控 PR 上的持续集成流程。全部成功后，它会执行合并。
7. 确认看到 Copilot 显示类似“PR #14 was squash-merged successfully.”的消息。

> [!IMPORTANT]
> Agent Merge 不会绕过必需审批、分支保护、合并队列、存储库设置或缺失权限。如果流程受阻，请阅读报告的原因，并在存储库允许时手动完成已审阅的合并。

## 总结与后续步骤

你已自动化开发过程中的多个环节，包括生成代码、测试和验证代码，以及拉取请求流程。你：

- 了解了 Agent Merge 是什么，以及它如何自动化合并生命周期。
- 检查了完整的功能更改和验证证据。
- 创建了筛选 PR。
- 仅在审阅后启用 Agent Merge，并确认 PR 已合并。

接下来，你将探索更多实用的 Copilot CLI [斜杠命令][next-lesson]，包括上下文、模型、共享和可选的 cloud 委托。

## 资源

- [使用 Copilot CLI 管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
