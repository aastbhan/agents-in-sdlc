---
title: "演習 4 - カスタム エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタム エージェントとは

GitHub Copilot の[カスタム エージェント][custom-agents-concept]を使うと、開発ワークフローの特定のタスクや分野に合わせた AI アシスタントを作成できます。リポジトリの `.github/agents` にある Markdown ファイルでエージェントを定義し、目的に合わせた指示、ベスト プラクティス、コーディング パターン、専門知識を Copilot に与えます。たとえば、[WCAG][wcag] への準拠を支援するアクセシビリティ エージェント、安全なコーディング プラクティスに沿うセキュリティ エージェント、一貫したテスト パターンを守るテスト エージェントを作成できます。

カスタム エージェントは、プロジェクト内の `.github/agents` またはグローバルな `~/.copilot/agents` に置く Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を含む YAML フロントマターと、エージェントの動作、専門性、指示を記載する Markdown プロンプトが必要です。

### カスタム エージェントとエージェント スキルの違い

カスタム エージェントと[エージェント スキル][agent-skills-concept]は、どちらも主に Markdown ファイルで定義し、AI に作業方法を伝えるため、似ている部分があります。わかりやすく言うと、**カスタム エージェントは作業者、スキルはツール**です。

カスタム エージェントには独自のコンテキスト ウィンドウがあり、作業の中でスキルや別のエージェントを連携させます。この演習では、アクセシビリティ用カスタム エージェントがサイトをガイドラインに照らしてレビューし、更新します。その作業で、プルリクエスト用スキルやテストを実行・管理するスキルなどを呼び出す場合があります。

> [!NOTE]
> カスタム エージェントの作成に唯一の正解はありません。AI を使うほかの場面と同様に、環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディング プラットフォームを利用できるようにしたいと考えています。ユーザーから、テキストと背景色のコントラストが十分でないため、現在のダーク テーマが読みにくいというフィードバックがありました。デザイン チームは、ユーザーが切り替えられる高コントラスト モードを求めています。

アクセシビリティは重要なので、できるだけ早く実装します。ここではカスタム エージェントを使って機能を作成します。

この演習では、次のことを行います。

- 既存のアクセシビリティ用カスタム エージェントを確認する。
- Copilot Chat のアクセシビリティ エージェントを使って高コントラスト モードを実装する。

## アクセシビリティ用カスタム エージェントを確認する

1. Codespace に戻り、高コントラスト モード用に `main` から新しいブランチを作成します。Exercise 3 のフィルタリング PR とは分けて作業します。

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. `.github/agents/accessibility.md` を開きます。
3. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> `name` と `description` を含む frontmatter は、カスタム エージェントに必須です。

4. 続くセクションを読み、アクセシブルな Web サイト向けコード生成の責務、ベスト プラクティス、HTML・CSS・JavaScript のコード例、よくある落とし穴を確認します。

## Copilot Chat でカスタム エージェントを使う

VS Code の Copilot Chat では、`.github/agents` に定義されたカスタム エージェントをエージェントのドロップダウンから選べます。選択すると、そのエージェントの指示とツールに基づいて会話できます。

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の手順を始める前に Codespace に戻り、Copilot Chat パネルを開きます。**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

1. Chat ビューのエージェントのドロップダウンで **Agent** が選択されていることを確認します。

   ![Chat ビューの agent picker](../../../_images/shared-chat-mode-selector.png)

2. Chat ビュー下部のエージェントのドロップダウンを選択します。既定のエージェントが表示されています。
3. 利用できるエージェントの一覧から **Accessibility agent** を選択します。
4. 次のプロンプトを送信します。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat がコードベースを調べ、変更を提案してプロジェクト ファイルを編集します。編集は、ファイル パスと差分とともにチャット内に表示されます。
6. エージェントが変更したファイルに合わせて、**Files changed** の表示が更新されます。

> [!NOTE]
> 処理には数分かかる場合があります。Copilot は Astro コンポーネント、CSS、関連テストなどを実際に更新します。

次の演習では、作業中の内容をレビューして追加の指示を与えます。

## まとめと次のステップ

このレッスンでは、特定のタスクや分野に合わせた AI アシスタントである [GitHub Copilot のカスタム エージェント][custom-agents]を学びました。チームの専門知識や標準を再利用可能な形にまとめ、Copilot が作業を効果的に進められるようにします。

このレッスンでは、次のことを行いました。

- カスタム エージェントの定義方法を確認する。
- Copilot Chat のエージェント モードでカスタム エージェントを使う。

次は[エージェントの作業を監視して誘導][next-lesson]し、変更を確認しながら同じセッションにライト モードの切り替えを追加します。

## リソース

- [カスタム エージェントについて][custom-agents]
- [IDE でカスタム エージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタム エージェント][custom-agents-vscode]
- [カスタム エージェントの設定][custom-agents-config]
- [awesome-copilot のカスタム エージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP で機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
