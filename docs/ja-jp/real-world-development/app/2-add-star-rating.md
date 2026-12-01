---
title: "レッスン 2 - 星評価を追加する: 小さな改善"
description: "GitHub Copilot app で最初の agent session を開始してゲーム カードに小さな変更を加え、最初のプルリクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

workspace を確認し、Quick chat を試したので、次は **agent session** を始めてプロジェクトに最初の変更を加えます。変更は小さく保ちます。各ゲームのデータには星評価が含まれていますが、ホームページのゲーム カードにはまだ表示されていません。agent に評価を表示させ、変更をレビューして、最初のプルリクエストとしてマージします。

このレッスンでは、次のことを行います。

- agent session を開始し、session の構造を学ぶ。
- agent に小さく、範囲の明確な変更を依頼する。
- workspace の差分ビューで変更をレビューする。
- アプリをローカルで起動し、ブラウザーで変更を確認する。
- 最初のプルリクエストを作成してマージする。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、ゲーム詳細ページにはすでに表示されています。しかし、ホームページのゲーム カードにはタイトル、カテゴリ、出版社、説明しか表示されていません。最初の練習として、既存の評価をカードに表示します。最初の session に適した、小さく独立した変更です。

## Session の構造

**Session** は、それぞれ独立した workspace で動く agent との会話です。各 session には専用の **Git worktree と branch** が用意されます。そのため、機能追加と bug 修正など複数の作業を同時に進めても、変更が衝突しません。sidebar では session がリポジトリごとにまとめられ、選択して切り替えられます。

Session では、agent との**会話**、ファイルを調べて編集する agent の **tool activity**、差分付きの**変更ファイル一覧**を確認できます。

## Session を開始して変更を依頼する

プロジェクトを確認して機能を実装する新しい session を始めます。[app の設定][prior-lesson]で GitHub リポジトリからプロジェクトを追加しました。そのリポジトリに新しい session を作成し、変更を依頼します。

1. GitHub Copilot app を開きます。
2. sidebar 上部の **+** を選択して session を開始します。
3. repository として `tailspin-toys` を選択します。
4. prompt 欄の下で **new working tree** と **Interactive** mode を選択し、次の prompt を入力します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

5. <kbd>Enter</kbd> を押して prompt を Copilot に送ります。

Copilot app はまず新しい worktree、つまりプロジェクトの分離されたコピーを作成します。次にプロジェクトを調べ、新機能に必要なファイルを見つけてコードを作成します。GitHub Copilot app を使って機能を追加できました。

## 差分をレビューする

小さな変更であっても、AI が生成した変更はマージする前にレビューします。Copilot app で変更を確認しましょう。

1. app の右上にある **Toggle review panel** を選択します。開いた panel で **Changes** を選択し、変更ファイルと差分を確認します。

   ![Create PR の右側に Toggle review panel ボタンがある GitHub Copilot app 上部ツールバー](../../../_images/app-2-review-panel.png)

2. ゲーム詳細を表示する中心的なファイル `GameCard.astro` にコードが追加されています。評価があれば表示し、`starRating` が `null` なら `No rating yet` を表示する、次のような小さな block が追加されます。

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> Copilot は、すべての生成 AI ツールと同様に確率的に動作するため、コードは例と異なる場合があります。似た実装になっているはずです。

## 変更を確認する

ブラウザーを開く前に、agent が実行した自動チェックの結果を確認します。数値の `starRating` と `null` の fallback がテストされていることを確認します。前提条件が不足していたり、チェックが skip されていたりする場合は成功とは見なしません。インストールを許可する前に依頼内容を確認してください。

コードを読んだだけで動作すると判断せず、Copilot に Web サイトを起動してもらい、Copilot app 内の browser canvas で UI を確認します。

> [!TIP]
> Canvas は Copilot app 内で使える interactive widget です。後でカスタム canvas を確認して作成しますが、ここでは組み込みの browser canvas を使います。

1. Copilot にアプリを起動して browser canvas で開くよう依頼します。

   ```plaintext
   Start the app and open it in the browser canvas.
   ```

2. しばらくするとアプリが起動し、Copilot app 内に browser window が開きます。
3. 評価があるゲーム カードに 5 段階評価が表示されることを確認します。
4. 作業が終わったら、次の prompt で session の開発サーバーを停止します。

   ```plaintext
   Stop the dev server and close the browser canvas.
   ```

## 最初のプルリクエストを作成してマージする

機能を実装できたので、コードを既存の codebase にマージするためのプルリクエスト (PR) を作成します。

1. 右上の **Create PR** を選択します。
2. 認証を求められた場合は **Sign in with your browser** を選び、案内に従います。
3. PR 作成に対応する issue が必要だと Copilot が伝えた場合は、案内に従って処理するよう確認します。
4. Copilot が PR を作成します。
5. chat のすぐ上にある **PR** bubble を選択し、review panel で PR を開きます。ここで内容を確認できます。
6. 準備ができたら **Ready to merge** を選択します。
7. 表示された dialog で **Merge pull request** を選択してマージします。

## まとめと次のステップ

GitHub Copilot app を使って最初の変更をリリースしました。このレッスンでは、次のことを行いました。

- agent session を開始し、session の構造を学ぶ。
- agent にゲーム カードの小さく、範囲の明確な変更を依頼する。
- workspace の差分ビューで変更をレビューする。
- アプリをローカルで実行し、ブラウザーで星評価を確認する。
- PR 1 を作成し、チェックをレビューして明示的にマージする。

次は[フィルタリング issue を起点に Plan と Autopilot mode を使い][next-lesson]、より大きな機能を作成します。

## リソース

- [GitHub Copilot app で agent session を扱う][agent-sessions]
- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app で issue とプルリクエストを管理する][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#install-and-configure-the-github-copilot-app
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
