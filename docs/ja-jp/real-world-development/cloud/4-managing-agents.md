---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、ユーザー体験の改善と機能追加を目的に、GitHub Copilot cloud agent に 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクの進行状況を監視することも大切です。

GitHub.com の [agents ページ][agents-page]など、cloud agent に割り当てたタスクを管理する方法はいくつかあります。この mission control では、オープンなプルリクエスト (PR) があるすべてのエージェント タスクを確認できます。作業内容を調べたり、実行中のセッションに追加の指示を与えたりできます。

このレッスンでは、次のことを行います。

- agents ページで cloud agent のタスクを監視する。
- 実行中のセッションに追加機能を依頼する。

## シナリオ

高コントラスト モードを作るようエージェントに依頼した後、チームはライト モードも追加したいと考えました。サイトのスタイルと切り替え機能を更新する作業を進めているため、同じ作業に含めるのが合理的です。高コントラストとライト モードの両方を追加するよう、エージェントを誘導します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの状況を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン領域と左側の一覧に表示されるタスクを確認します。次のようなタスクが表示されます。
   - コードのドキュメントを更新する。
   - ゲームを変更する API を生成する。
   - Web サイトに高コントラスト モードを追加する。
3. 実行中のタスクを選択し、Copilot が実行した作業を確認します。たとえば、リポジトリの checkout、環境の作成、MCP server の設定、タスクを完了するための処理などです。

> [!NOTE]
> 表示される手順は、Copilot の進行状況や実装方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) のペインも確認します。ここから PR と変更ファイルを確認できます。

## Cloud agent に追加の指示を出す

進行中のタスクを確認したので、高コントラスト モードの作業にライト モードの切り替えも追加するよう依頼します。

1. 高コントラスト モードのセッションを選択します。正確なタイトルは Copilot が付けた名前や進捗状況によって異なります。

   ![mission control に表示されるアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まるまで、数分セッションを確認します。作業が始まると、次のようなメッセージが表示されます。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![agents ページの cloud agent タスクで、作業中のセッションに指示するダイアログを示す画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot が指示を受け取り、作業に追加したことを確認します。

## Copilot の作業を待つ

Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行していた手順を終えた後、新しい依頼を作業に組み込みます。

この作業にも数分かかります。これまでに学んだことを振り返りながら待ちましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視して誘導するための中心的な場所である Copilot agents ページを確認しました。進行中と完了済みのタスクを追跡し、実行内容をレビューして、進行中のタスクに追加の指示を出せます。

このレッスンでは、次のことを行いました。

- mission control と agents ページを使って cloud agent のタスクを監視する。
- 実行中のセッションに追加機能を依頼する。

Copilot がアクセシビリティ機能を完成させる間に、[Copilot が作成したプルリクエストを改善する][next-lesson]方法を確認しましょう。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
