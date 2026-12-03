---
title: "第 2 课 - 添加星级评分：快速收获"
description: "使用 Copilot CLI 对游戏卡片进行小幅修改，在转发的浏览器中审阅，并将其作为第一个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

既然已经安装 Copilot CLI 并尝试了对话，现在可以开始首次修改项目了。我们会保持改动很小：游戏数据中已有星级评分，但主页上的游戏卡片尚未显示它。你将请智能体展示该评分、审阅更改，并将其作为第一个拉取请求合并。

在本课中，你将：

- 在功能分支上开始一次聚焦的 Copilot 对话。
- 请智能体对项目进行小幅更改。
- 使用 `/diff` 审阅更改。
- 运行应用，以在转发的浏览器中确认更改。
- 打开并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都可以拥有星级评分，游戏详情页已经显示该评分。但主页上的游戏卡片只显示标题、类别、发行商和说明。作为热身，你将让智能体在每张卡片上显示现有评分——这是一个微小且独立的更改，非常适合第一次会话。

## 对话结构

**对话**是你在 Copilot CLI 中处理任务的地方。与 Copilot 应用不同，普通 CLI 对话使用终端中当前检出的存储库和 Git 分支，不会创建专用 worktree。保存的对话可让你稍后继续同一讨论，而文件和分支仍是磁盘上的普通 Git 状态。

在对话中，你会看到三方面内容：提示词和智能体响应、智能体探索并编辑文件时的工具活动，以及可通过 `/diff` 检查的更改。

## 开始对话并请求更改

现在开始新的对话，实现功能。

1. 返回 Codespace。
2. 如果终端尚未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 如果尚未打开 Copilot，请运行以下命令：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new` 并按 <kbd>Enter</kbd>，确保已启动新会话。
5. 使用以下提示词请求更改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目、定位用于显示游戏详情的文件，并创建所需代码。现在，你已通过 Copilot CLI 添加了一个新功能！

## 审阅差异

所有 AI 生成的更改在合并前都应审阅，即使改动很小。在 Copilot CLI 中直接检查更改。

1. 输入 `/diff` 并检查每个已更改的文件。
2. 确认评分存在时，游戏卡片显示数值评分；`starRating` 为 `null` 时显示 `No rating yet`。
3. 确认测试覆盖了两种状态。
4. 审阅 Copilot 运行的检查结果，并请它修复任何失败项。
5. 审阅完成后，按 <kbd>Esc</kbd> 退出差异界面。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 基于概率而非确定性工作，因此确切代码可能有所不同。应审阅行为，而不是期待一种固定实现。

## 检查更改

当然，不应只阅读代码就假设它能正常工作。请 Copilot 启动网站，以便在 Codespaces 转发的浏览器中检查更新后的用户界面（UI）。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 报告端口 `4321` 可用时，选择 **在浏览器中打开**。
3. 确认游戏卡片显示满分为五的评分。
4. 返回 Copilot，并请它停止已启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 打开并合并第一个拉取请求

现在功能已经创建！接下来创建拉取请求（PR），将新代码合并到项目中。

1. 请默认智能体提交更改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI 创建 PR 时会推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），并选择 Copilot CLI 显示的 URL，以打开 PR。
4. 审阅已更改的文件和检查。
5. 准备就绪后，选择 **合并拉取请求**，然后确认合并。
6. 返回 Codespace，并通过 `/exit` 退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结与后续步骤

恭喜！你已经使用 GitHub Copilot CLI 交付了第一次更改！具体来说，你：

- 在功能分支上开始了一次聚焦的 Copilot 对话。
- 指导智能体对游戏卡片进行小幅更改。
- 使用 `/diff` 审阅了更改。
- 运行应用，在转发的浏览器中确认星级评分。
- 打开并合并了第一个拉取请求。

接下来，你将[从筛选 Issue 开始，并使用计划和自动驾驶模式][next-lesson]构建更大的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
