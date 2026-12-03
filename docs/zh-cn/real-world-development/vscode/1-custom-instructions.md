---
title: "练习 1 - 自定义说明（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：代理模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果某项任务需要以特定方式完成，或者 Copilot 应了解相关背景信息，就应确保这些上下文可供访问。[说明文件][instruction-files]是向 Copilot 提供代码生成指导的主要方式之一。

在本练习中，你将：

- 探索项目级上下文、编码指南和文档标准如何通过存储库自定义说明及按路径限定的说明文件传递给 Copilot，
- 在现有说明下生成筛选功能的第一个数据切片（发行商辅助函数），
- 在 `.github/copilot-instructions.md`中添加新的存储库级标准，
- 重新运行相同提示词并观察生成代码采用新标准，
- 将说明更新和筛选切片提交到 `main`，以便下个练习中的 Copilot 使用更新后的指导。

> [!CAUTION]
> 生成的代码可能偏离所设定的部分标准。Copilot具有非确定性。本练习的重点是观察更新说明后行为变化的趋势，而不是逐字符匹配输出。

## 说明文件

### 场景

作为优秀的开发团队，Tailspin Toys 制定了一套开发实践指南和要求，包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代感。
- 应以 TSDoc 文档注释的形式将文档添加到代码中。
- 每个文件开头应添加注释块，说明文件的用途。

通过说明文件，可确保 Copilot 获得所需信息，以符合上述实践执行任务。

### 自定义说明

自定义说明允许你向 Copilot 提供上下文和偏好，使它更好地理解编码风格和需求。这项强大功能可帮助引导 Copilot 给出更相关的建议和代码片段。你可以指定首选编码规范、库，甚至希望包含的注释类型。说明可用于整个存储库，也可用于特定文件类型以提供任务级上下文。

说明文件分为两种：

- `.github/copilot-instructions.md`：一个为存储库的**每个**请求发送给 Copilot 的说明文件。它应包含适用于大多数聊天或 CLI 请求的项目级信息，例如技术栈、所构建内容概览、最佳实践和其他全局指导。
- `.github/instructions/*.instructions.md`：可针对特定任务或文件类型创建，用于提供特定语言（如 TypeScript 或 Astro）或创建 UI组件、新单元测试等任务的指南。

