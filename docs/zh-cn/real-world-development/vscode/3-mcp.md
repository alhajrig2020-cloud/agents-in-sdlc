---
title: "练习 3 - 使用 Playwright MCP 服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：代理模式][previous-lesson] · [下一课：自定义智能体 →][next-lesson]

你刚刚使用代理模式构建了筛选功能。打开拉取请求前，应确认它确实能在浏览器中正常工作。无需亲自逐步操作，而是连接 **Playwright MCP服务器**，让 Copilot驱动真实浏览器测试功能，然后发布分支并打开 PR。

在本练习中，你将：

- 了解模型上下文协议（MCP）以及 MCP服务器如何通过新工具扩展 Copilot，
- 将 Playwright MCP服务器添加到工作区，
- 请 Copilot使用它在浏览器中手动测试筛选功能，
- 发布分支并为筛选工作创建拉取请求。

## 什么是模型上下文协议（MCP）？

代理模式能够访问编辑器之外的资源时会更加强大。模型上下文协议（MCP）正是 Copilot实现这一点的方式——它是智能体与外部工具和服务通信的标准方法。

![代理模式内部工作及其如何与上下文、LLM和工具交互的示意图，包括 MCP服务器和 VS Code扩展提供的工具](../../../_images/ex1-mcp-diagram.png)

[模型上下文协议（MCP）](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)为 AI智能体提供了与外部工具和服务通信的方式。通过 MCP，AI智能体可实时与外部工具和服务通信，从而访问最新信息（使用资源）并代表你执行操作（使用工具）。

这些工具和资源通过 MCP服务器访问；MCP服务器充当 AI智能体与外部工具和服务之间的桥梁。MCP服务器负责管理 AI智能体与外部工具（如现有 API或 NPM包等本地工具）之间的通信。每个 MCP服务器代表一组不同的工具和资源。

常用的现有 MCP服务器包括：

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**：提供用于管理 GitHub存储库的一组 API，可执行创建存储库、更新现有存储库以及管理 Issue和拉取请求等操作。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**：使用 Playwright提供浏览器自动化功能，可执行打开网页、填写表单和选择按钮等操作。

还有许多其他 MCP服务器可提供不同工具和资源。GitHub 提供 [MCP registry](https://github.com/mcp)，以提高生态系统的可发现性和贡献便利性。

> [!CAUTION]
> 在安全方面，应像对待项目中的其他依赖项一样对待 MCP服务器。使用前，请仔细审阅源代码、验证发布者，并考虑安全影响。只使用可信的 MCP服务器，并谨慎授予敏感资源或操作的访问权限。
## 审阅 MCP配置

`.vscode/mcp.json`文件配置此 VS Code工作区中可用的 MCP服务器。

1. 在 codespace中打开 `.vscode/mcp.json`。
2. 应能看到已为你配置的 `github`服务器：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

此 `github`条目随项目模板提供，这就是上一练习中 Copilot能够读取待办事项的原因。它使用[远程 GitHub MCP服务器][remote-github-mcp-server]，无需本地安装——VS Code通过 HTTP连接到它；首次使用其中一个工具时需通过 GitHub身份验证。

## 添加 Playwright MCP服务器

现在添加第二个服务器。[Playwright MCP服务器][playwright-mcp-server]为 Copilot提供可控制的浏览器，正好用于测试功能。

1. 在 `.vscode/mcp.json`中，在 `github`旁添加 `playwright`条目，使文件如下：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. 保存文件。

与远程 `github`服务器不同，`playwright`是**本地**服务器：VS Code通过运行 `npx @playwright/mcp@latest`在你的机器上启动它。`--headless`标志告诉 Playwright在无可见窗口的情况下运行浏览器；在没有桌面界面的 codespace中这是必需的。

> [!NOTE]
> Tailspin Toys项目已使用 Playwright进行端到端测试，因此 Playwright所需浏览器通常已安装。如果 Copilot稍后报告缺少浏览器，请让它运行 `npx playwright install chromium`并重试。

## 启动并信任服务器

VS Code会**按需**启动 MCP服务器——首次需要某服务器的工具时，VS Code会启动它并请你确认是否信任。

1. 在 `.vscode/mcp.json`中，`playwright`条目上方会出现 **Start**操作。选择它以立即启动服务器并确认配置正确。
2. 如果 VS Code要求确认是否信任服务器，请审阅配置并选择信任，以允许服务器启动。

手动启动是可选的；如果跳过，VS Code会在下一步 Copilot首次需要工具时启动服务器，并提示你信任它。

## 测试筛选功能

[Playwright MCP服务器][playwright-mcp-server]为 Copilot提供真实浏览器。智能体可打开页面、导航、应用筛选，并向你报告结果，而无需你亲自逐项操作——这是确认功能符合预期且不离开对话的最快方式。

底层中，Playwright MCP服务器根据页面的[无障碍树][playwright-mcp-server]而非截图工作。这意味着智能体会像辅助技术一样，根据结构化、带标签的元素（按钮、链接、列表项）进行推理；一次快速功能检查也能兼作轻量级无障碍检查。

服务器已连接且应用正在运行时，请 Copilot测试刚构建的筛选功能：

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot会通过 Playwright MCP服务器启动浏览器，逐步执行，并报告发现。对照 Issue中的验收标准审阅摘要；如果发现异常，请提出后续问题，或让它先修复代码再打开拉取请求。

> [!NOTE]
> 此测试要求应用运行在 `http://localhost:4321`。如果已停止开发服务器，请先重新启动，再发送提示词。首次使用 Playwright MCP服务器时，Copilot可能需要下载浏览器；如果报告缺少浏览器，请让它运行 `npx playwright install chromium`并重试。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
## 发布分支并创建拉取请求

确认功能正常后，即可打开拉取请求（PR），供团队审阅。第一步是发布 `filtering-vscode`分支。

1. 在 codespace中打开 **Source Control**面板，并审阅 Copilot所作更改。
2. 选择 **+**图标暂存更改。
3. 使用 **Sparkle**按钮生成提交消息。

   ![显示更改的 Source Control 面板截图](../../../_images/ex3-source-control-changes.png)

4. 选择 **Publish**将分支推送到存储库。

## 创建拉取请求

有多种方式可创建拉取请求，包括 github.com和 GitHub命令行界面（CLI）。既然已经使用 GitHub Copilot，现在让它代为创建 PR！它能找到相关 Issue并创建关联 PR。

1. 打开 Copilot Chat面板并选择 **New Chat**开始新会话。
2. 确保智能体下拉菜单中选择 **Agent**，以便 Copilot使用 GitHub工具。
3. 请 Copilot为你创建 PR：

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 根据提示选择 **Continue**，允许 Copilot执行收集信息和操作所需的任务。首次使用 GitHub工具时，可能会提示登录 GitHub；按照提示允许即可。
5. 注意 Copilot如何搜索 Issue、找到正确条目并创建 PR。
6. 选择 Copilot生成的链接审阅拉取请求，但暂时**不要合并**。

## 总结与后续步骤

恭喜！在本练习中，你：

- 了解了模型上下文协议（MCP）以及 MCP服务器如何通过新工具扩展 Copilot，
- 将 Playwright MCP服务器添加到工作区，
- 在发布前使用它在浏览器中手动测试筛选功能，
- 发布分支并为筛选工作打开拉取请求。

你使用 MCP服务器**测试**了功能——但 MCP只是扩展 Copilot的一种方式。接下来，[创建自定义智能体][next-lesson]，以简化无障碍审阅等聚焦任务。

## 资源

- [MCP到底是什么，为什么大家都在谈论它？][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code中的 MCP服务器][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
