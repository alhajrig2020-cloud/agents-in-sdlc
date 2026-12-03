---
title: "第 12 课 - 使用 GitHub Pages 部署网站"
description: "使用 GitHub Copilot 应用配置 Pages 工作流、审阅拉取请求，并验证已上线的太空问答。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

通过 GitHub Pages 部署，让太空问答拥有一个公开访问入口。Copilot 可以准备工作流并指导部署，但审阅更改和确认网站已上线仍由你负责。

在本课中，你将：

- 请 Copilot 配置 GitHub Pages 部署。
- 合并前审阅工作流和拉取请求。
- 跟踪部署并验证已发布的网站。

## 场景

太空问答已在 GitHub 存储库中，但人们仍需要一种简单的方式来试用它。通过 GitHub Pages 发布这个单文件网站，可以让它通过公开 URL 使用，无需添加服务器或运行时依赖项。

## 请 Copilot 准备部署

> [!WARNING]
> 创建拉取请求可能会提交并推送代码。在发送以下提示之前，请检查审批设置和目标存储库。如果选择了 **全部批准**，不要预期会再收到单独的确认提示。

在 `space-quiz` 的 Copilot 应用会话中发送以下提示：

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## 审阅工作流和拉取请求

1. 确认仅在存储库不存在 README 时才添加 README。
2. 审阅拉取请求中的更改，包括工作流的构建和部署步骤、触发器及权限。
3. 确认工作流从默认分支部署，而不是从未合并的拉取请求部署。
4. 请求所需的更正并审阅更新后的差异。授权合并前，请等待必需的拉取请求检查通过。

## 授权合并与部署

> [!WARNING]
> 以下提示授权智能体合并已审阅的拉取请求、更改存储库的 Pages 设置并发布网站。请仅在完成审阅并确认存储库和拉取请求无误后发送。审批设置可能允许这些操作无需再次确认。

将 `<PR_NUMBER>` 替换为你审阅过的拉取请求编号，然后发送这条单独的提示：

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![三阶段示意图：合并后的 space-quiz 拉取请求；成功运行的 GitHub Actions Deploy website，其中包含 Build website、Upload artifact 和 Deploy to Pages 步骤；以及你在 yourname.github.io/space-quiz/ 上查看的已上线太空问答。](../../../_images/first-steps-app-pages-deploy.svg)

## 验证部署

1. 跟踪 GitHub Actions 部署运行，直到成功完成。
2. 打开报告的 URL，并确认太空问答可以正常加载。

如果智能体无法启用 Pages 或合并拉取请求，请按照其提供的具体说明操作。在部署成功且已上线网站能够加载之前，不要将任务视为完成。

## 总结与后续步骤

现在，太空问答已作为在线网站提供，你已完成部署验证，而不是仅依据智能体的报告判断。继续学习[第 13 课：回顾与后续步骤][next-lesson]。

[next-lesson]: ../13-review/
