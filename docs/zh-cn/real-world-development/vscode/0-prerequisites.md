---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 VS Code 练习前，需要准备好环境。你将创建自己的 Tailspin Toys 存储库副本，启动用于工作的 [codespace][codespaces]，并确认编辑器中的 GitHub Copilot Chat 已正常运行。

## 设置实验室存储库

要创建用于编写代码的存储库副本，请根据 [模板][template-repository]创建一个实例。新实例将包含实验室所需的全部文件，后续练习都会使用它。

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验室存储库页面选择 **Use this template** 按钮，创建自己的存储库副本，然后选择 **Create a new repository**。

    ![Use this template 按钮    ](../../../_images/ex0-use-template.png)

3. 如果你正参加由 GitHub 或 Microsoft 主持的活动，请遵循导师提供的说明。否则，可以在你有权访问 GitHub Copilot 的组织中创建新存储库。

    ![输入存储库模板设置](../../../_images/ex0-repository-settings.png)

4. 记下创建的存储库路径（**organization-or-user-name/repository-name**），后续实验中会用到它。

> [!NOTE]
> **待办事项已准备就绪**
>
> 根据模板创建存储库时，系统会自动为你创建一份 GitHub Issue 待办事项列表。本工作坊全程使用这些 Issue，无需自行创建。
## 创建 codespace

接下来使用 codespace 完成实验练习。

[GitHub Codespaces][codespaces]是一种基于云的开发环境，可让你直接在浏览器中编写、运行和调试代码。它提供功能完善的 IDE，并支持多种编程语言、扩展和工具。

1. 打开新创建的存储库。
2. 选择绿色的 **Code** 按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces**选项卡，再选择 **+** 按钮创建新的 Codespace。

    ![创建新的 codespace](../../../_images/ex0-create-codespace.png)

Codespace 的创建需要几分钟；尽管如此，仍比手动安装所有服务快得多！你可以利用这段时间探索 GitHub Copilot 的其他功能，下一步将介绍这些功能。

> [!CAUTION]
> 后续练习会回到此 codespace。暂时请将它保留在浏览器标签页中。

> [!NOTE]
> 本工作坊适合在 codespace 或本地 [dev container][dev-containers]中运行。两者都能确保环境预装所有必要依赖，以获得流畅体验。如果希望在本地运行，请在 VS Code 中打开克隆的存储库，并在提示时选择 **Reopen in Container**——VS Code 将构建与 codespace 相同的 dev container。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
## 使用 GitHub Copilot Chat 和代理模式

要使用 GitHub Copilot Chat 的代理模式，IDE 中需要安装 GitHub Copilot Chat 扩展；如果使用 GitHub Codespace，通常已预装该扩展。

> [!TIP]
> 如果尚未安装 GitHub Copilot Chat 扩展，可以在 [Visual Studio Code Marketplace][copilot-chat-extension]中安装。也可以打开 VS Code 的扩展视图，搜索 **GitHub Copilot Chat**，然后选择 **Install**。

安装扩展后，可能需要使用 GitHub 账户进行身份验证才能启用它。

1. 返回 codespace。
2. 如果编辑器右侧未显示 Copilot Chat，请选择 codespace 顶部的 **Copilot Chat** 图标。
3. 在 Copilot Chat 窗口中输入类似“Hello world”的消息并按 Enter。这会激活 Copilot Chat。
4. 如果尚未通过身份验证，系统会提示登录 GitHub 账户。按照说明完成身份验证。

    ![Copilot Chat 身份验证提示示例](../../../_images/ex1-copilot-authentication.png)

5. 身份验证后，应能看到 Copilot Chat 窗口。

## 总结

恭喜，你已创建实验室存储库副本！还已开始创建 codespace，开始编写代码时会用到它。

## 下一步

现在开始让 Copilot 发挥作用。继续学习[练习 1 - 自定义说明][next-lesson]，在其中教授 Copilot 项目约定。

## 资源

- [GitHub Codespaces 概览][codespaces]
- [从模板创建存储库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
