---
title: "第 3 课 - 智能体模式：计划和自动驾驶"
description: "使用计划模式确定方法，使用自动驾驶模式根据 Issue 构建筛选功能，并使用交互模式审阅结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们首先在项目中添加了一个小功能，但更大的更改需要更完善的流程。幸运的是，GitHub Copilot CLI 可以与组织现有流程协作，确保构建正确的功能并采用正确的方法。本课是介绍典型智能体驱动开发流程的系列课程之一：从使用 Issue 生成新功能开始，确保代码有效、功能符合预期，最终成功合并到项目中。

> [!NOTE]
> 在继续完成整个功能工作流时，你将使用相同的对话和分支。通常，不同文件类型会使用不同分支或 PR，但我们会采用简化流程，帮助你专注于核心概念。

在本课中，你将：

- 从 GitHub Issue 开始一次新的 Copilot 对话。
- 在计划模式中确定需求。
- 使用自动驾驶模式实现新功能。
- 审阅代码。
- 在转发的浏览器中手动验证功能。

继续开发此功能时，你将更新存储库说明、自定义现有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 智能体，并打开功能 PR。

## 场景

Tailspin Toys 的目录正在增长，访客需要按类别和发行商筛选游戏。待办事项 Issue 描述了该功能，但合并类别等细节需要在编码前达成一致。你将使用计划模式解决这些决策，然后通过自动驾驶授权执行有界实现。

## 背景

将 AI 编码智能体引入开发流程不会改变基本原则；如果说有变化，反而是这些原则更加重要。大多数开发人员遵循类似流程：

1. 从已创建的 Issue 开始，该 Issue 描述需要完成的工作。
2. 制定需要构建内容的计划。
3. 构建并审阅代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求（PR）。
7. 完成代码审阅且持续集成流程成功后，合并代码。

> [!NOTE]
> 具体细节会因团队和组织而异，但大多数流程都是上述模式的变体。

坚持此标准方法，可确保 AI 生成的代码符合既定需求，并经历与手写代码相同的审查流程。

## 对话模式

**对话模式**控制智能体的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 可循环切换模式：

- **交互**：你与智能体协作。智能体建议更改，并在继续前等待你的输入。
- **计划**：智能体先创建计划，并禁止编辑项目文件。
- **自动驾驶**：智能体自主工作——编写代码、运行测试并迭代，直到任务完成。

先进入计划模式，审阅计划，再使用自动驾驶模式实现。

## 从 Issue 开始

开始筛选工作前，返回 Codespace，并确认存储库和终端已准备就绪。

1. 返回 Codespace。如果它已停止，请先重启再继续。
2. 确认星级评分 PR 已合并。
3. 如果终端尚未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`，然后为筛选工作创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按 <kbd>Tab</kbd> 两次以打开 **Issues** 选项卡。
7. 按 <kbd>A</kbd> 显示所有 Issue。
8. 使用方向键突出显示标题为 **Allow users to filter games by category and publisher** 的 Issue。
9. 按 <kbd>C</kbd> 将该 Issue 添加到提示词，并返回 **Session** 选项卡。

注意，提示词现在以 `#7`（或类似数字）开头。`#` 用于将 GitHub 上的 Issue 或拉取请求（PR）纳入上下文。

## 规划筛选功能

规划可以让你在交给 Copilot 前，确定实现功能或执行任务的方法。对于任何复杂任务，花一点时间规划都是好主意。现在切换到计划模式，请 Copilot 创建计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到计划模式。确认提示词下方的模式指示器显示 **计划**。
2. 在上一步添加的 Issue 引用后，输入以下提示词：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 开始构建计划！它会先探索项目，再确定最佳方法。

3. 过程中，Copilot 可能会询问筛选功能应如何工作。根据你的偏好回答。这里没有错误答案！
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动以审阅计划。
6. 如果计划的某一部分不符合你的决定，请请 Copilot 修改。

## 批准自动驾驶

计划已编写并审阅完毕，现在开始实现！使用自动驾驶让 Copilot 完成工作。

自动驾驶允许 Copilot 在认为任务完成之前迭代解决问题。

1. 选择 **Accept plan and build on autopilot (recommended)**，或已安装版本中名称类似的选项。
2. 确认提示词下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot 按既定计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准后可能立即开始实现，因此请先审阅计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决设置问题，再认为检查已完成。

## 审阅并验证实现

代码生成后，在合并前需要像审阅其他代码一样审阅它。下面同时审阅代码并运行网站，以确保一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>进入交互模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff` 并检查筛选实现和测试。
3. 将结果与 Issue 以及规划时作出的决定进行比较。
4. 完成代码审阅后，按 <kbd>Esc</kbd> 退出差异视图。
5. 审阅项目检查的输出，并请 Copilot 解决任何失败项。

## 探索新功能

代码看起来不错，但能运行吗？像以前一样启动应用，并通过 Codespaces 转发端口打开网站。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 报告端口 `4321` 可用时，选择 **在浏览器中打开**。
3. 尝试类别筛选、发行商筛选，以及计划中约定的组合筛选。
4. 确认重置和无结果行为与 Issue 和你的决定一致。
5. 返回 Codespace，并请 Copilot 停止其启动的开发服务器。

## 总结与后续步骤

你使用了不同的对话模式来构建和审阅功能。在本课中，你：

- 从 GitHub Issue 开始了一次新的 Copilot 对话。
- 在计划模式中确定了需求。
- 使用自动驾驶模式实现了新功能。
- 审阅了代码。
- 在转发的浏览器中手动验证了功能。

接下来，[使用自定义说明][next-lesson]进一步了解代码如何生成，并确保其遵循已记录的实践。

## 资源

- [GitHub Copilot CLI 中的自动驾驶][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
