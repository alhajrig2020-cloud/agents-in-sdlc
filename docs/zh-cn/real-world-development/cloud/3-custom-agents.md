---
title: "练习 3 - 自定义智能体"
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
你将通过自定义智能体探索：

- 自定义智能体的定义方式。
- 为自定义智能体分配任务。

## 场景

Tailspin Toys 致力于确保其众筹平台对所有用户都可访问，无论用户的视觉能力或偏好如何。近期用户反馈表明，由于文本与背景颜色的对比度不足，一些用户觉得当前深色主题难以阅读。为解决这一无障碍问题，设计团队要求实现可由用户切换开启或关闭的高对比度模式。

由于无障碍至关重要，你希望尽快实现该功能。接下来将使用自定义智能体生成相应功能。
## 审阅无障碍自定义智能体

系统已为你创建了一个无障碍自定义智能体。现在审阅其内容，以了解它如何引导 Copilot。

返回 codespace，然后审阅无障碍自定义智能体文件：

1. 打开 `.github/agents/accessibility.md`。
2. 注意其中包含 `name` 和 `description` 字段的 YAML 前置元数据。

> [!CAUTION]
> 自定义智能体的前置元数据必须包含 `name` 和 `description`。

3. 浏览后续部分，重点了解：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript代码示例。
   - 常见陷阱和错误列表。
## 创建并分配 Issue

Mission control 是管理环境中所有智能体的中心位置。你可以将任务分配给 Copilot cloud agent、监控任务，甚至重定向任务并提供额外指导。现在先分配一个任务，让 Copilot 创建高对比度模式。

1. 打开你的存储库。
2. 选择 **Issues**选项卡。
3. 选择 **New issue** 打开新 Issue 对话框。
4. 选择 **Blank issue** 创建新 Issue。
5. 将 **Title**设为 `Add high contrast mode to website`。
6. 将 **Description**设为：

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. 选择 **Create** 创建 Issue。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。
9. 从自定义智能体列表中选择 **Accessibility agent**。

    ![cloud agent 分配界面，突出显示自定义智能体和无障碍智能体    ](../../../_images/ex5-select-custom-agent.png)

10. 选择 **Assign**。
11. Copilot 开始在后台处理任务！

## 总结与后续步骤

本课介绍了 GitHub Copilot 中的[自定义智能体][custom-agents]：它们是针对特定任务和领域量身定制的专门 AI 助手。通过自定义智能体，可将团队的专业知识和标准固化到可复用智能体中，引导 Copilot 更有效地执行特定类型的工作。

你探索了以下概念：

- 自定义智能体的定义方式。
- 将任务分配给自定义智能体。

Copilot 正在实现高对比度模式，现在可以把注意力转到[从 mission control 监控和引导智能体会话][next-lesson]。

## 资源

- [关于自定义智能体][custom-agents]
- [准备在组织中使用自定义智能体][org-custom-agents]
- [准备在企业中使用自定义智能体][enterprise-custom-agents]

---

| [← 上一课：GitHub Copilot cloud agent][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
