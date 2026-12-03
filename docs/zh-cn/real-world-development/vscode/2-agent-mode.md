---
title: "练习 2 - 使用 Copilot 代理模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

应用中最简单的更新通常也需要修改多个文件，并执行运行测试等操作。作为开发人员，通常需要定位所有相关文件、进行修改、运行测试、调试、找出遗漏的文件，再进行另一次更新……如此循环。

这正是 Copilot代理模式发挥作用之处。

Copilot代理模式在 IDE中具有更强的自主性。它的行为类似开发人员：先探索现有项目结构、执行必要更新、运行测试等任务，并自动修复发现的错误。下面探索如何使用代理模式为网站引入新功能。

> [!NOTE]
> 虽然名称相似，代理模式和 cloud agent面向两种不同体验。代理模式在 IDE中执行任务，可实现快速反馈和交互；cloud agent则作为异构伙伴，通过 Issue和拉取请求异步工作，像团队成员一样与你互动。

在本练习中，你将了解：

- Copilot代理模式如何探索项目、识别相关文件并进行协调修改。
- GitHub Copilot代理模式如何跨 UI和数据层实现新功能。
- 如何合并到代码库前审阅 Copilot代理模式生成的更改和测试。

## 场景

随着游戏列表不断扩大，希望允许用户按类别和发行商筛选。上一练习已添加发行商辅助函数，现在将使用 Copilot代理模式完成剩余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

开始修改前，先探索 Tailspin Toys网站，了解当前功能。

该网站是面向开发者主题桌面游戏的众筹平台，允许用户列出游戏并显示详情。它是一个在构建时将页面渲染为静态 HTML的单体 Astro应用。页面通过 Drizzle ORM直接在 frontmatter 中查询本地 SQLite数据库，不需要独立后端 API或客户端 UI框架。可复用的数据访问辅助函数位于 `src/lib/`，交互通过使用标准 DOM API的少量限定范围 Astro `<script>`添加。

### 启动网站

为简化网站运行，已提供 `npm run dev`任务，用于启动单个 Astro开发服务器。可在 GitHub Codespace中按以下步骤运行：

1. 返回 codespace。上一练习后应已回到 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）在 Codespace中打开新终端窗口。
3. 为筛选工作创建并切换到新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro开发服务器就绪后，应能看到类似以下地址的横幅：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果弹出对话框提示打开 `http://localhost:4321`浏览器窗口，请选择 **x**关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux）并选择终端中的 Astro服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 使用 codespace时，选择 Codespace终端中的 localhost URL链接会自动重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是指向托管 Web服务器的 codespace的私人隧道！

### 浏览网站

网站运行后，可探索其功能。主要功能包括：

- **主页**：显示含标题、图片和说明的桌面游戏列表。
- **游戏详情页**：选择游戏后，会进入包含标题、说明、发行商和类别等更多信息的详情页。

## 使用 Copilot浏览待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，请返回 codespace，打开 Copilot Chat面板，并选择 **New Chat**开始新的干净对话。每个练习中的模式和模型选择可能不同，相关步骤会在需要时说明。

网站初始实现虽然可用，但希望通过新功能增强它。先审阅待办事项。根据模板设置项目时，系统已自动创建 Issue待办事项；请 GitHub Copilot显示这些条目。

1. 在聊天视图的智能体下拉菜单中选择 **Agent**。**Agent**智能体可自主规划并跨文件实现更改、运行终端命令并调用工具。

   ![显示聊天视图中智能体选择器的截图。   ](../../../_images/shared-chat-mode-selector.png)

2. 在可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本工作坊作者并未表示偏好某一模型。构建工作坊时使用了 Claude Sonnet 4.5，因此练习中使用该模型。希望收到的代码建议相对一致，以确保良好体验。不过，由于 LLM具有概率性，你收到的建议可能与工作坊描述有所不同。这完全正常。

> [!NOTE]
> 由于 LLM具有概率性，Copilot可能使用不同的 MCP命令，但仍应能完成任务。

