---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审阅工作

在本实验中，你已与 GitHub Copilot 合作完成多项任务，目标是改善用户体验并添加功能。你请 Copilot 为代码添加文档、为设计团队构建相关游戏功能，并实现包括高对比度和浅色模式切换在内的无障碍功能。现在来探索代码更改，并在必要时向 Copilot 提供反馈以改进成果。

### 场景

正如前面多次强调的，生成式 AI 的加入不会改变软件设计和 DevOps的基本原则。始终应审阅生成的代码，并遵循常规 DevOps流程。基于此，在让团队其余成员开始审阅之前，请审阅 GitHub Copilot 针对文档、相关游戏功能和无障碍功能提出的建议。
## 安全与 GitHub Copilot cloud agent

由于 Copilot cloud agent异步且无人监督地执行任务，系统已施加若干安全约束以确保安全：

- Copilot 对存储库只有读取权限，对用于代码的分支只有写入权限。
- cloud agent在 GitHub Actions中运行，并创建独立、短暂的工作环境。
- 任何 GitHub Actions工作流在运行前都需要人工批准。
- [默认限制对外部资源的访问](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP服务器。
## 审阅生成的文档

先探索 GitHub Copilot cloud agent生成的第一个拉取请求（PR），即为代码添加文档。你将使用 GitHub.com上的标准 PR界面执行此任务。

> [!NOTE]
> 浏览 PR 时可能看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认只能有限访问外部资源，包括调用外部 MCP服务器。如有需要，可以[为 Copilot cloud agent自定义或禁用防火墙][agent-firewall]。

1. 在 github.com上返回存储库。
2. 选择 **Pull Requests** 打开拉取请求列表。
3. 打开标题类似于 **Add missing documentation**或更完整描述的拉取请求。

> [!NOTE]
> 如果 Copilot仍在处理任务，拉取请求会包含 **[WIP]**标记。此时请等待 Copilot完成；这可能需要几分钟，可休息片刻或回顾已学到的内容。

4. 工作完成后，选择 **Files changed**选项卡并审阅更改。

    ![Files changed 选项卡    ](../../../_images/shared-pr-files-changed.png)

5. 探索新更新的代码，其中包括新创建的 TSDoc 文档注释和其他文档。确切更改会有所不同。

    浏览更改时，请寻找 TSDoc 文档注释、TypeScript约定和注释头。这些内容来自练习 2开头审阅的自定义说明文件。

6. 审阅更新且一切正常后，返回 **Conversation**选项卡并向下滚动。
7. 应能看到部分工作流正在等待批准的指示。
8. 如果工作流在等待批准，请选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)
9. 工作流应会在拉取请求的检查区域排队。正常情况下，单个 Astro应用的项目检查应通过。完成可能需要几分钟。

## 向 GitHub Copilot 请求更改

在拉取请求上与 Copilot 协作不是单向过程。你也可以像标记团队其他成员一样，在拉取请求或代码行内评论中标记 Copilot。Copilot 会看到这些评论，并触发另一个会话来处理它们。由于结果具有非确定性，无法提供规定式的请求文本。可请求 Copilot 更新的例子包括：

- 在每个代码文件顶部添加注释头，简要说明文件用途。
- 为 TypeScript 和 Astro文件添加 TSDoc 文档注释。
- 创建 README，说明 Astro应用结构。

1. 添加评论，请求修改生成的文档，并像标记其他用户一样标记 **@copilot**。可使用上述建议之一，也可提出其他希望在代码库中看到的文档改进。
2. 选择 **View Session**查看 Copilot执行工作。注意 Copilot 会启动新会话进行更新。
3. 可选择 **Back to pull request**返回拉取请求。

    ![返回拉取请求](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，应能看到拉取请求中的新提交。
5. 选择 **Files changed**选项卡以审阅更改。

可继续迭代，直到满意。满意后，可将 PR从草稿转为可审阅状态，并合并到主分支。

![将 PR 转为可审阅状态](../../../_images/ex7-ready-for-review.png)

## 审阅相关游戏功能

现在返回 Copilot 为解决“在游戏详情页显示相关游戏”Issue而生成的 PR。

1. 在 GitHub.com上返回存储库。
2. 选择 **Pull Requests**选项卡。
3. 选择标题类似于 **Show related games on the game details page**或更完整描述的 PR。
4. 选择 **Files changed**选项卡，审阅其生成的代码。
5. 审阅更新且一切正常后，返回 **Conversation**选项卡并向下滚动。
6. 应能看到部分工作流正在等待批准的指示。
7. 如果工作流在等待批准，请选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)
8. 工作流应会在拉取请求的检查区域排队。正常情况下，单个 Astro应用的项目检查应通过。完成可能需要几分钟。
9. **可选：**可在 Codespace中切换到此分支，对相关游戏功能进行手动测试。打开 Codespace、打开终端并运行以下命令（将 `<branch-name>`替换为 Copilot创建的分支名，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已构建相关游戏功能！与之前一样，你可以与 Copilot cloud agent迭代请求更新。例如，可能希望调整显示的相关游戏数量，或确保添加注释头和 TSDoc 文档注释（请记住，这项要求是在更新自定义说明**之前**分配的！）。与之前一样，可在 **Conversation**选项卡中添加评论提出这些请求，Copilot 会看到评论并启动新会话。

