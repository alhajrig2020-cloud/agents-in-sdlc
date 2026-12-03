---
title: "第 4 课 - 使用自定义说明引导 Copilot"
description: "探索存储库说明、添加文档标准，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果某项任务需要以特定方式完成，就应让 Copilot 能获取相应指导。[说明文件][instruction-files]不仅描述要编写的代码，还说明代码应如何构造。既然已经构建了筛选功能，现在来探索 Copilot 使用的说明、添加文档标准，并将其应用于代码。

在本课中，你将：

- 探索存储库说明和按路径限定的说明文件如何传递给智能体。
- 更新说明文件，以确保遵循编码标准。
- 查看说明文件对代码的影响。

## 场景

作为一家优秀的开发团队，Tailspin Toys 制定了一套开发实践指南和要求，其中包括：

- 注释应解释意图和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明用途、参数和返回值，并在适用时包含可注入的 `db` 参数。
- 可复用的 Astro 组件应记录其 `Props` 契约；相关代码更改时，注释应保持同步。
- 应保留现有的格式化和 lint 指导。

通过说明文件，可确保 Copilot 获得所需信息，按照突出显示的实践执行任务。

## 说明文件

自定义说明允许你向 Copilot 提供上下文和偏好，使它更好地理解你的编码风格和需求。这项强大功能可帮助你引导 Copilot 给出更相关的建议和代码片段。你可以指定首选编码规范、库，甚至希望包含的注释类型。说明可以针对整个存储库，也可以针对特定文件类型以提供任务级上下文。

说明文件分为两种：

- `.github/copilot-instructions.md`：一个在存储库中**每次**请求都会发送给 Copilot 的说明文件。该文件应包含适用于大多数请求的项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指南。

> [!NOTE]
> 其他说明格式及支持情况因环境而异。在依赖特定格式前，请查阅[自定义说明支持参考][custom-instructions-support]。

## 探索此项目中的自定义说明文件

为了帮助起步，启动项目中已包含一组说明文件。在进行更改之前，先探索现有内容并观察影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（而不是终端）中打开 `.github/copilot-instructions.md`。
3. 浏览该文件，注意项目的简要说明和编码指导。这些说明适用于此存储库中与 Copilot 的每次交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。注意其中包含 Astro 文件、Drizzle 数据层、测试等方面的说明。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段——它设置一个 glob，决定说明适用于哪些文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，注意它指向其他说明文件和现有项目文件的链接。这样可以将较大的说明集拆分为较小、可复用的文件，并引导 Copilot参考示例。

## 更新说明文件以匹配团队指南

现有文件是不错的起点，但仍有一个缺口。下面修改核心的 `copilot-instructions.md` 文件，以确保新生成的 TypeScript 包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到标题为 **Code formatting guidance** 的部分，大约位于第 35 行。
2. 将以下内容作为最后一个项目符号添加：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存！

## 使用更新后的指导

对话开始时，Copilot CLI 会加载存储库说明。保存更新后的说明后，退出并恢复筛选对话，使 Copilot 使用新指导，同时不丢失功能上下文。

1. 如果筛选对话仍处于打开状态，输入 `/exit` 将其关闭。Copilot CLI 会自动保存对话。
2. 在 `game-filters-cli` 分支的存储库根目录恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，请选择筛选对话，并确认已检出 `game-filters-cli` 分支。
3. 请 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff` 并阅读已更改的 TypeScript 文件。注意新生成的 TSDoc 注释，并确认它们准确说明了代码。

## 总结与后续步骤

你已探索 Copilot CLI 如何从说明文件获取上下文，并将新标准应用于功能。具体来说，你：

- 探索了存储库说明和按路径限定的说明文件如何传递给智能体。
- 更新了说明文件，以确保遵循编码标准。
- 观察了说明文件对代码的影响。

接下来，你将[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保持续运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义说明][instruction-files]
- [自定义说明支持][custom-instructions-support]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [Awesome Copilot——说明文件及其他资源的集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
