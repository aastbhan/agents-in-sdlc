---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュ コマンド"
description: "コンテキスト管理、モデル選択、セッション共有、cloud agent への任意の委任に使う slash command を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI には多くのスラッシュ コマンドがあり、高度な機能、内部情報、設定オプションを利用できます。これまでに `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` などを使いました。ここでは、ほかの便利な機能を確認します。

このレッスンでは、次のことを行います。

- `/context` と `/compact` で、Copilot が会話コンテキストを管理する方法を確認する。
- `/model` で利用可能なモデルを確認する。
- `/share` でセッションを export または共有する方法を学ぶ。
- 並行作業、worktree、cloud agent への委任に使う任意の command を確認する。

## シナリオ

CLI の主な workflow を完了しました。追加機能として、コンテキスト管理、モデルの切り替え、セッション共有、[Copilot cloud agent][about-cloud-agent] への任意の委任を確認します。

## Copilot CLI のコンテキストを確認する

大きなタスクや複雑なタスクでは、モデルの最大コンテキスト ウィンドウに近づく場合があります。Copilot CLI は必要に応じて会話を自動的に compact します。slash command を使うと、状況の確認や手動での compact ができます。

1. Codespace に戻り、まだ起動していない場合はリポジトリ root から Copilot CLI を起動します。
2. 次を入力します。

   ```plaintext
   /context
   ```

3. モデル、現在の token 使用量、system instruction、tool、メッセージ、空き領域の内訳を確認します。
4. 会話を compact します。

   ```plaintext
   /compact
   ```

5. もう一度 `/context` を入力して結果を比べます。会話が短い場合は、大きな違いが見られないことがあります。

> [!NOTE]
> コンテキスト ウィンドウが埋まると、Copilot CLI は自動的に compact します。タイミングを選びたい場合は `/compact` を使います。関係のないタスクに切り替えて新しい会話を始めたい場合は `/clear` または `/new` を使います。

## モデルを選ぶ

モデルごとに異なる強みがあり、開発者の好みも異なります。Copilot CLI では利用できるモデルを表示し、選択できます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用状況に関する情報を確認します。
3. 現在のモデルを維持するか、別のモデルを選ぶか、<kbd>Esc</kbd> を押して一覧を閉じます。

## セッションを共有する

チームで協力し、学びを共有すると、AI ツールの活用方法を改善できます。`/share` は、セッションを Markdown または HTML ファイルに export したり、共有リンクを作成したり、GitHub gist を公開したりできます。

1. `/help` を入力し、インストール済みバージョンの `/share` の選択肢を確認します。
2. セッションを共有する場合は、用途に合った出力先を選びます。たとえば `/share file` はローカルの Markdown file に export します。
3. export した内容を誰かに送ったり公開したりする前に確認します。セッションの export には prompt、応答、プロジェクトの詳細が含まれる場合があります。

リンクや gist の公開は任意です。チームが共有するつもりのないリポジトリや会話の内容は公開しないでください。

## 任意: 並行作業と委任

ワークショップの主要な内容は完了しました。Copilot CLI には、大きなタスクに役立つ command もあります。

- `/fleet` は、独立したサブタスクを agent に分配し、並行して実行します。
- `/worktree` は、別の作業用に分離された Git worktree を作成できます。
- `/delegate` は、タスクを Copilot cloud agent に送り、非同期の作業を依頼できます。完了後にプルリクエストが作成される場合があります。

これらの command は追加の worktree やリモート作業を作成する場合があるため、任意の機能です。試すときは、範囲の明確な新しいタスクから始め、通常の workflow で結果をレビューします。非同期 agent 作業について詳しく学ぶには、[cloud agent ワークショップ][cloud-workshop]に進んでください。

## まとめと次のステップ

slash command を使うと、Copilot CLI を設定し、セッションを共有し、内部状態を確認できます。このレッスンでは、次のことを行いました。

- `/context` と `/compact` で、Copilot が会話コンテキストを管理する方法を確認する。
- `/model` で利用可能なモデルを確認する。
- `/share` でセッションを export または共有する方法を学ぶ。
- 並行作業、worktree、cloud agent への任意の委任を確認する。

Copilot CLI には、ほかにも多くの slash command があります。最後に[学んだ内容を振り返り][next-lesson]、学習を続けるための次のステップを確認しましょう。

## リソース

- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agent について][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