## 审阅无障碍功能

最后审阅使用自定义无障碍智能体实现的无障碍功能。此 PR应同时包含练习 3中分配的高对比度模式，以及练习 4在 mission control中请求的浅色模式。

1. 在 GitHub.com上返回存储库。
2. 选择 **Pull Requests**选项卡。
3. 选择标题类似于 **Add high contrast mode to website**或更完整描述的 PR。

> [!NOTE]
> 如果 Copilot仍在处理任务，拉取请求会包含 **[WIP]**标记。此时请等待 Copilot完成；这可能需要几分钟。

4. 选择 **Files changed**选项卡，审阅其生成的代码。
5. 审阅实现时，特别留意：
   - 用于切换模式的切换 UI组件。
   - 使用本地存储持久保存用户偏好。
   - 高对比度和浅色模式的 CSS或样式更改。
   - 无障碍属性（ARIA标签、键盘导航等）。
   - 管理模式切换的任何 JavaScript/TypeScript代码。

6. 审阅更新且一切正常后，返回 **Conversation**选项卡并向下滚动。
7. 应能看到部分工作流正在等待批准的指示。
8. 如果工作流在等待批准，请选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)
9. 工作流应会在拉取请求的检查区域排队。正常情况下，单个 Astro应用的项目检查应通过。完成可能需要几分钟。
10. **可选：**可在 Codespace中切换到此分支，手动测试无障碍功能。打开 Codespace、打开终端并运行以下命令（将 `<branch-name>`替换为 Copilot创建的分支名）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，并在浏览器中测试高对比度和浅色模式切换，以确保它们按预期工作，并在页面重新加载后保持状态。

注意自定义无障碍智能体如何引导 Copilot按照无障碍最佳实践实现这些功能。如果发现任何无障碍问题或改进建议，可以像之前的 PR一样，在评论中标记 **@copilot**请求更新。

## 可选练习——继续委托

当你能交付真实待办事项并把注意力转向其他事务时，cloud agent的效果最佳。可为存储库创建更多 Issue并分配给 Copilot。构想包括：

- 在游戏详情页创建支持者兴趣表。
- 在游戏列表页实现分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成 Cloud agent学习路径。在这些课程中，你：

- **检查了此存储库附带的自定义说明文件**，以便稍后看到它们在 cloud agent输出中的影响。
- **将 Issue 分配给 Copilot cloud agent**，并观察它设置环境、规划并异步执行。
- **创建并使用无障碍自定义智能体**，添加高对比度和浅色模式切换。
- **使用 Copilot 智能体页面作为 mission control**，在会话进行中监控并引导无障碍会话。
- **审阅 cloud agent的拉取请求并迭代**，通过标记 `@copilot`请求更改并批准工作流。

## 审阅与后续步骤

你已完成 Cloud agent学习路径。如果希望继续探索，其他学习路径可补充此处练习的内容：

- 🖥️ **[VS Code学习路径](../../vscode/)**：直接在 IDE中探索 Copilot Chat代理模式和 MCP集成。
- 💻 **[CLI学习路径](../../cli/)**：在终端交付两个已审阅的更改，使用计划和自动驾驶模式、智能体技能、自定义 QA智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate`回到 cloud agent。

在自己的存储库中，可尝试以下后续构想：

- 将重构或测试覆盖率 Issue分配给 cloud agent。
- 为其他领域创建自定义智能体。
- 为其他技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub Issue 分配给 Copilot][assign-issue]
- [Copilot cloud agent设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot cloud agent防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
