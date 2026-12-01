---
title: "レッスン 6 - Playwright MCP で機能を検証する"
description: "Copilot CLI で Playwright MCP を確認または設定し、ブラウザーからフィルタリング機能を操作します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コードを書くこと以外にも、データや外部サービスとの連携、Copilot で使う追加の自動化などが必要です。MCP server を使うと、Copilot CLI に組み込まれていない tool や service も利用できます。

このレッスンでは、次のことを行います。

- Model Context Protocol (MCP) と Copilot CLI での使い方を学ぶ。
- Playwright MCP server がまだ利用できない場合は追加する。
- agent にブラウザーを操作させ、フィルタリング機能を確認する。

## シナリオ

ユニットテストと end-to-end テストは重要ですが、UI の変更を検証するには、実際に UI を操作する必要があります。Copilot がユーザーと同じように Web サイトを使えるようにし、期待どおりの変更かを確認します。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)][mcp-blog-post] は、AI agent が外部ツールやサービスと通信するための仕組みです。MCP を使うと、最新情報にアクセスしたり、ユーザーに代わって操作を実行したりできます。

MCP server は agent と外部ツールやサービスの橋渡しをします。それぞれの MCP server が、agent に提供する別々の tool と resource のセットを表します。

よく使われる MCP server の例を紹介します。

- **[GitHub MCP Server][github-mcp]**: GitHub リポジトリ、issue、プルリクエストを管理する API を提供します。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright によるブラウザー自動化を提供します。

さまざまな MCP server が利用できます。GitHub は、MCP の発見とエコシステムへの貢献を促すため [MCP registry][mcp-registry] を公開しています。

> [!CAUTION]
> MCP server はほかの依存関係と同様に扱ってください。利用前にソース コードを確認し、公開元を検証して、セキュリティへの影響を検討します。

## Playwright MCP server を追加する

Copilot CLI で Playwright MCP server を利用できない場合は、Copilot がユーザーと同じように Web サイトを操作できるよう追加します。

> [!NOTE]
> Copilot CLI ですでに Playwright MCP が設定されている場合は、セットアップを省略して次のセクションに進みます。

1. Codespace に戻ります。
2. Copilot CLI で次の command を入力し、MCP server の追加画面を開きます。

   ```plaintext
   /mcp add
   ```

3. 名前に `playwright` と入力し、<kbd>Tab</kbd> を押します。
4. **STDIO** を server type として確認し、<kbd>Enter</kbd> を押してから <kbd>Tab</kbd> を押します。
5. **Command** の入力欄に次を貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) を押して server を保存します。
7. <kbd>Esc</kbd> を押して MCP の画面を閉じます。

## Playwright で機能を確認するよう Copilot に依頼する

前のレッスンでは、機能が期待どおり動作することを手動で確認しました。今度は Copilot に Playwright MCP server を使って同じ確認をしてもらいます。

1. 次の prompt を使い、Playwright MCP server で機能を検証するよう Copilot に伝えます。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Copilot は通常、自動的に MCP server を見つけるため、server 名を指定する必要はありません。ただし、使用する tool を伝えると、より一貫した結果を得られます。

2. Copilot がブラウザーで機能を確認する手順を実行する様子を見ます。
3. 結果を読み、期待どおりに動作していることを確認します。

Copilot は開発サーバーを起動し、Playwright でサイトを操作し、作業後にサーバーを停止して結果を報告します。

## まとめと次のステップ

Copilot CLI から Playwright MCP server を使い、実際のブラウザーで機能を確認しました。このレッスンでは、次のことを行いました。

- Model Context Protocol (MCP) と Copilot CLI での使い方を学ぶ。
- 必要に応じて Playwright MCP server を追加する。
- agent にブラウザーを操作させ、フィルタリング機能を確認する。

次は、skill とブラウザー ツールをまとめる [QA カスタム エージェント][next-lesson]を作成します。

## リソース

- [MCP とは何か、なぜいま注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP server を追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
