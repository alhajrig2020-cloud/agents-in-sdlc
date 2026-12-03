---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几个练习中，你让 Copilot cloud agent 处理了三项独立任务，分别用于改善用户体验和添加功能。虽然 cloud agent 可以异步自主运行，但监控任务仍然很重要。

GitHub 提供了多种工具来管理分配给 cloud agent 的任务，包括 GitHub.com 上的[智能体页面][agents-page]。通过这个 mission control，可以查看所有带开放拉取请求（PR）的智能体任务、探索已执行的操作，甚至引导进行中的会话。

在本课中，你将：

- 浏览智能体页面以监控 cloud agent任务。
- 引导进行中的会话，请求附加功能。

## 场景

分配智能体创建高对比度模式后，团队认为此时也适合添加浅色模式。由于网站样式和切换功能已在更新，因此顺带添加该功能合乎逻辑。你希望引导智能体的工作，使其同时添加浅色模式和高对比度模式。

## 审阅 Copilot cloud agent任务

查看分配给 Copilot cloud agent 的所有任务的当前状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 注意主窗格和左侧窗格中的任务列表。你应能看到已分配给 Copilot 的任务，包括：
    - 更新代码库文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择其中一个正在运行的任务。审阅 Copilot 已执行的任务，这些任务可能包括：
    - 从存储库检出代码。
    - 为 Copilot 创建环境。
    - 设置 MCP 服务器。
    - 执行完成分配任务所需的各个步骤。

> [!NOTE]
> 列出的具体步骤会因 Copilot 工作状态和采用的方法而异。

4. 注意右侧出现的拉取请求（PR）窗格，可通过它查看 PR 和已更改的文件，以进行更多监控。

## 引导 cloud agent

既然已查看正在进行的任务，现在请 Copilot 在处理高对比度模式时，同时包含浅色模式切换。

1. 选择与添加高对比度模式相关的会话。确切标题会因 Copilot 使用的名称和当前工作状态而异。

    ![Mission control 中的无障碍会话    ](../../../_images/ex6-accessibility-session.png)

2. 观看几分钟会话，直到它显示已完成设置并开始工作。看到与以下内容类似的消息时，即表示已进入此阶段。
3. 在 **Steer active session while Copilot is working** 对话框中添加以下提示词：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![在智能体页面中突出显示引导会话对话框的 cloud agent任务截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd>发送提示词。
5. 注意 Copilot 如何确认提示词，并将其纳入工作流程。

## 让 Copilot 完成工作

与之前一样，Copilot 将开始处理更新后的任务！发送消息后，它会在完成当前步骤后，将新请求纳入工作流程。

和之前一样，这可能需要几分钟。现在正好暂停并回顾迄今为止学到和探索的内容。

## 总结与后续步骤

本课介绍了 Copilot 智能体页面，这是监控和引导 GitHub Copilot cloud agent任务的中央控制中心。通过 mission control，可以跟踪所有进行中和已完成的任务、审阅正在执行的工作，甚至重定向进行中的任务以调整范围或提供更多指导。

你探索了以下概念：

- 使用 mission control 和智能体页面监控 cloud agent任务。
- 重定向进行中的会话以请求附加功能。

Copilot 正完成无障碍功能的工作，现在可以把注意力转到[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
