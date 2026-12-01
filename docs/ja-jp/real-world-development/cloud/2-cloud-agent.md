---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: カスタム指示][previous-lesson]

多くの組織が、未解決のセキュリティ issue、更新が必要なレガシー コード、実装の時間がなくバックログに残った機能要望など、技術的負債に直面しています。GitHub Copilot cloud agent は、コードの更新や機能の追加などを自律的に実行します。完了すると、人がレビューできるドラフト PR を作成します。時間のかかる作業を委任することで、開発者はより大きな課題に集中できます。

このレッスンでは、Copilot cloud agent を使って次のことを学びます。

- コード生成環境をカスタマイズする。
- 操作を安全に行う。
- issue の範囲を明確にする重要性を理解する。
- issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には対処したい技術的負債があります。最初のサイトを作った請負業者がドキュメントを整備しておらず、コード内の説明が不足しています。まず、アプリケーションのすべての export された関数に TSDoc doc comment を追加します。

デザイン チームは、ゲーム詳細ページに関連ゲーム (同じカテゴリの別タイトル) を表示して、ゲームを探しやすくしたいと考えています。完成度の高い実装はまだ必要ありません。ユーザー体験の受け入れテストに使えるものを求めています。この作業は現在ブロックされていますが、ほかに優先度の高い issue があります。

どちらも後回しになりやすい作業の例です。Copilot cloud agent に割り当てれば、非同期で処理している間に別の作業を進め、後から結果をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人の開発者と同様にバックグラウンドでタスクを実行できます。[GitHub issue を Copilot に割り当てる][assign-issue]などの方法で作業を依頼できます。割り当てると Copilot は進行状況を追跡するドラフト プルリクエストを作成し、環境を設定して作業を始めます。実行中または完了後にセッションを確認できます。レビューの準備ができると、プルリクエストで通知されます。

## 範囲を明確にした指示の重要性

GitHub Copilot によって考える手間がなくなるわけではありません。単純に見える操作にも複雑さがあります。[Copilot cloud agent に依頼する作業の範囲を適切に定めてください][cloud-agent-best-practices]。AI ペア プログラマーとして、段階的に進め、学び、試し、必要に応じて調整します。生成 AI を加えてもソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習ではカスタム指示とその役割を学びました。まだ確認していない場合は `.github/copilot-instructions.md` を見てください。Copilot cloud agent に作業を依頼する前に、このリポジトリに用意された instruction file を読み取り専用で確認すると、後でその影響を判断できます。

リポジトリの GitHub Web UI または起動中の Codespace で、次のファイルを確認します。

- `.github/copilot-instructions.md`: **Code standards** を確認し、TypeScript の規約と TSDoc doc comment の要件に注目します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` frontmatter を確認します。`**/*.test.ts` に一致するファイルに適用されます。

次のセクションで `Code lacks documentation` issue を cloud agent に割り当てると、作成されたプルリクエストで TSDoc doc comment、TypeScript の規約、コメント ヘッダーを確認できます。後の演習で PR をレビューするときに、もう一度取り上げます。

## Copilot cloud agent の開発環境を設定する

コードを作成する際は、通常、適切な状態を保つために環境の設定やスクリプトの実行が必要です。SWE のように作業する Copilot にタスクを割り当てる場合も同じです。

Cloud agent は GitHub Actions を使って環境を準備します。`.github/workflows/copilot-setup-steps.yml` に[セットアップ用ワークフロー][setup-workflow]を作成すると、作業開始前に必要な開発ツールと依存関係を利用できるように設定できます。このラボ用に事前設定されているワークフローでは、Node.js、プロジェクトの依存関係、end-to-end テスト用のブラウザー、単一 Astro アプリ用に migration と seed を済ませた SQLite データベースを用意します。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 手順の実行に必要な最小限の権限だけを設定します。Copilot は自身の操作に専用の token を使います。
    permissions:
      # 依存関係のインストールなど、セットアップ手順でリポジトリを clone する場合は `contents: read` 権限が必要です。clone しない場合は、手順の完了後に Copilot が自動で行います。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体は Astro + Drizzle/libSQL です)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ローカル SQLite データベースを migrate して seed し、build とテストに必要なデータを用意します。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub Actions ワークフローと同じ形式ですが、主に次の点を確認します。

- `copilot-setup-steps` という 1 つの job があり、Copilot がプルリクエスト作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` trigger を使うため、リポジトリの **Actions** タブから手動で実行し、Copilot が使う前にワークフローを検証できます。

## ドキュメントを追加する

ドキュメントが重要なのは周知のとおりですが、古いままになっていたり、まったく存在しなかったりするプロジェクトもあります。これは生産性を下げ、コードベースの保守や新しい開発者の受け入れを難しくする技術的負債です。Copilot はドキュメント作成も支援できます。まず、この作業を Copilot cloud agent に割り当て、後の演習で結果をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して issue 作成画面を開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当て画面を開きます。

   ![Copilot を issue に割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` のようなタイトルのプルリクエストを開きます。表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が作成した todo list が表示されます。

> [!NOTE]
> todo list が PR に表示されるまで数分かかることがあります。Copilot は先ほどのワークフローを実行して環境を準備し、プロジェクトを分析して、問題の解決方法を決めています。

13. todo list と、Copilot が実行するタスクを確認します。
14. プルリクエストのタイムラインを下へスクロールし、Copilot が issue の作業を始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

   ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示が見えるように、ブラウザーを更新する必要がある場合があります。

16. セッションをスクロールして、Copilot がコードを調査し、状態を理解し、方針を決め、コードを作成する過程を確認します。

作業には数分かかることがあります。Cloud agent の主な利点は、タスクを非同期で進められることです。別の作業を進める間に、もう 1 つのタスクを cloud agent に割り当てましょう。

## ゲーム詳細ページに関連ゲームを追加する

Cloud agent に作業を分けて任せれば、自分は別のタスクに集中できます。デザイン チーム向けの関連ゲーム表示も、cloud agent に割り当てます。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して issue 作成画面を開きます。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当て画面を開きます。

   ![Copilot を issue に割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

その後、issue の最初のコメントに 👀 が表示され、Copilot が作業を開始したことがわかります。

![issue で Copilot の作業中を示す eyes emoji](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼を処理しています。SWE と同様にバックグラウンドで作業するため、常に監視する必要はありません。完了後にレビューできます。それでは、カスタム エージェントの作成と使用を確認しましょう。

## まとめと次のステップ

このレッスンでは [GitHub Copilot cloud agent][copilot-agents] を使い、issue を非同期で処理するよう依頼しました。技術的負債への対応、新機能の作成、別のフレームワークからのコード移行などに活用できます。

このレッスンで確認した内容は次のとおりです。

- コード生成環境をカスタマイズする。
- 操作を安全に行う。
- issue の範囲を明確にする重要性を理解する。
- issue を Copilot に割り当てる。

Cloud agent がバックグラウンドで作業している間に、次はカスタム エージェントを作成して使います。[Copilot cloud agent は MCP server も使用できます][cloud-agent-mcp]。また、前のモジュールで扱ったカスタム指示も利用します。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
