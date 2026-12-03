---
title: "练习 4 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 中的[自定义智能体][custom-agents-concept]允许你创建专门的 AI 助手，以适配开发工作流中的特定任务或领域。通过在存储库的 `.github/agents` 文件夹中使用 Markdown 文件定义智能体，可以为 Copilot 提供聚焦的说明、最佳实践、编码模式和领域知识，引导它更有效地执行特定类型的工作。团队可以将专业知识固化到可复用智能体中——例如强制遵循 [WCAG][wcag]合规性的无障碍智能体、遵循安全编码实践的安全智能体，或维持一致测试模式的测试智能体。

自定义智能体通过项目的 `.github/agents` 文件夹中的 Markdown 文件定义，也可通过全局的 `~/.copilot/agents` 定义。每个文件至少包含 `name` 和 `description` 的 YAML 前置元数据，后接用于定义智能体行为、专长和说明的 Markdown 提示词。

### 自定义智能体与智能体技能

自定义智能体与[智能体技能][agent-skills-concept]在逻辑上存在部分重叠。两者主要都通过 Markdown 文件定义，并指导 AI 如何执行操作。最清晰的区分方式是：**自定义智能体**是执行者，**技能**是工具。

自定义智能体拥有自己的上下文窗口，能够在工作过程中编排技能甚至其他智能体。在本实验中，无障碍自定义智能体会根据无障碍指南审阅和更新网站；在此过程中，它可以调用拉取请求工作流技能或运行及管理测试的技能。

> [!NOTE]
> 编写自定义智能体没有唯一的“正确”方式。与 AI 的其他应用一样，应当测试并迭代，以找到适合环境和场景的方法。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/
## 场景

Tailspin Toys 致力于确保其众筹平台对所有用户都可访问，无论用户的视觉能力或偏好如何。近期用户反馈表明，由于文本与背景颜色的对比度不足，一些用户觉得当前深色主题难以阅读。为解决这一无障碍问题，设计团队要求实现可由用户切换开启或关闭的高对比度模式。

由于无障碍至关重要，你希望尽快实现该功能。接下来将使用自定义智能体生成相应功能。
在本练习中，你将：

- 审阅现有的无障碍自定义智能体。
- 在 Copilot Chat 中使用无障碍智能体实现高对比度模式。

## 审阅无障碍自定义智能体

系统已为你创建了一个无障碍自定义智能体。现在审阅其内容，以了解它如何引导 Copilot。

返回 codespace，打开终端，并从 `main` 创建一个新的无障碍工作分支（将练习 3 中的筛选 PR 分开保留）：

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. 打开 `.github/agents/accessibility.md`。
2. 注意其中包含 `name` 和 `description` 字段的 YAML 前置元数据。

> [!CAUTION]
> 自定义智能体的前置元数据必须包含 `name` 和 `description`。

3. 浏览后续部分，重点了解：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript代码示例。
   - 常见陷阱和错误列表。
## 在 Copilot Chat 中使用自定义智能体

VS Code 会在 Copilot Chat 视图底部的智能体下拉菜单中显示 `.github/agents` 中定义的所有自定义智能体。可选择某个自定义智能体，将聊天会话限定为该智能体的说明和工具。

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，请返回 codespace，打开 Copilot Chat 面板，并选择 **New Chat** 开始新的干净对话。每个练习中的模式和模型选择可能不同，相关步骤会在需要时说明。
1. 如果尚未选择，请在聊天视图的智能体下拉菜单中选择 **Agent**。

   ![显示聊天视图中智能体选择器的截图。   ](../../../_images/shared-chat-mode-selector.png)

2. 在聊天视图底部选择智能体下拉菜单（其中显示当前智能体；默认情况下为 **default**）。
3. 从可用智能体列表中选择 **Accessibility agent**。
4. 向无障碍智能体发送以下提示词：

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat 开始工作——它会探索代码库、提出更改，并将编辑应用到项目文件。每项编辑都会以内联方式显示在聊天中，并附带文件路径和可审阅的差异。
6. 编辑落地时，**Files changed**指示器会更新，以便查看智能体修改的工作集。

> [!NOTE]
> 此过程可能需要几分钟。Copilot 正在实际修改你的存储库，包括编辑现有的 Astro组件、CSS 和相关测试。

下一课将审阅并引导这项进行中的工作。

## 总结与后续步骤

本课介绍了 GitHub Copilot 中的[自定义智能体][custom-agents]：它们是针对特定任务和领域量身定制的专门 AI 助手。通过自定义智能体，可将团队的专业知识和标准固化到可复用智能体中，引导 Copilot 更有效地执行特定类型的工作。

你探索了以下概念：

- 自定义智能体的定义方式。
- 在 Copilot Chat 代理模式中使用自定义智能体。

接下来，你将[监控并引导智能体工作][next-lesson]——在更改发生时审阅，并向同一会话添加浅色模式切换。

## 资源

- [关于自定义智能体][custom-agents]
- [在 IDE 中创建自定义智能体][creating-custom-agents-ide]
- [VS Code 中的自定义智能体][custom-agents-vscode]
- [自定义智能体配置][custom-agents-config]
- [awesome-copilot 上的自定义智能体][awesome-copilot-agents]

---

| [← 上一课：使用 Playwright MCP 服务器测试功能][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
