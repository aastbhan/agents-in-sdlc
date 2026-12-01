---
title: "レッスン 1 - GitHub Copilot app をインストールする"
description: "GitHub Copilot app をインストールしてサインインし、テンプレートから作成したリポジトリを接続して、workspace を確認し簡単なチャットを試します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** は、agent を使った開発向けのデスクトップ アプリです。GitHub Copilot CLI を基盤として GitHub と統合されているため、リポジトリ、ブランチ、CI pipeline をすぐに利用できます。複数の agent を並行して動かし、それぞれ独立した workspace で作業させる workflow に適しています。Node.js のインストールとプロジェクトの準備ができたので、app をインストールしてリポジトリを接続します。

このレッスンでは、次のことを行います。

- GitHub Copilot app をインストールしてサインインする。
- GitHub リポジトリからプロジェクトを app に追加する。
- workspace とテンプレートで準備されたバックログを確認する。
- 簡単なチャットで app について質問する。

## シナリオ

チームは、増え続けるバックログに取り組むため AI agent の導入を進めています。Copilot app を使うと、issue の選択、agent の起動、変更のレビュー、プルリクエストのマージを 1 か所で管理できます。このレッスンでは app をインストールしてリポジトリを接続し、プロジェクトについての会話を始める方法を学びます。

> [!NOTE]
> 対象の Copilot プランが必要です。Copilot Free、Copilot Student、または有料プラン (Pro、Pro+、Business、Enterprise) を利用できます。Copilot Business または Enterprise の場合、管理者が **GitHub Copilot app** policy を有効にしておく必要があります。

## GitHub Copilot app をインストールして設定する

まず GitHub Copilot app をインストールします。Windows、macOS、Linux 版があります。インストールして認証し、Tailspin Toys リポジトリを app に追加しましょう。

1. ブラウザーで [GitHub Copilot app のページ][download-app]を開きます。
2. 使用している platform 用の app をダウンロードし、ページの手順に従ってインストールします。
3. インストール後、app を開きます。
4. **Sign in to GitHub** を選択し、GitHub.com または GHE.com アカウントでサインインします。データ所在地を使う GitHub Enterprise Cloud の場合は **GitHub Enterprise Cloud** を選び、求められたら `*.ghe.com` の hostname を入力します。

   GitHub Enterprise Server を使用する場合は、まず cloud account で onboarding を完了します。その後 **Settings** を開き、**Accounts**、**Add account**、**GitHub Enterprise Server** の順に選択します。[Enterprise Server のサインイン ガイド][ghes-sign-in]に従い、ブラウザーで app を認証します。

5. onboarding でリポジトリを選択する画面が表示されたら、テンプレートから作成した Tailspin Toys リポジトリを選択します。選択をスキップし、onboarding 後にプロジェクトを追加することもできます。
6. theme を選ぶよう求められたら選択し、onboarding を完了します。
7. sidebar の **Sessions** にリポジトリが表示されていることを確認します。すでに表示されていれば、再度追加する必要はありません。
8. リポジトリが接続されていない場合は、**Sessions** の横にある **+** を選択して新しい session を作成し、**Add GitHub repository** を選択します。前提条件のレッスンで記録した owner と repository 名を使います。
9. sidebar にリポジトリが表示されることを確認します。この画面では `tailspin-toys` などの repository folder が **Sessions** の下にまとまり、その下に個別の session が表示されます。

## Workspace を確認する

プロジェクトを接続したら、sidebar の主な領域を確認します。

- **New** - Copilot との新しい chat session を開始します。
- **Pull requests** - app の GitHub 統合でプルリクエストを確認します。一覧の閲覧と filter、CI status の確認、レビューを app 内で行えます。
- **Issues** - issue の一覧を閲覧して filter し、issue から session を始めます。
- **Automations** — 保存した agent task をスケジュールまたはオンデマンドで実行します。todo list や定期的な保守など、繰り返し作業を任せるのに便利です。ワークショップでは次の手順として紹介します。演習の一部ではありません。
- **Customize** - MCP server、plugin、skill などを Copilot app に追加します。後で Playwright MCP を設定するときに使います。
- **Chats** — branch や専用 workspace が不要な質問やブレインストーミングのための軽い会話です。最初の chat を始めると表示されます。表示されていない場合は **Sessions** の横にある **+** を選び、最初の chat を始めます。
- **Sessions** — repository folder と agent session をまとめます。`tailspin-toys` などのリポジトリ名を選ぶと repository view が開き、その下の session を選ぶと会話に戻れます。各 session は独立した workspace で動くため、変更が衝突せず複数の作業を同時に進められます。星評価の追加で最初の session を作成します。

ワークショップを進めながら workspace の使い方を学びます。

> [!TIP]
> 操作方法がわからない場合や機能の有無を知りたい場合は、Copilot に質問してください。案内を受けられます。

### 準備済みのバックログを確認する

ほとんどのプロジェクトと同じように、Tailspin Toys にもバックログがあります。テンプレート作成時に用意された issue を確認しましょう。

1. sidebar の **Sessions** の下にある Tailspin Toys の repository folder を選択します。folder の下にある個別 session ではありません。repository 上部の navigation で **Issues** を選択します。
2. issue 番号ではなくタイトルで、次の issue を探します。

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. issue を選択して詳細を読みます。それぞれの issue から agent session を開始できます。最初の小さな変更を終えた後、フィルタリング issue から作業を始めます。

> [!NOTE]
> **Issues** と **Pull requests** の一覧は、Copilot app に追加したリポジトリの項目だけを自動的に表示します。ほかのリポジトリの work item を見たい場合は、リポジトリを app に追加してください。

## 簡単な chat を試す

app の使い方に慣れるために、app 自体について質問してみましょう。Quick chat は、branch や worktree を作らずに質問やブレインストーミングを行えます。session を作る必要がない、短時間の質問に適しています。

1. sidebar の **Chats** の横にある **+** を選択して新しい chat を開きます。**Chats** がまだ表示されていない場合は、**Sessions** の横にある **+** を選択して最初の chat を始めます。終了後に **Chats** が表示されます。
2. app 自体の session の動作について質問します。

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 会話ビューで応答を読みます。各 session が独立した Git worktree で実行されるため、複数 agent を並行して動かしても変更が衝突しません。会話は続けても、いつでも新しい chat を始めてもかまいません。

## まとめと次のステップ

GitHub Copilot app をインストールしてプロジェクトを接続し、workspace を確認しました。次のことを学びました。

- app をインストールして GitHub にサインインする。
- GitHub リポジトリからプロジェクトを追加する。
- workspace と **Issues** にある準備済みのバックログを確認する。
- Quick chat で簡単な質問をする。

次は[最初の agent session][next-lesson]を始め、ゲーム カードに星評価を表示します。

## リソース

- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app を使い始める][getting-started]
- [GitHub Copilot app で agent session を扱う][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
