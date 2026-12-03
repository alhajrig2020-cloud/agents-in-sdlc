---
title: "第 10 课 - 回顾与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义功能和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你在一个连续的 Tailspin Toys 工作流中使用了 GitHub Copilot CLI。具体包括：

- 准备 Codespace、安装 Copilot CLI、探索项目，并找到预置的筛选 Issue。
- 添加星级评分，在转发浏览器中审阅结果，并手动合并第一个拉取请求（PR）。
- 从筛选 Issue 开始，在计划模式中确定方法，在自动驾驶模式中构建，在交互模式中审阅。
- 使用自定义说明引导智能体，然后自定义现有的 `quality-checks` 技能，并用它运行单元测试、lint 和类型检查。
- 添加 Playwright 模型上下文协议（MCP）服务器，并在真实浏览器中探索筛选功能。
- 创建并选择质量保证（QA）自定义智能体，以评估需求、覆盖率、技能结果和浏览器证据。
- 审阅完整的筛选更改，并授权用 Agent Merge 合并筛选 PR。
- 探索用于上下文、模型、共享和可选 cloud 委托的斜杠命令。

## 交付成果

工作坊包含两个 PR里程碑，分别位于更新后的 `main` 上的新分支：

1. **星级评分：** 在游戏卡片上显示现有的 `starRating` 和明确的未评分状态。
2. **筛选和质量工作流：** 实现筛选、更新说明并将其应用于功能、自定义 `quality-checks` 报告、创建 QA 配置，并包含相关测试。

从规划筛选到打开 PR，你使用了相同的对话和分支。为了简化工作坊，我们将这些工作合并到一个 PR 中。

## 不同的验证方式

你从多个方面检查代码：自动化测试、自己的浏览器检查，以及通过 MCP 进行的 Copilot 浏览器探索。`quality-checks` 技能运行了单元测试、lint 和类型检查，并以新格式报告结果。QA 将这些结果与需求审阅和测试覆盖率审阅以及浏览器证据结合起来。

新增的测试应弥补真正的缺口；如果 QA 运行无需新增测试，这也可能是正确的。授权合并前，请审阅代码和证据，并在更改后刷新受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响其工作。在本工作坊中，你更新了说明、自定义了技能、创建了 QA 配置并配置了 MCP服务器。应在不同对话中复用这些自定义内容，并根据团队需求进行调整。说明用于设定标准，技能用于描述可重复任务，自定义智能体用于定义专门角色，MCP 服务器用于连接外部工具。审阅实际更改和工具结果，而不要只看智能体的摘要。

根据任务匹配 **模式和模型**。使用 **计划** 在构建前思考方法，使用 **交互** 在聚焦更改时保持参与，使用 **自动驾驶** 处理范围明确的任务。例行编辑选择速度更快的模型，复杂工作选择能力更强的模型。

基础设施之外，上下文同样重要。清楚说明要构建的内容、原因以及方式，会显著改变产出。

## 更多探索

你已经掌握核心工作流。以下是值得了解的其他 CLI 功能：

- `/review`：请求代码审阅智能体分析更改。
- `/rubber-duck`：探讨问题并获得另一种视角。
- `/fleet`：并行编排独立子任务。
- `/worktree`：为独立任务创建隔离环境。
- `/delegate`：将任务委托给 Copilot cloud agent。

## 后续步骤

提升使用任何工具的能力，最好的方法就是持续使用。将它用于生产代码、业余项目或多年前就想做、但一直没开始的那个小应用。与团队分享你的经验，也向团队成员学习。并且一如既往地探索文档。

如果想从终端扩展 Tailspin Toys，请继续学习可选的 [Foundry Backer Concierge 系列][foundry]。要比较其他环境，请探索 [VS Code 工作坊][vscode]、[GitHub Copilot 应用工作坊][app]或 [Copilot cloud agent 工作坊][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
