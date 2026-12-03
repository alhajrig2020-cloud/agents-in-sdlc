---
title: "练习 1 - 自定义说明（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot cloud agent →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果某项任务需要以特定方式完成，或者 Copilot 应了解相关背景信息，就应确保这些上下文可供访问。[说明文件][instruction-files]正是提供此类指导的方式，Copilot 不仅能理解要做什么，还能理解应如何完成。

在本练习中，你将：

- 探索项目级上下文、编码指南和文档标准如何通过存储库自定义说明及按路径限定的说明文件传递给 Copilot，
- 在 `.github/copilot-instructions.md` 中添加一项新的存储库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 路径不同，本练习不会执行前后对比提示。Copilot cloud agent 会在 GitHub Issue 上异步工作，因此很难实时并排展示影响。稍后审阅 cloud agent 创建的拉取请求时，将能看到说明文件的影响。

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
> 在 IDE 中，说明文件仅用于 Copilot Chat 中的代码生成，不用于代码补全或下一编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot cloud agent 在生成代码时都会使用存储库级说明和带 `applyTo` 前置元数据的 `*.instructions.md` 文件。
>
> 最后，Copilot [支持使用其他标准的说明文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md 文件。

### 管理说明文件的最佳实践

创建说明文件的完整讨论超出本工作坊范围。不过，示例项目中的例子展示了一种代表性方法。总体而言：

- 将 `copilot-instructions.md`中的说明聚焦于项目级指导，如所构建内容的描述、项目结构和全局编码标准。
- 使用 `*.instructions.md` 为文件类型（单元测试、Astro组件、数据层）或特定任务提供说明。
- 使用自然语言，保持指导清晰，并提供代码应有或不应有外观的示例。

创建说明文件没有唯一方式，使用 AI 也没有唯一方式。通过实验，你会发现最适合项目的方法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应维护完善的说明文件集合。在探索本项目时，你会发现其中包含多种任务的说明文件，包括 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也能帮助生成说明文件；每个界面的操作方式略有不同（例如 VS Code中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`）；与当前界面相关时，本课程会说明。
>
> 寻找模板或起点？探索 [awesome-copilot][awesome-copilot]，其中包含说明文件、自定义智能体及其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
## 探索此项目中的自定义说明文件

花一点时间阅读此存储库附带的说明文件：一个核心的 `copilot-instructions.md`和用于各种任务的 `*.instructions.md`集合。在编辑器或 GitHub Web UI中打开它们。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览该文件，注意项目的简要说明以及 **Agent notes**、**Code standards**、**Scripts**和 **Repository Structure**等部分。在 **Code standards**下，注意嵌套的 **GitHub Actions Workflows**指导。它适用于与 Copilot 的任何交互。
3. 打开 `.github/instructions`文件夹并查看其中的文件。注意其中包含 Astro 文件、Drizzle 数据层、测试等方面的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo`字段——它设置相对于存储库根目录的 glob，决定说明适用于哪些文件。例如，任何 TypeScript 测试文件（如匹配 `**/*.test.ts`的文件）都会匹配。
5. 注意该项目创建单元测试的专用说明。
6. 最后打开 `.github/instructions/drizzle.instructions.md`并滚动到底部。注意它指向其他说明文件（如 `unit-tests.instructions.md`）以及项目中现有文件的链接。这样可以将较大的说明集拆分为较小、可复用的文件，并在生成代码时引导 Copilot参考示例。（其中的路径相对于说明文件，而非存储库根目录。）

> [!NOTE]
> `copilot-instructions.md`中的 **Code formatting requirements**部分记录了项目编码标准，但尚未要求在代码中添加文档。下一步将添加 TSDoc 文档注释和文件注释头的规则。
## 添加新的存储库标准

下一步是本课唯一需要编辑的内容：添加项目级规则，要求文档以 TSDoc 文档注释和文件级注释头的形式写入代码。随后分配 Issue 时，cloud agent 会读取并应用此规则。

编辑前，请先创建工作分支（cloud agent 会读取 Issue 指向分支中的说明，但仍应整洁地提交更改）：

1. 在 codespace终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

正如前面所强调的，`.github/copilot-instructions.md`旨为 Copilot 提供项目级信息。现在确保项目编码标准已记录，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements**部分，大约位于第 27 行附近。注意它记录了项目编码标准，但尚未规定代码内文档，这也是生成的辅助函数没有文档注释的原因。
3. 在现有标准正下方添加以下 Markdown，指导 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 正如上一课所见，说明文件可在存储库级别（`.github/copilot-instructions.md`）创建，用于全局指导，也可作为 `*.instructions.md`文件，用于特定语言、文件类型或任务。对于刚添加的文档注释规则等项目级标准，存储库级文件是合适的存放位置。
## 提交、推送并合并说明更新

Cloud agent 会读取 Issue 指向分支中的说明文件。下一练习中将 Issue 分配给 Copilot 时，Copilot 会从 `main` 创建分支，因此说明更改必须合并到 `main`，cloud agent才能读取。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com上，从 `custom-instructions-cloud`向 `main`打开拉取请求并合并。下一练习分配 Issue 时，cloud agent将读取这些说明。

> [!TIP]
> 如果希望在本工作坊中直接在 `main`上工作，可跳过分支，直接提交到 `main`。保留分支步骤是为了让工作坊贴近真实项目的处理方式。

## 总结与后续步骤

你已探索 Copilot 如何从本项目的说明文件获取上下文，并在 `.github/copilot-instructions.md`中添加了新的存储库级标准。后续练习中审阅 cloud agent生成的拉取请求时，会看到该标准的实际应用。

接下来，[将第一个 Issue 分配给 Copilot cloud agent][next-lesson]。

## 资源

- [GitHub Copilot 自定义说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [awesome-copilot——说明文件、自定义智能体及其他资源的集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