3. 发送以下提示词，请 Copilot查看 GitHub存储库中的 Issue待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```
4. 选择 **Continue**运行列出所有 Issue的命令。
5. 审阅生成的 Issue列表。

注意 Copilot会根据对用户最有用的内容为条目排序。

## 审阅说明文件

启动智能体生成代码前，最好审阅用于向 Copilot提供工作上下文的说明文件。你将使用[用户界面（UI）](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)文件，其中包含添加网站功能时的方法。

1. 在 codespace中打开 `.github/instructions/ui.instructions.md`。
2. 注意有关添加功能的总体指导，包括：
   - 架构概述。
   - 组件设计、可测试性和无障碍原则。
   - 指向各种文件类型专用说明文件的链接，包括：
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 说明文件允许引用其他说明文件和项目文件。路径相对于说明文件位置。这样可以复用、拆分复杂说明，并提供示例和模板。

## 实现筛选功能

要完成筛选，应用中至少需要三项更新：

- 在数据层（`src/lib/`）中添加或完善剩余筛选逻辑。
- 为筛选行为添加或更新测试。
- 更新游戏列表页以引入筛选 UI。

此外，在合并到代码库前，测试必须运行且通过。Copilot代理模式可以执行这些任务！

1. 可继续使用当前 Copilot对话，也可选择 **New Chat**开始新对话。
2. 选择 **Add Context**、**Instructions**和 **ui**作为说明文件。

   ![选择 UI说明文件示例的截图](../../../_images/ex3-select-instructions-file.png)

3. 确保聊天视图的智能体下拉菜单中仍选中 **Agent**。

   ![显示聊天视图中智能体选择器的截图。](../../../_images/shared-chat-mode-selector.png)

4. 确保模型仍为 **Claude Sonnet 4.5**。
5. 根据待办事项中的相关 Issue，提示 Copilot实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot开始探索项目、定位所需功能相关文件。它会找到数据层辅助函数、UI 和测试，然后开始修改文件并运行测试。

   ![显示 Copilot探索项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot会执行探索项目、修改文件和运行测试等多项任务。耗时取决于任务和代码库的复杂度。过程中，代码编辑器中可能出现 **Keep**和 **Undo**按钮。Copilot完成后，所有更改都会有 **Keep**或 **Undo**，无需在工作进行中逐一选择。

7. 根据 Copilot提示，选择 **Continue**运行测试。

   ![显示 Copilot Chat窗格询问是否运行测试的对话框截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能出现暂停，甚至测试失败。这没关系！Copilot会在代码生成和测试之间往复，直到任务完成且未发现错误。

   ![显示 Copilot代理模式完整聊天会话的截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 浏览生成的代码，检查潜在问题。

> [!CAUTION]
> 请记住，审阅 Copilot或任何 AI工具生成的代码始终很重要。

10. 返回运行中的网站浏览器，探索新功能！
11. 确信一切正常并审阅代码后，在 Copilot Chat窗口中选择 **Keep**。

## 总结与后续步骤

恭喜！本练习探索了如何使用 GitHub Copilot代理模式为 Tailspin Toys网站添加新功能。你了解了：

- GitHub Copilot代理模式如何跨 UI和数据层实现新功能。
- Copilot代理模式如何探索项目、识别相关文件并进行协调修改。
- 如何合并到代码库前审阅 Copilot代理模式生成的更改和测试。

现在[使用 Playwright MCP服务器测试功能][next-lesson]并为其创建拉取请求。

### 奖励探索练习——实现分页

随着游戏列表不断增长，需要启用分页。使用本练习所学技能，提示 Copilot更新网站以实现分页。代码注意事项包括：

- 遵循现有最佳实践，包括使用现有说明文件。
- 考虑希望如何实现分页，以及是否允许用户选择页面大小或硬编码。
- 编写提示词时，为 Copilot提供创建所需实现所需的充分指导。
- 可能需要与 GitHub Copilot迭代、请求更改并提供上下文。这是与 Copilot协作的常规流程！

## 资源

- [Copilot询问、编辑和代理模式：用途及何时使用][choose-mode]
- [VS Code中的代理模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
