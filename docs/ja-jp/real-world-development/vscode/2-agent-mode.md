---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの小さな更新でも、複数ファイルの編集やテスト実行などが必要になる場合があります。開発者は、関連ファイルを探し、変更し、テストし、問題を調査して、編集漏れがあればさらに修正することになります。Copilot Agent Mode はこの作業を支援します。

Copilot Agent Mode は IDE 内でより自律的に作業します。開発者と同様に、プロジェクト構造を調べ、必要なファイルを更新し、テストを実行し、見つかった問題を修正します。Agent Mode を使ってサイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる用途の機能です。Agent mode は IDE 内で作業し、すばやいフィードバックと対話を可能にします。Cloud agent は issue とプルリクエストを通じてやり取りし、チームの一員のように非同期で作業します。

この演習では、次のことを学びます。

- Copilot Agent Mode がプロジェクトを調べ、関連ファイルを特定し、複数ファイルを調整して変更する方法。
- UI とデータ レイヤーにまたがる機能を実装する方法。
- Copilot が生成した変更とテストを、コードベースにマージする前にレビューする方法。

## シナリオ

ゲームの一覧が増えてきたため、カテゴリと出版社で絞り込めるようにします。前の演習では publishers helper を追加しました。ここでは Copilot Agent Mode を使い、データ レイヤー、UI、テストの残りを完成させます。

## Tailspin Toys の Web サイトを起動する

変更を加える前に、Tailspin Toys の現在の機能を確認します。これはボードゲームをテーマにしたクラウドファンディング サイトです。ゲームの一覧と詳細を表示します。サイトは単一の Astro アプリで、ビルド時に静的 HTML を生成します。ページは frontmatter 内で Drizzle ORM を使ってローカル SQLite データベースを直接参照します。別の backend API や client-side UI framework はありません。再利用可能なデータ アクセス helper は `src/lib/` に置き、操作性は標準 DOM API を使う小さな scope の Astro `<script>` で追加します。

### Web サイトを起動する

1. Codespace に戻ります。前の演習の後、`main` に戻っているはずです。
2. Codespace 内で <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. `main` を更新してフィルタリング用ブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドでサイトを起動します。

   ```bash
   npm run dev
   ```

   Astro の開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くか尋ねるダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルに表示された `http://localhost:4321` を選択してサイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost の URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に転送されます。これは Codespace で実行中の Web サーバーへのプライベート トンネルです。

### Web サイトを確認する

サイトを起動したら、次の主な機能を確認します。

- **ホームページ:** ボードゲームのタイトル、画像、説明を一覧表示します。
- **ゲーム詳細ページ:** ゲームを選択すると、タイトル、説明、出版社、カテゴリなどが表示されます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の手順を始める前に Codespace に戻り、Copilot Chat パネルを開きます。**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

サイトは動作しますが、さらに機能を追加します。テンプレートからプロジェクトを作成したときに issue のバックログも用意されています。Copilot に項目を表示してもらいましょう。

1. Chat ビューの agent dropdown で **Agent** を選択します。Agent はファイルをまたぐ変更を計画・実装し、ターミナル コマンドとツールを実行します。

   ![Chat ビューの agent picker](../../../_images/shared-chat-mode-selector.png)

2. 利用できるモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップは、特定のモデルを推奨するものではありません。作成時に Claude Sonnet 4.5 を使用したため、手順に含めています。出力をできるだけ一貫させることが目的ですが、LLM は確率的に動作するため、例と異なる提案が表示されることがあります。これは通常の動作です。

> [!NOTE]
> 確率的な動作により、Copilot が別の MCP command を使う場合がありますが、タスクは完了できるはずです。

3. 次のプロンプトを Copilot に送り、バックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して issue 一覧を取得する command を実行します。
5. 表示された issue の一覧を確認します。

Copilot がユーザーに最も役立つと思われる項目を優先順位付けしたことを確認します。

## Instruction file を確認する

コードを生成する前に、作業のコンテキストを Copilot に与える instruction file を確認します。Web サイトの機能追加方法を説明する [user interface (UI) instruction file](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md) を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加のガイダンスを確認します。アーキテクチャの概要、component 設計、テスト可能性、アクセシビリティの原則、ファイル種別に対応する Astro、Tailwind CSS、Drizzle の指示へのリンクが含まれます。

> [!TIP]
> Instruction file から、別の instruction file やプロジェクトのファイルを参照できます。パスは instruction file の場所からの相対パスです。指示を再利用し、大きな内容を小さなファイルに分け、Copilot に例を示せます。

## フィルタリング機能を実装する

フィルタリングには、少なくとも次の 3 つの変更が必要です。

- データ レイヤー (`src/lib/`) にフィルタリング ロジックを追加または調整する。
- フィルタリング動作のテストを追加または更新する。
- ゲーム一覧ページにフィルタリング UI を追加する。

コードをマージする前にテストが成功する必要があります。Copilot Agent Mode に機能追加を依頼しましょう。

1. 現在の会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択して instruction file を追加します。

   ![UI instruction file を選択する画面](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューの agent dropdown で **Agent** が選択されていることを確認します。

   ![Chat ビューの agent picker](../../../_images/shared-chat-mode-selector.png)

4. モデルが **Claude Sonnet 4.5** のままであることを確認します。
5. バックログの関連 issue に基づいて機能を実装するよう、次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査し、機能に関係するデータ レイヤー、UI、テストのファイルを探して、更新とテスト実行を始めます。

   ![Copilot がプロジェクト ファイルを調べている画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの更新、テスト実行などを行います。タスクやコードベースによって数分かかる場合があります。作業中、エディターに **Keep** と **Undo** が表示されることがあります。処理中に選択する必要はありません。完了後、すべての変更に対して選択できます。

7. Copilot に確認されたら **Continue** を選択してテストを実行します。

   ![テスト実行の確認を求める Copilot Chat の画面](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、テストが失敗したりする場合があります。Copilot はコード生成とテストを繰り返し、エラーがないと判断するまで作業します。

   ![Copilot Agent Mode のセッション完了画面](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot や AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いているブラウザーに戻り、新しい機能を試します。
11. 動作とコードを確認したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent Mode を使って Tailspin Toys に機能を追加しました。次のことを学びました。

- Copilot Agent Mode で UI とデータ レイヤーにまたがる機能を実装する。
- Copilot Agent Mode がプロジェクトを調べ、関連ファイルを特定し、調整して変更する。
- コードベースにマージする前に、生成された変更とテストをレビューする。

次は [Playwright MCP server で機能をテスト][next-lesson]し、プルリクエストを作成します。

### ボーナスの演習 — ページネーションを実装する

ゲーム一覧が増えるとページ分割が必要になります。この演習で学んだ方法を使って、Copilot にページネーションの実装を依頼してください。

- 既存の instruction file を使うなど、プロジェクトのベスト プラクティスに従います。
- ページサイズをユーザーが選べるようにするか、固定にするかを決めます。
- 希望する実装に必要な情報をプロンプトに含めます。
- 必要に応じて Copilot に変更とコンテキストを伝え、反復します。これは通常の Copilot の使い方です。

## リソース

- [Copilot の ask、edit、agent mode: それぞれの役割と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
