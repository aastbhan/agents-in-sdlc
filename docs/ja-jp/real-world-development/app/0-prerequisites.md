---
title: "レッスン 0 - 前提条件"
description: "GitHub Copilot app のレッスンに向けて、Node.js をインストールし、Tailspin Toys プロジェクトの自分用コピーをテンプレートから作成します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

GitHub Copilot app は、Copilot と GitHub を使うためのデスクトップ アプリです。issue やプルリクエストにすばやくアクセスでき、GitHub Copilot を使った開発もできます。このワークショップではローカル環境で、Astro を使った Tailspin Toys アプリを GitHub Copilot app で更新します。まずローカルに Node.js をインストールし、その後 Copilot app をインストールします。

このレッスンでは、次のことを行います。

- プロジェクトのテストをローカルで実行できるよう Node.js をインストールする。
- テンプレートから Tailspin Toys プロジェクトの自分用コピーを作成する。

## Node.js をインストールする

いくつかのレッスンでは、agent に機能を実装してもらい、Tailspin Toys のテストをローカルで実行します。プロジェクトに必要な runtime は **[Node.js][nodejs]** のみです。現在の **LTS** release をインストールします。

どの platform でも簡単な方法は、公式 installer を使うことです。

1. Windows Terminal、macOS のターミナルなど、普段使っている terminal を開きます。
2. 次の command でインストール済みの Node.js のバージョンを確認します。

   ```shell
   node --version
   npm --version
   ```

3. どちらの command も成功し、Node.js がプロジェクトの README と `package.json` に記載された要件を満たしている場合は、次のセクションに進みます。

> [!TIP]
> Node.js が未インストールの場合、または更新が必要な場合にのみ、次の手順を行います。

4. [Node.js のダウンロード ページ][node-download]を開きます。
5. 使用している OS 用の **LTS** build をダウンロードします。
6. installer を実行し、既定の設定を受け入れます。Windows では **Add to PATH** を選択したままにします。
7. インストール後、新しい terminal を開きます。
8. 新しい terminal で次の command を実行し、インストールを確認します。

   ```bash
   node --version
   npm --version
   ```

9. インストールされた Node.js と npm のバージョンが表示されます。

> [!IMPORTANT]
> Copilot app の agent からも `node --version` と `npm --version` を実行できる必要があります。普段の terminal で成功しても、app から使えるとは限りません。Node.js のインストールや PATH の変更後は、app を完全に終了して再起動します。セッションで command が引き続き失敗する場合は、続行する前に[セッション環境のトラブルシューティング手順][session-environment]を確認してください。

> [!IMPORTANT]
> 各 worktree でも、プロジェクトの依存関係と E2E チェック用 Playwright Chromium が必要です。worktree を準備するときは Tailspin Toys リポジトリの README に従い、インストールの許可を求められたら内容を確認してください。

## ラボ用リポジトリを設定する

Tailspin Toys プロジェクトの自分用コピーを使います。[テンプレート リポジトリ][template-repository]から作成すると、ラボに必要なファイルがすべて含まれます。Copilot app のインストール後に接続します。

1. 新しいブラウザー ウィンドウでラボの GitHub リポジトリ `https://github.com/github-samples/tailspin-toys` を開きます。
2. リポジトリ ページで **Use this template** を選択し、**Create a new repository** を選択します。

   ![Use this template ボタンから Create a new repository を選択する画面](../../../_images/app-0-use-template.png)

3. GitHub または Microsoft が主催するイベントでワークショップを受講している場合は、メンターの案内に従います。それ以外の場合は、GitHub Copilot を利用できる組織にリポジトリを作成します。

   ![テンプレートに github-samples/tailspin-toys が設定され、リポジトリ名が入力された Create a new repository フォーム](../../../_images/app-0-create-repository.png)

4. 作成したリポジトリのパス (**organization-or-user-name/repository-name**) をメモします。以降の演習で使用します。

> [!NOTE]
> テンプレートからリポジトリを作成すると、GitHub issue のバックログも自動的に作成されます。ワークショップではこの issue を使います。自分で issue を登録する必要はありません。

新しいワークショップ テンプレートからコピーを作成してください。テンプレートにはリポジトリ指示、アプリケーション コード、テスト、`quality-checks` skill、既存の canvas 拡張機能が含まれます。ワークショップでは skill をカスタマイズし、QA agent を作成します。古いコピーを使う場合は、必要なファイルがあるか講師に確認してください。

## まとめと次のステップ

準備ができました。このレッスンでは、プロジェクトをビルド・テストするために Node.js をインストールし、テンプレートから Tailspin Toys リポジトリの自分用コピーを作成しました。

次は [GitHub Copilot app をインストール][next-lesson]し、作成したリポジトリを接続して workspace を確認します。

## リソース

- [Node.js をダウンロード][node-download]
- [テンプレートからリポジトリを作成する][template-repository]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../1-install-copilot-app/
[nodejs]: https://nodejs.org/
[node-download]: https://nodejs.org/en/download
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[session-environment]: ../3-agent-modes/#start-a-session-from-the-issue
