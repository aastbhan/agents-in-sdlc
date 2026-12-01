---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェント モード][previous-lesson] · [次のレッスン: カスタム エージェント →][next-lesson]

エージェント モードでフィルタリング機能を作成しました。プルリクエストを作成する前に、ブラウザーで動作を確認します。自分でアプリを操作する代わりに、**Playwright MCP サーバー**を接続し、Copilot に実際のブラウザーを操作して機能をテストしてもらいます。その後、ブランチを公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と、MCP サーバーが Copilot にツールを追加する仕組みを学ぶ。
- Playwright MCP サーバーをワークスペースに追加する。
- Copilot にブラウザーを使って機能を手動テストしてもらう。
- ブランチを公開し、フィルタリング作業のプルリクエストを作成する。

## Model Context Protocol (MCP) とは

エージェント モードでは、エディターの外部にあるツールへ接続することで、より多くの作業を行えます。Copilot が外部ツールやサービスと通信するための標準が Model Context Protocol (MCP) です。

![エージェント モードがコンテキスト、LLM、MCP サーバー、VS Code 拡張機能が提供するツールを使う仕組みを示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI エージェントが外部ツールやサービスと通信する方法を提供します。MCP を使うと、エージェントは最新の情報 (リソース) にアクセスし、利用者に代わって操作 (ツール) を実行できます。

ツールやリソースは MCP サーバーを通じて利用します。MCP サーバーはエージェントと外部ツールの橋渡しをし、既存 API や npm パッケージのようなローカル ツールとの通信を管理します。それぞれの MCP サーバーが、エージェントに提供する別々のツールとリソースのセットを表します。

よく使われる MCP サーバーの例を紹介します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する API を提供します。リポジトリの作成・更新、issue やプルリクエストの管理などをエージェントが実行できます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright によるブラウザー自動化を提供します。Web ページへの移動、フォームへの入力、ボタンの選択などをエージェントが実行できます。

ほかにもさまざまなツールやリソースを提供する MCP サーバーがあります。GitHub は、エコシステム内で MCP を見つけて貢献できるよう [MCP registry](https://github.com/mcp) を公開しています。

> [!CAUTION]
> セキュリティの観点では、MCP サーバーをほかの依存関係と同様に扱ってください。利用前にソース コードを確認し、公開元を検証して、セキュリティへの影響を検討します。信頼できる MCP サーバーのみを使い、機密リソースや操作へのアクセスを許可するときは慎重に判断してください。

## MCP の設定を確認する

`.vscode/mcp.json` は、この VS Code ワークスペースで利用できる MCP サーバーを設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. `github` サーバーがすでに設定されています。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

`github` の設定はプロジェクト テンプレートに含まれています。そのため、前の演習で Copilot が issue のバックログを読めました。これは[リモート GitHub MCP サーバー][remote-github-mcp-server]を使います。ローカルにインストールする必要はなく、VS Code が HTTP 経由で接続し、Copilot が初めてツールを使うときに GitHub 認証を行います。

## Playwright MCP サーバーを追加する

2 つ目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]は、Copilot が操作できるブラウザーを提供します。機能のテストに使います。

1. `.vscode/mcp.json` で `github` と並ぶ位置に `playwright` のエントリを追加します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. ファイルを保存します。

リモートの `github` サーバーと異なり、`playwright` はローカル サーバーです。VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` フラグは画面を表示せずにブラウザーを実行します。デスクトップ環境がない Codespace ではこの設定が必要です。

> [!NOTE]
> Tailspin Toys では end-to-end テストに Playwright を使っているため、必要なブラウザーはすでにインストールされていることが多いです。Copilot がブラウザーが見つからないと報告した場合は、`npx playwright install chromium` を実行して再試行します。

## サーバーを起動して信頼する

VS Code は MCP サーバーを**必要に応じて起動**します。Copilot が初めてサーバーのツールを使うとき、VS Code がサーバーを起動し、信頼するか確認します。

1. `.vscode/mcp.json` で `playwright` のエントリの上に **Start** 操作が表示されます。選択してサーバーを起動し、設定を確認します。
2. VS Code からサーバーを信頼するか尋ねられたら、設定を確認して信頼します。

手動での起動は省略できます。その場合、次の手順で Copilot が初めてツールを使うときに VS Code が起動し、信頼の確認を表示します。

## フィルタリング機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]を使うと、Copilot が実際のブラウザーを操作できます。自分でアプリを開いて確認する代わりに、エージェントがページを開き、移動し、フィルターを適用して、結果を読み取って要約します。会話を離れずに機能を確認できます。

Playwright MCP サーバーはスクリーンショットではなく、ページの [アクセシビリティ ツリー][playwright-mcp-server]を使います。つまり、エージェントはボタン、リンク、リスト項目などの構造化されたラベル付き要素を、支援技術と同じように扱います。そのため、機能確認と同時にアクセシビリティの基本的な確認も行えます。

サーバーを接続し、アプリを起動したら、次のプロンプトを Copilot に送ります。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバー経由でブラウザーを起動し、手順を実行して結果を報告します。issue の受け入れ条件に照らして報告を確認してください。問題があれば、PR を作成する前に質問したりコードの修正を依頼したりします。

> [!NOTE]
> このテストには `http://localhost:4321` で実行中のアプリが必要です。開発サーバーを停止していた場合は、プロンプトを送る前に再起動します。初回の利用ではブラウザーのダウンロードが必要になる場合があります。見つからないと報告されたら、Copilot に `npx playwright install chromium` を実行するよう依頼して、もう一度試します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能の動作を確認できたら、チームがレビューできるよう PR を作成します。まず `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルを開き、Copilot が行った変更を確認します。
2. **+** アイコンを選択して変更を stage します。
3. **Sparkle** ボタンで commit message を生成します。

   ![変更内容を表示する Source Control パネル](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリに push します。

## プルリクエストを作成する

GitHub.com や GitHub コマンド ライン インターフェイス (CLI) などで PR を作成できます。ここでは GitHub Copilot に関連する issue を探し、現在のブランチの PR に関連付けてもらいます。

1. Copilot Chat パネルで **New Chat** を選択し、新しいセッションを始めます。
2. GitHub のツールを使えるように、エージェントのドロップダウンで **Agent** が選択されていることを確認します。
3. 次のプロンプトを送ります。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選択し、情報の取得と操作を許可します。GitHub ツールの初回利用時に認証を求められた場合は、案内に従います。
5. Copilot が issue を探し、正しい issue を見つけて PR を作成することを確認します。
6. Copilot が表示したリンクを選択して PR をレビューします。まだマージしないでください。

## まとめと次のステップ

この演習では次のことを行いました。

- Model Context Protocol (MCP) と、MCP サーバーが Copilot にツールを追加する仕組みを学ぶ。
- Playwright MCP サーバーをワークスペースに追加する。
- ブラウザーでフィルタリング機能を手動テストする。
- ブランチを公開し、プルリクエストを作成する。

MCP サーバーを使って機能を**テスト**しました。Copilot を拡張する方法は MCP だけではありません。次は、アクセシビリティのレビューなどに役立つ[カスタム エージェントを作成][next-lesson]します。

## リソース

- [MCP とは何か、なぜいま注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP サーバー][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
