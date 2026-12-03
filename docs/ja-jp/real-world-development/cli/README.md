---
slug: ja-jp/real-world-development/cli
title: "GitHub Copilot CLI"
description: "GitHub Copilot CLI のモード、カスタマイズ、MCP ツール、Pull Request の自動化を学びながら、Tailspin Toys の 2 つの変更を構築、検証、提供します。"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)** は、ターミナルで GitHub Copilot をエージェント型のコーディング アシスタントとして利用できるようにします。コードベースを探索し、コードを生成し、コマンドを実行し、外部ツールに接続できます。すべてコマンド ラインから行えるため、グラフィカル エディターに切り替えずに作業の流れを保てます。

このワークショップでは、次の一連の Tailspin Toys ワークフローを進めます。

1. GitHub Codespaces でプロジェクトを準備し、Copilot CLI をインストールして基本操作に慣れます。
2. 星評価の変更を行い、ブラウザーで確認して、最初の Pull Request (PR) を手動でマージします。
3. フィルタリング Issue から計画モードでアプローチを定義し、Autopilot モードで実装し、対話モードで確認します。
4. リポジトリの指示を更新し、フィルタリング作業に適用します。
5. 既存の `quality-checks` スキルをカスタマイズして、プロジェクトのチェックを実行します。
6. Playwright Model Context Protocol (MCP) サーバーを追加し、ブラウザーでフィルタリングを確認します。
7. 品質保証 (QA) のカスタム エージェントを作成し、要件、カバレッジ、検証結果を確認します。
8. フィルタリングの変更全体を確認し、Agent Merge を使ってフィルタリング PR をマージします。
9. コンテキスト、モデル、共有、クラウド委任に便利なスラッシュ コマンドを確認します。

ワークショップの対象を絞るため、星評価とフィルタリングの 2 件の PR を作成します。フィルタリングと品質のワークフローでは、指示の更新、スキル更新、QA プロファイル、テストを共有の会話とブランチで進めます。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成する |
| [1. Copilot CLI のインストール][ex1] | インストール | Copilot CLI をインストールして認証し、基本操作に慣れる |
| [2. 星評価を追加する: 最初の成果][ex2] | 最初の変更 | 既存の評価と null の代替表示を追加し、最初の PR をマージする |
| [3. エージェント モード: プランと Autopilot][ex3] | エージェント モード | Issue から機能を計画し、Autopilot で構築し、対話モードで確認する |
| [4. カスタム指示で Copilot を誘導する][ex4] | コンテキスト | 指示を確認して更新し、フィルタリングに適用する |
| [5. quality-checks スキルをカスタマイズして使用する][ex5] | 繰り返し可能なチェック | 既存スキルを確認し、レポート形式を変更して実行する |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザー観察 | CLI に MCP を構成し、フィルタリングの動作を確認する |
| [7. QA エージェントを作成して使用する][ex7] | 要件とカバレッジ | 専門プロファイルを作成して選択し、最終的な検証結果を収集する |
| [8. 機能 PR を作成してマージする][ex8] | 確認とマージ | 変更全体を確認し、PR を作成して Agent Merge を使用する |
| [9. GitHub Copilot CLI のスラッシュ コマンド][ex9] | CLI 機能 | コンテキスト、モデル、共有、クラウド エージェントへの任意委任を確認する |
| [10. まとめと次のステップ][ex10] | 概要 | ワークフロー、再利用可能なカスタマイズ、関連リソースを振り返る |
| [オプション: Foundry を組み込む][foundry] | ホスト型エージェント | モデルを準備し、カタログに基づくエージェントをデプロイして Web サイトに接続する |

## 前提条件

このワークショップに参加する前に、次を準備してください。

- [ ] **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかの有効なプランがある GitHub アカウント
- [ ] ターミナル / コマンド ライン操作の基本的な知識
- [ ] インストール済みで設定済みの Git

> [!TIP]
> 有料プランがありませんか。認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用する agent、MCP、code review、Copilot CLI の機能が含まれているため、すべての harness を完了できます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合は、管理者が Copilot CLI を有効にしていることを確認してください。

## はじめる

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
