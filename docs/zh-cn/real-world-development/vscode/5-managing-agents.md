---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

将 GitHub Copilot 设置为代理模式后，它会自主工作——探索代码库、提出更改、编辑文件并运行命令。由于这些工作正在你的机器上实时发生，VS Code 中的 Copilot Chat 会实时显示每次工具调用和每次文件编辑。你可以在行内审阅每个差异、接受或拒绝各项更改，并通过后续提示引导对话，以在不离开编辑器的情况下完善或扩展工作。

在本练习中，你将：

- 实时监控无障碍智能体的工作。
- 审阅并接受建议的文件编辑。
- 在会话进行中引导智能体添加与高对比度并存的浅色模式切换。

## 场景

你在[练习 4][previous-lesson]中使用的无障碍自定义智能体正在实现高对比度模式。工作进行期间，设计团队提出了附加要求——用户如果觉得默认主题过暗，还希望有浅色模式切换。无需从头开始新对话，而是在现有会话中引导智能体扩展工作。

## 监控 Copilot 的进度

Copilot Chat 视图会显示智能体执行的每个步骤，包括浏览的文件、运行的命令和提出的编辑。每项文件编辑都会以差异和 **Keep** / **Undo** 控件的形式在聊天中内联显示。

1. 返回练习 4 中的 Copilot Chat视图。
2. 智能体工作时，滚动聊天查看每次工具调用的结果。你会看到文件读取、文件编辑，以及它要求运行的任何终端命令。
3. 智能体提出文件编辑时，会以内联方式显示差异：
    - 选择 **Keep**接受更改。
    - 选择 **Undo**撤销更改，让智能体重新尝试。
4. 也可打开聊天顶部的 **Files changed**指示器，查看智能体在此会话中修改的完整工作集。

> [!NOTE]
> 如果工具调用请求权限（例如运行终端命令），智能体会暂停并显示 **Allow**提示。仅批准你认可的命令。

5. 等待智能体完成高对比度模式实现。你应会看到总结所作更改的最终消息。

## 引导智能体添加浅色模式

高对比度模式已经就位，现在继续使用相同对话添加浅色模式切换。由于继续使用相同聊天会话，智能体会保留之前工作的上下文，包括接触过的组件、采用的样式方法和设置的本地存储模式。

1. 在 Copilot Chat 输入框中发送以下后续提示词：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 智能体会从中断处继续工作，探索已做出的更改，并为浅色模式提出附加内容。
3. 每项新编辑落地时都要审阅，就像审阅高对比度更改一样。对每个差异使用 **Keep**或 **Undo**。
4. 如果智能体朝着不希望的方向进行，例如尝试以不合适的方式重构切换 UI，可使用聊天输入框旁的 **Stop**按钮停止它，然后发送澄清的后续消息。

> [!TIP]
> 引导进行中的会话比重新开始更快。可使用后续提示词请求调整（例如“简化 CSS——使用 CSS变量而不是重复选择器”）、纠正方向（例如“不要添加第三个切换控件，将浅色模式集成到现有设置面板中”），或扩展范围（例如“还为两个切换控件添加键盘快捷键”）。

## 审阅工作集

提交工作前，快速检查智能体接触过的所有内容。

1. 打开 VS Code 中的 **Source Control**视图。
2. 审阅完整的已更改文件列表。应能看到 Astro组件、样式和相关测试的更新。
3. 打开几个已更改的文件并浏览差异。确认已体现自定义智能体的无障碍模式，包括 ARIA 属性、键盘导航、语义化 HTML，以及通过本地存储实现持久化。
4. 满意后，在 Source Control 面板中暂存并提交更改。在[下一课][next-lesson]中发布这些更改。

## 总结与后续步骤

你使用 Copilot Chat 代理模式监控并引导进行中的会话——在每项文件编辑落地时审阅、接受或拒绝更改，并发送后续提示词，在不丢失上下文的情况下扩展工作。

在本课中，你探索了：

- 实时监控智能体工作。
- 接受或拒绝各项文件编辑。
- 通过后续提示词在会话进行中引导智能体。

在[下一课][next-lesson]中，你将把无障碍工作发布为拉取请求，并审阅本工作坊中本地自定义智能体产生的更改。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用代理模式][agent-mode]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
