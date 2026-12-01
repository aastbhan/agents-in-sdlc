---
title: "レッスン 7 - QA エージェントを作成して使う"
description: "issue の要件、quality-checks skill、Playwright MCP を組み合わせる QA カスタム エージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` skill で自動チェックを実行し、Playwright MCP でブラウザーからフィルタリングの動作を確認しました。ここでは、明確な QA 手順を持つカスタム エージェントを作成し、これらの機能を組み合わせます。

このレッスンでは、次のことを行います。

- カスタム エージェントが instruction、skill、MCP tool と連携する方法を確認する。
- 再利用できる品質保証プロファイルを作成して確認する。
- QA agent を選択し、フィルタリング issue に照らして結果をレビューする。

## シナリオ

Tailspin Toys は、プルリクエスト (PR) を作成する前に要件、コード品質、自動チェック、テスト範囲、ブラウザーでの動作を一貫して確認したいと考えています。カスタム エージェントで QA 手順を調整し、再利用可能なレポートを作成できます。

## カスタム エージェントとは

カスタム エージェントは、目的、指示、利用できる tool を Markdown profile で定義する、Copilot の専門的な役割です。このワークショップでは `.github/agents/qa.agent.md` に QA profile を作成し、Copilot CLI で選択します。

ここまでに使ったカスタマイズには、それぞれ異なる役割があります。リポジトリの指示はチーム標準を説明します。`quality-checks` skill は繰り返し実行するチェックをまとめます。Playwright MCP はブラウザー用 tool を提供します。QA profile は、これらを使って要件を評価し、結果を報告する方法を Copilot に伝えます。既存の機能を置き換えるものではなく、別の会話も必要ありません。

## QA profile を作成する

機能の PR を作成する前に、Copilot に再利用可能な QA profile を作成してもらいます。実行するチェックと守るべき境界の両方を profile に記載します。

1. Codespace に戻り、フィルタリングの会話が Interactive mode であることを確認します。
2. 既定の agent に、次のカスタム エージェントを作成するよう依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Profile を確認する

agent を使う前に、Copilot が意図した QA workflow と境界を profile に反映したことを確認します。検証だけを依頼しているのに、機能を変更するような不完全または範囲の広すぎる agent を作らないようにします。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を確認します。`description` は必須です。`name` は任意ですが、含めると agent の表示名がわかりやすくなります。
3. profile の指示を読み、QA が要件を起点にして、リポジトリの指示に従い、`quality-checks` skill と Playwright MCP を使うことを確認します。
4. QA が根拠を示し、実装コードを変更する前に確認を求め、変更を commit したりプルリクエストを作成したりしないことを確認します。
5. 必要な責務や境界が含まれていない場合は、続ける前に既定の agent に修正を依頼します。

## issue に対して QA を実行する

Copilot CLI は、会話の開始時にプロジェクト内の agent を読み込みます。profile を作成したら同じフィルタリングの会話を再開し、QA を選択します。これで会話にある issue と計画の決定を利用できます。

1. 次の prompt を使って agent を有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> agent を作成した直後は、選択肢の一覧にまだ表示されない場合があります。以下の command で有効にできます。

2. 次の prompt で QA agent に機能をレビューしてもらいます。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA agent が作業を進めます。
4. 完了したらレポートを読みます。

## まとめと次のステップ

再利用可能な専門的役割を workflow に加え、その結果を確認しました。このレッスンでは、次のことを行いました。

- カスタム エージェントが instruction、skill、MCP tool と連携する方法を確認する。
- 再利用できる品質保証 profile を作成して確認する。
- QA agent を選択し、フィルタリング issue に照らして結果をレビューする。

実装、skill の更新、QA profile、テスト、検証レポートが揃いました。次は[機能のプルリクエストを作成し、Agent Merge を使います][next-lesson]。

## リソース

- [Copilot CLI 用のカスタム エージェントを作成する][create-agents]
- [カスタム エージェントの設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
