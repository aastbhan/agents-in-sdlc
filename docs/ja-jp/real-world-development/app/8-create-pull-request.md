---
title: "レッスン 8 - 機能のプルリクエストを作成してマージする"
description: "フィルタリング、指示、スキルの更新、QA プロファイル、テストをまとめてレビューし、Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

フィルタリングの実装、指示とスキルの更新、品質保証 (QA) プロファイル、テストが、1 つのブランチに保存されています。これらをまとめてレビューし、プルリクエストを作成します。星評価のプルリクエスト (PR) は自分でマージしました。今回は **Agent Merge** に手順を任せます。

> [!NOTE]
> 通常は機能、指示とスキルの更新、QA エージェントを複数の PR に分けます。このワークショップでは手順を簡潔にするため、フィルタリングと品質改善のワークフローを 1 つのセッションとブランチにまとめ、この PR で扱います。

このレッスンでは、次のことを行います。

- Agent Merge と、マージ ライフサイクルを自動化する方法を学ぶ。
- 機能の PR 全体と検証結果を確認する。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認する。

## シナリオ

フィルタリングのワークフローでは、Copilot を使って機能を計画、実装、検証しました。Tailspin Toys は、マージを許可する権限を開発者が保ったまま、残りの PR 作業を自動化したいと考えています。

## Agent Merge について

**Agent Merge** は、GitHub Copilot app でプルリクエストをマージするために必要な残りの作業を自動化します。有効にすると、アプリのセッションがプルリクエストを読み、CI チェックの失敗やレビュー コメントなど、マージを妨げているものに対応します。必要に応じて rebase し、GitHub が許可するとマージします。バックグラウンドで実行され、アプリを再起動しても継続し、PR がマージされると自動的に停止します。

これまでは自分で **Merge pull request** を選択していました。Agent Merge に任せることもできますが、コード編集とマージには明示的な許可が必要です。許可する操作と作業内容を確認してからマージ権限を与えてください。

## Agent Merge で PR を管理する

コードの作成とレビューが終わったので、Agent Merge に PR の手順を任せましょう。

1. エージェント ピッカーで **Default agent** を選択します。
2. **Create PR** の横にあるドロップダウンを選択します。
3. **Agent Merge** を選択します。ボタンが **Agent Merge** に変わります。
4. **Agent Merge** ボタンを選択して処理を開始します。ドロップダウンの項目を選んだだけでは開始されません。

Agent Merge が開始され、次の作業を行います。

- タイトルと説明を付けてプルリクエストを作成する。
- issue からセッションを始めた場合は、説明本文に関連 issue を含める。
- 対象ブランチに対して rebase し、マージコンフリクトに対応する。
- CI を監視して、すべてのチェックが成功することを確認する。
- 他の開発者や Copilot のコードレビューからのフィードバックを監視し、対応する変更を加える。
- すべての条件が満たされた後、必要に応じて PR を自動的にマージする。

すべてのチェックが成功したら PR もマージするように依頼します。

5. マージを許可する前に、PR の差分と検証結果を確認します。
6. **Agent Merge** の横にあるドロップダウンを選択します。
7. **Merge pull request** にチェックが付いていることを確認します。
8. 次のプロンプトで、エージェントにマージを明示的に依頼します。

   ```plaintext
   Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
   ```

9. 進行状況を確認し、報告された阻害要因を解決します。続行する前に、権限を有効にしたことやエージェントが動作中であることだけでなく、PR のステータスが **Merged** になったことを確認してください。

> [!IMPORTANT]
> Agent Merge は、リポジトリ保護や権限不足を回避しません。作業を続ける前に阻害要因を解決してください。

## まとめと次のステップ

コード生成、テスト、検証に加えて、プルリクエストの手順も自動化しました。このレッスンでは、次のことを行いました。

- Agent Merge と、マージ ライフサイクルを自動化する方法を学ぶ。
- 機能の PR 全体と検証結果を確認する。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認する。

次は[既存のキャンバスを使ってトリアージ用キャンバスを作成し][next-lesson]、エージェントとの作業をより豊かに確認、計画、可視化します。

## リソース

- [GitHub Copilot app で issue とプルリクエストを管理する][managing-issues-prs]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
