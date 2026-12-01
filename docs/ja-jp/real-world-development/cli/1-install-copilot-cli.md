---
title: "レッスン 1 - GitHub Copilot CLI をインストールする"
description: "Codespace に Copilot CLI をインストールして認証し、基本を確認して、登録済みのフィルタリング issue を見つけます。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

[GitHub Copilot CLI][about-copilot-cli] は、ターミナルで動作するエージェント型コーディング アシスタントです。コードベースの調査、コード生成、command の実行、外部ツールとのやり取りをコマンド ラインから行えます。タスクを任せたり、変更を依頼したりできるため、作業の流れを保てます。まずは使い慣れたツールで Copilot CLI をインストールしましょう。

このレッスンでは、次のことを行います。

- npm で GitHub Copilot CLI をインストールする。
- GitHub アカウントで認証する。
- ワークショップのリポジトリを信頼し、簡単な会話を試す。
- 組み込みの GitHub MCP server でフィルタリング issue を見つける。

## シナリオ

チームは増え続けるバックログに取り組むため、AI agent の利用を始めました。Copilot CLI は、多くの開発者が使うターミナルでその機能を使えるようにします。このレッスンでインストールと認証を済ませ、ワークショップで利用できるようにします。

## Copilot CLI をインストールする

Copilot CLI は [npm][install-cli]、WinGet、Homebrew からインストールできます。GitHub Codespaces には Node.js があらかじめインストールされているため、ここでは npm を使います。

1. Codespace に戻り、ターミナルを開きます。
2. Node.js がインストールされ、必要なバージョンを満たしていることを確認します。

   ```bash
   node --version
   ```

   バージョン 24 以降が表示されます。

3. Copilot CLI を global にインストールします。

   ```bash
   npm install -g @github/copilot
   ```

4. インストールを確認します。

   ```bash
   copilot --version
   ```

   バージョン番号が表示されます。

## GitHub で認証する

Copilot CLI を初めて起動すると、GitHub アカウントでの認証が求められます。

1. Copilot CLI を起動します。

   ```bash
   copilot
   ```

2. device code による認証が求められた場合は、案内に従って認証し、Copilot CLI を許可します。
3. Copilot CLI に次の prompt が表示されます。

   ```plaintext
   Copilot can read files in this folder and, with your permission, edit them or run code and shell commands. It will remember your permissions for the rest of this session.

   Do you trust the files in this folder?
   ```

4. 表示されたパスが Tailspin Toys リポジトリであることを確認し、**Yes, and remember this folder for future sessions** を選択して yes と答えます。

> [!NOTE]
> Codespace では、GitHub セッションを通じてすでに認証されている場合があります。認証を求められずに Copilot CLI が起動すれば、そのまま利用できます。

## 基本を確認する

通常の shell prompt で command を入力すると Codespace 上で直接実行されます。Copilot CLI の起動後、自然言語は agent に送られ、slash command は会話を制御します。

1. `/model` を入力し、矢印キーで **Auto** を選択します。<kbd>Enter</kbd> を押し、もう一度 <kbd>Enter</kbd> を押して確定します。
2. `/help` を入力してインストール済みバージョンで利用できる command を確認し、<kbd>Esc</kbd> を押して help 画面を閉じます。
3. 次の質問を Copilot に送り、正しく動作することを確認します。

   ```plaintext
   What are the key files in this project?
   ```

4. 応答を読み、回答する前に Copilot がリポジトリを調べることを確認します。
5. `/mcp list` を入力し、組み込みの GitHub MCP server が利用可能であることを確認します。
6. Copilot にフィルタリング issue を探してもらいます。

   ```plaintext
   Using GitHub MCP, find the issue in this repository titled "Allow users to filter games by category and publisher." Give me its URL and a short summary. Don't change anything.
   ```

7. 表示された URL を開いて issue を読みます。最初の小さな変更の後で、これを使います。

> [!TIP]
> 通常の Copilot CLI セッションは、ターミナルで現在 checkout しているブランチを使います。自動的に worktree は作成しません。変更ごとに feature branch を作成します。

## ワークショップ用の shortcut を使う

Copilot CLI は、許可されていない tool を使う前に通常確認を求めます。このワークショップでは `--yolo` を付けて再起動します。ユーザーが許可したこの shortcut は、Codespace 内で作業に集中できるよう、確認 prompt を省略します。

> [!CAUTION]
> `--yolo` は (`--allow-all-tools`、`--allow-all-paths`、`--allow-all-urls` を使って) すべての操作を自動的に許可します。Codespace や VM などの分離された環境でのみ使い、日常の開発で既定値として alias にしないでください。詳しくは [Allowing and denying tool use][allow-all-warning] を参照してください。

このワークショップでは `--enable-all-github-mcp-tools` も付けます。後のレッスンで issue やプルリクエストを操作するため、GitHub MCP の読み取り・書き込み tool が有効になります。Codespace はローカル コンピューターへのアクセスを制限しますが、認証された GitHub resource は実際のものです。公開やマージの前に変更を確認してください。

1. `/exit` で Copilot CLI を終了します。
2. リポジトリ root から再起動します。

   ```bash
   copilot --yolo --enable-all-github-mcp-tools
   ```

3. プロジェクトについて簡単な質問をし、会話が動作することを確認してから `/exit` で終了します。

Copilot は会話を自動的に保存します。後で instruction を変更したり agent を追加したりしたら、`copilot --resume` で同じ機能会話とブランチに戻ります。

## まとめと次のステップ

このレッスンでは、次のことを行いました。

- npm で GitHub Copilot CLI をインストールする。
- GitHub アカウントで認証する。
- ワークショップのリポジトリを信頼し、簡単な会話を試す。
- 組み込みの GitHub MCP server でフィルタリング issue を見つける。

次は[最初の小さな変更][next-lesson]に取り組み、ゲーム カードに星評価を表示します。

## リソース

- [GitHub Copilot CLI をインストールする][install-cli]
- [GitHub Copilot CLI について][about-copilot-cli]
- [Copilot CLI command リファレンス][cli-reference]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-add-star-rating/
[install-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[allow-all-warning]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli#allowing-and-denying-tool-use
