---
title: "练习 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义说明][previous-lesson] |
|:--|

几乎没有组织不受技术债务困扰。未解决的安全问题、需要更新的遗留代码，或者因没有时间实现而积压的功能请求，都可能成为技术债务。GitHub Copilot 的 cloud agent 可执行更新代码和添加功能等任务，且工作方式高度自主。智能体完成工作后，会生成供人类开发人员审阅的草稿 PR。这可让繁琐任务交给智能体，加速开发进程，并释放开发人员的精力以关注全局。

你将通过 Copilot cloud agent探索：

- 自定义生成代码的环境。
- 确保操作安全执行。
- 清晰界定 Issue 范围的重要性。
- 将 Issue 分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务希望解决。最初创建网站的承包商没有妥善处理文档，甚至完全没有文档。第一步是希望在应用中所有导出函数上添加 TSDoc 文档注释。

此外，设计团队希望改进游戏发现体验。希望每个游戏详情页都显示相关游戏——即同一类别中的其他标题——以便访客继续浏览。设计团队目前不要求完善实现，只希望获得可用于验收测试 UX 的内容。这是一个阻碍因素，但目前还有更高优先级的问题。

这两项任务都很容易被降级优先级，是分配给 Copilot cloud agent的理想任务。Copilot cloud agent可异步处理它们，让开发人员专注其他工作，稍后再审阅 Copilot的成果并确认一切符合预期。
## GitHub Copilot cloud agent简介

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可在后台执行任务，方式与人类开发人员相似。与人类协作一样，可以通过多种方式完成，包括[将 GitHub Issue 分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建用于跟踪进度的草稿拉取请求、设置环境并开始工作。你可在会话进行中或完成后深入查看。准备好审阅建议方案时，Copilot 会在拉取请求中标记你！

## 清晰界定说明范围的重要性

GitHub Copilot 中没有魔法，也不能跳过思考。即使看似直接的操作，在深入后仍可能具有复杂性，因此请[留意如何为 Copilot cloud agent界定任务范围][cloud-agent-best-practices]。将它视为 AI结对编程伙伴：分阶段工作、学习、实验并随时调整。生成式 AI 的加入不会改变软件开发的基本原则。

## 此存储库中的自定义说明

之前的练习介绍了自定义说明及其如何引导 Copilot。如果已完成自定义说明动手练习，就已看到 `.github/copilot-instructions.md`的作用；如果尚未完成，此时可以快速查看。在分配工作给 Copilot cloud agent前，只读查看存储库中现有的说明文件，以便稍后观察它们的影响。

在存储库的 GitHub Web UI或已运行的 codespace中打开以下文件：

- `.github/copilot-instructions.md`：审阅 **Code standards**部分，尤其是 TypeScript约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：注意 `applyTo`前置元数据，它将说明限定到 `**/*.test.ts`文件。

下一节将 `Code lacks documentation`Issue 分配给 cloud agent时，请留意生成的拉取请求中的 TSDoc 文档注释、TypeScript约定和注释头——这些都来自说明文件。稍后的练习审阅 PR 时会再次指出。

## 为 Copilot cloud agent设置开发环境

无论参与者是谁，创建代码通常都需要特定环境并运行一些设置脚本，以确保状态正常。将任务分配给以类似软件工程方式工作的 Copilot 时也是如此。

cloud agent使用 [GitHub Actions][github-actions]作为工作环境。可创建[特殊设置工作流][setup-workflow]来自定义环境，该工作流配置在 `.github/workflows/copilot-setup-steps.yml`中，并在智能体开始工作前运行。这可让环境访问所需开发工具和依赖项。实验室已预先配置此工作流，以确保 Copilot 能访问 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及单个 Astro应用已迁移并初始化的 SQLite数据库：

```yaml
name: "Copilot Setup Steps"

# 可从仓库的 **Actions** 选项卡测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 将权限设置为完成步骤所需的最低权限。Copilot 将获得自己的令牌来执行操作。
    permissions:
      # 如果要在设置步骤中克隆仓库，例如安装依赖项，需要 `contents: read` 权限。如果设置步骤中不克隆仓库，Copilot 会在步骤完成后自动执行。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端和应用设置：Node.js（整个应用现在使用 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，使构建和测试具有可用数据。
      - name: Set up the database
        run: npm run db:setup
```

它看起来与其他 GitHub 工作流文件相同，但有几个关键点：

- 包含一个名为 `copilot-setup-steps`的单一作业。Copilot 开始处理拉取请求前，该作业会在 GitHub Actions中执行。
- 注意 `workflow_dispatch`触发器，允许从存储库的 **Actions**选项卡手动运行工作流。这可用于测试工作流是否成功运行，而无需等待 Copilot运行。

## 添加文档

每个人都理解文档的重要性，但多数项目要么信息过时，要么完全缺少文档。这类技术债务常常得不到处理，会降低生产力，使维护代码库或引入新开发人员变得更加困难。幸运的是，Copilot 擅长创建文档，这是分配给 Copilot cloud agent的理想 Issue。智能体会在后台生成所需文档。后续练习将审阅其成果。

1. 在新浏览器标签页中打开 github.com上的存储库。
2. 选择 **Issues**选项卡。
3. 选择 **New issue** 打开新 Issue 对话框。
4. 选择 **Blank issue** 创建新 Issue。
5. 将 **Title**设为 `Code lacks documentation`。
6. 将 **Description**设为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建 Issue。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。

  ![将 Copilot 分配给 Issue  ](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

  ![Copilot 分配详情](../../../_images/ex4-assign-copilot-details.png)

10. 选择 **Pull Requests**选项卡。
11. 打开新生成的拉取请求（PR），标题通常类似 `[WIP]: Code lacks documentation`。如果列表中尚未出现新的 PR，请稍等片刻并刷新浏览器。
12. 几分钟后，应能看到 Copilot 已创建待办事项列表。

> [!NOTE]
> Copilot 待办事项列表可能需要几分钟才会显示。此时它正在创建环境（运行上述工作流）、分析项目并确定解决问题的最佳方法。

13. 审阅列表及它将完成的任务。
14. 向下滚动 PR时间线，应会看到 Copilot 已开始处理 Issue 的更新。
15. 选择 **View session**按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口才能看到更新后的指示器。

16. 注意可滚动查看实时会话，以及 Copilot 如何解决问题，包括探索代码、理解状态、暂停思考并决定合适计划，以及创建代码。

这可能需要几分钟。Copilot cloud agent的主要目标之一是异步执行任务，让我们专注其他工作。现在可利用此优势：将另一项任务分配给 Copilot cloud agent，同时关注在应用中添加功能的代码工作。

## 在游戏详情页添加相关游戏部分

如前所述，GitHub Copilot cloud agent的一大优势是分工协作：你可以专注一组任务，同时智能体处理另一组任务。为设计团队添加相关游戏部分可能不会耗时很久，但节省的时间可用于其他任务。现在将它分配给 Copilot cloud agent！

1. 在 github.com上返回你的存储库。
2. 选择 **Issues**选项卡。
3. 选择 **New issue** 打开新 Issue 对话框。
4. 选择 **Blank issue** 使用空模板。
5. 将 **Title**设为 `Show related games on the game details page`。
6. 将 **Description**设为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. 选择 **Create** 创建 Issue。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。

  ![将 Copilot 分配给 Issue](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

不久后，Issue的首条评论上应会出现 👀，表示 Copilot 已开始工作！

![Copilot 使用眼睛表情表示正在处理 Issue](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在专心处理第二项请求！Copilot cloud agent的工作方式类似软件工程师，因此无需持续监控，完成后再审阅即可。现在转向创建和使用自定义智能体。

## 总结与后续步骤

本课介绍了 [GitHub Copilot cloud agent][copilot-agents]。通过 cloud agent，可将 Issue 异步分配给 Copilot处理，以解决技术债务、创建新功能或将代码从一种框架迁移到另一种框架。

你探索了以下概念：

- 自定义生成代码的环境。
- 确保操作安全执行。
- 清晰界定 Issue 范围的重要性。
- 将 Issue 分配给 Copilot。

cloud agent正在后台勤奋工作，现在可以转向创建和使用自定义智能体。[Copilot cloud agent也可以使用 MCP服务器][cloud-agent-mcp]，并可使用之前模块中探索过的自定义说明。

## 资源

- [关于 Copilot cloud agent][copilot-agents]
- [将 GitHub Issue 分配给 Copilot][assign-issue]
- [Copilot cloud agent设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
