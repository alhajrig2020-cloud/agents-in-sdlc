---
title: "演習 4 - エージェントを監視して管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

これまでの 2 つの演習では、Copilot cloud agent にユーザー体験の改善と機能追加を目的とする 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理するツールはいくつかあります。GitHub.com の[エージェントページ][agents-page]もその 1 つです。このミッションコントロールでは、オープンなプルリクエスト (PR) があるすべてのエージェントタスクを確認できます。実行された操作を調べ、進行中のセッションに指示を出して、作業を導くこともできます。

このレッスンでは、次のことを行います。

- エージェントページを開き、cloud agent のタスクを監視します。
- 進行中のセッションに指示を出し、機能を追加で依頼します。

## シナリオ

高コントラストモードの作成をエージェントに割り当てた後、チームはライトモードも追加したいと考えました。サイトのスタイルと切り替え機能を更新しているため、同時に追加するのが合理的です。高コントラストとライトモードの両方を実装するよう、エージェントの作業を導きます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状況を確認しましょう。

1. [Copilot エージェントのページ](https://github.com/copilot/agents)に移動します。
2. メインペインと左ペインの両方にあるタスク一覧を確認します。次のような、Copilot に割り当てたタスクが表示されます。
    - コードベースのドキュメントを更新する。
    - ゲームを変更するための API を生成する。
    - Web サイトに高コントラストモードを追加する。
3. 実行中のタスクを選択します。Copilot が実行したタスクを確認します。たとえば、次の作業があります。
    - リポジトリからコードをチェックアウトする。
    - Copilot の作業環境を作成する。
    - MCP サーバーをセットアップする。
    - 割り当てられたタスクを完了するための作業を実行する。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や進め方によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。ここでは、PR と変更されたファイルを確認し、追加で監視できます。

## cloud agent の作業に指示を出す

実行中のタスクを確認したので、高コントラストモードの作業中にライトモードの切り替えも追加するよう Copilot に依頼しましょう。

1. 高コントラストモードを追加するセッションを選択します。タイトルは Copilot が使った名前と作業状況によって異なります。

    ![ミッションコントロールのアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セッションを数分間確認し、セットアップが完了して作業が始まるまで待ちます。次のようなメッセージが表示されたら、作業が開始しています。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![エージェントページで、Copilot の作業中にアクティブなセッションへ指示するダイアログが強調表示されたタスク画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に反映することを確認します。

## Copilot の作業を待つ

前回と同じように、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で作業中だった手順が終わると、新しい依頼をワークフローに加えます。

今回も数分かかります。これまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、Copilot エージェントページを確認しました。これは、GitHub Copilot cloud agent のタスクを監視して導くための中心的な場所です。アクティブなタスクと完了済みタスクを追跡し、実行中の作業をレビューし、進行中のタスクの範囲を変更したり追加のガイダンスを提供したりできます。

次の内容を確認しました。

- ミッションコントロールとエージェントページを使って cloud agent のタスクを監視しました。
- 進行中のセッションに指示を出し、機能追加を依頼しました。

Copilot がアクセシビリティ機能の作業を完了する間に、次は[Copilot が作成したプルリクエストを改善します][next-lesson]。

## リソース

- [Copilot エージェントページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