> [!NOTE]
> 在 IDE 中，说明文件仅用于 Copilot Chat中的代码生成，不用于代码补全或下一编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot cloud agent 在生成代码时都会使用存储库级说明和带 `applyTo`前置元数据的 `*.instructions.md`文件。
>
> 最后，Copilot [支持使用其他标准的说明文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md文件。

### 管理说明文件的最佳实践

创建说明文件的完整讨论超出本工作坊范围。不过，示例项目中的例子展示了一种代表性方法。总体而言：

- 将 `copilot-instructions.md`中的说明聚焦于项目级指导，如所构建内容的描述、项目结构和全局编码标准。
- 使用 `*.instructions.md`为文件类型（单元测试、Astro组件、数据层）或特定任务提供说明。
- 使用自然语言，保持指导清晰，并提供代码应有或不应有外观的示例。

创建说明文件没有唯一方式，使用 AI也没有唯一方式。通过实验，你会发现最适合项目的方法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应维护完善的说明文件集合。在探索本项目时，你会发现其中包含多种任务的说明文件，包括 [UI更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot也能帮助生成说明文件；每个界面的操作方式略有不同（例如 VS Code中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI中的 `/init`）；与当前界面相关时，本课程会说明。
>
> 寻找模板或起点？探索 [awesome-copilot][awesome-copilot]，其中包含说明文件、自定义智能体及其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
## 探索此项目中的自定义说明文件

花一点时间阅读此存储库附带的说明文件：一个核心的 `copilot-instructions.md`和用于各种任务的 `*.instructions.md`集合。在编辑器或 GitHub Web UI中打开它们。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览该文件，注意项目的简要说明以及 **Agent notes**、**Code standards**、**Scripts**和 **Repository Structure**等部分。在 **Code standards**下，注意嵌套的 **GitHub Actions Workflows**指导。它适用于与 Copilot的任何交互。
3. 打开 `.github/instructions`文件夹并查看其中的文件。注意其中包含 Astro 文件、Drizzle 数据层、测试等方面的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo`字段——它设置相对于存储库根目录的 glob，决定说明适用于哪些文件。例如，任何 TypeScript测试文件（如匹配 `**/*.test.ts`的文件）都会匹配。
5. 注意该项目创建单元测试的专用说明。
6. 最后打开 `.github/instructions/drizzle.instructions.md`并滚动到底部。注意它指向其他说明文件（如 `unit-tests.instructions.md`）以及项目中现有文件的链接。这样可以将较大的说明集拆分为较小、可复用的文件，并在生成代码时引导 Copilot参考示例。（其中的路径相对于说明文件，而非存储库根目录。）

> [!NOTE]
> `copilot-instructions.md`中的 **Code formatting requirements**部分记录了项目编码标准，但尚未要求在代码中添加文档。下一步将添加 TSDoc文档注释和文件注释头的规则。
## 为更改创建分支

现在遵循最佳实践，为更改创建分支。

1. 从上一练习中返回你的 codespace。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 在更新说明前使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，请返回 codespace，打开 Copilot Chat面板，并选择 **New Chat**开始新的干净对话。每个练习中的模式和模型选择可能不同，相关步骤会在需要时说明。

要查看自定义说明的影响，先在当前说明文件下发送提示词。稍后更新说明并重新发送相同提示词，观察差异。

1. 关闭前面练习中打开的编辑器标签页，使 Copilot仅获取所需上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot知道辅助函数应放置的位置。
3. 在聊天视图的智能体下拉菜单中选择 **Agent**，让 Copilot应用文件更改。

   ![显示聊天视图中智能体选择器的截图。   ](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示词：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot会探索项目，并应用代码更新，通常涉及辅助函数文件及其测试。
6. 注意建议的辅助函数是一个带类型的函数，它以 `db`客户端作为第一个参数，并返回带类型的发行商数组——这是来自 `.github/instructions/drizzle.instructions.md`（适用于 `src/lib/*.ts`）的数据层约定。
7. 注意建议的代码**缺少** TSDoc文档注释和文件级注释头。

> [!CAUTION]
> 由于 Copilot具有概率性，即使未明确要求，它也可能添加文档注释。如果发生这种情况也没有问题——更新说明后**一致性**的改进才是重点。

## 添加新的存储库标准

正如前面所强调的，`.github/copilot-instructions.md`旨为 Copilot提供项目级信息。现在确保项目编码标准已记录，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements**部分，大约位于第 27 行附近。注意它记录了项目编码标准，但尚未规定代码内文档，这也是生成的辅助函数没有文档注释的原因。
3. 在现有标准正下方添加以下 Markdown，指导 Copilot添加文件注释头和 TSDoc文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 正如上一课所见，说明文件可在存储库级别（`.github/copilot-instructions.md`）创建，用于全局指导，也可作为 `*.instructions.md`文件，用于特定语言、文件类型或任务。对于刚添加的文档注释规则等项目级标准，存储库级文件是合适的存放位置。
## 重新运行提示词并观察变化

1. 返回 Copilot Chat并选择 **New Chat**清空缓冲区。
2. 点击 `src/lib/publishers.ts`，让 Copilot聚焦正确文件。
3. 发送与之前相同的提示词：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 注意建议的文件现在以类似以下注释块开头：

   ```typescript
   /**
    * Tailspin Toys Crowd Funding 平台的发布者数据访问辅助函数。
    * 提供从数据库检索发布者信息的函数。
    */
   ```

5. 注意建议的函数现在包含类似以下 TSDoc注释：

   ```typescript
   /**
    * 返回包含所有发布者 ID 和名称的列表。
    *
    * @param db - Drizzle 数据库客户端。
    * @returns 一个解析为发布者对象数组的 Promise。
    */
   ```

你已引导 Copilot遵循新的项目标准，并将其应用于下个练习将依赖的实际代码。

## 提交说明并推送分支

说明文件与存储库中的任何其他资产一样，由相同源代码管理方法管理。现在提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端窗口。
2. 在终端中运行以下命令确认说明更新和辅助函数更改存在：

   ```bash
   git status
   ```

3. 在终端中暂存并提交说明更新及 Copilot为辅助函数基础所更改的每个文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示其他相关更新（例如测试），也请添加这些文件。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 在终端中将分支推送到存储库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送后，应创建拉取请求，并将其关联到待办事项中的说明标准 Issue。可以手动执行，但 Copilot可通过项目已连接的 GitHub工具代为处理。提示 Copilot查找 Issue、创建关闭该 Issue的 PR，然后合并。

> [!NOTE]
> 这是首次让 Copilot代表你操作 GitHub。项目模板已在工作区中连接 GitHub工具，因此无需设置；Copilot首次使用某项工具时，VS Code可能提示登录 GitHub。按照提示允许即可。稍后练习将学习这种连接（模型上下文协议）的工作方式。

1. 在 codespace中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat视图，并确保智能体选择器中选中 **Agent**。
3. 请 Copilot查找与更新说明文件相关的 Issue，并从当前分支创建一个同时描述说明更新和发行商辅助函数基础的 PR：

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot开始查找 Issue并创建 PR。
5. 当提示 **Allow**Copilot代你执行 GitHub操作时，审阅命令并根据需要选择 **Allow**。
6. PR创建后，请 Copilot合并 PR，并通过以下提示词将分支切回 main：

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 当提示 **Allow**Copilot代你执行 GitHub操作和运行 shell命令时，审阅命令并根据需要选择 **Allow**。

你已在 GitHub Copilot的帮助下创建并合并了一个拉取请求！

## 总结与后续步骤

你已探索 Copilot如何从本项目的说明文件获取上下文，然后在 VS Code中使用 Copilot Chat完成：

- 发送代码生成提示词，并观察现有说明下的 Copilot产出，
- 在 `.github/copilot-instructions.md`中添加新的存储库级标准，
- 重新运行相同提示词并观察建议代码采用新标准，
- 将说明更新和辅助函数基础提交到 `main`，供下一练习构建。

接下来，将在[代理模式][next-lesson]中使用这些说明，让 Copilot在代码库中添加新功能。

## 资源

- [GitHub Copilot 自定义说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好的 Copilot自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot个人自定义说明][personal-instructions]
- [awesome-copilot——说明文件和其他资源的集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
