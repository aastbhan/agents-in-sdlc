---
title: "レッスン 5 - quality-checks skill をカスタマイズして使う"
description: "既存の quality-checks skill を確認し、結果のレポート形式をカスタマイズして、フィルタリング機能を検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くこと以外にも、必要な作業があります。これまでは手動で動作を確認し、instruction file を使って標準に沿うようにしてきました。テスト、lint、ほかの継続的インテグレーション (CI) の作業には **agent skill** が適しています。Skill は、Copilot がこうした操作を正しく実行できるようにします。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` skill を確認する。
- 結果の形式をカスタマイズする。
- skill を再読み込みして実行する。

## シナリオ

Tailspin Toys は、ユニットテスト、lint、型チェックに `quality-checks` skill を使っています。チームは、結果を読みやすくするためレポートを改善したいと考えています。

## 指示、script、resource

Agent skill は、再利用可能なタスク指示、実行可能な script、補助 resource をまとめ、必要なときに agent が読み込めるようにします。基本的には、skill 名のフォルダーと、その中の `SKILL.md` で構成されます。Markdown には、skill の名前と説明を含む frontmatter、skill の概要、呼び出すタイミングのガイダンスを記載します。必要に応じて、フォルダーに script やその他の resource を追加できます。

> [!NOTE]
> Skill に追加のフォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` skill は、プロジェクトにある command を使うため、`SKILL.md` のみで構成されています。

Skill は、チームで共有・再利用するリポジトリ資産として `.github/skills` に置くことも、ユーザーの skill folder `~/.copilot/skills` に置くこともできます。

## Skill を確認する

ユニットテスト、lint、型チェックを実行するために Tailspin Toys チームが作成した `quality-checks` skill を確認しましょう。

1. Codespace に戻り、Codespaces editor で `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭にある `name` と `description` を読みます。説明によって、Copilot はいつ skill を呼び出すか判断できます。
3. テストと lint の手順を Copilot に伝える指示を確認します。
4. **Results output formatting** セクションがまだないことを確認します。

## 変更する前に skill を実行する

Copilot CLI では、skill を直接指定するか、自然言語で依頼できます。3 種類のチェックを実行しましょう。

1. Interactive mode のフィルタリング会話に戻ります。
2. 次の prompt を送信します。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されるレポートを確認します。

## レポートをカスタマイズする

実行した内容、成否、ツールが報告した情報がわかる、より良いレポートにします。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. ファイルの最後に次のセクションを追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. ファイルは自動的に保存されます。

## 更新した skill を実行する

Copilot CLI は、会話を再起動せずに編集した skill を再読み込みできます。

1. 次を入力します。

   ```plaintext
   /skills reload
   ```

2. 先ほどとまったく同じ prompt を使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 1 回目のレポートと比較します。

## まとめと次のステップ

既存の agent skill をカスタマイズして実行しました。このレッスンでは、次のことを行いました。

- ユニットテスト、lint、型チェックを行う `quality-checks` skill を確認する。
- 結果レポートの形式をカスタマイズする。
- skill を再読み込みして実行する。

この変更はフィルタリング機能の PR に含めます。次は [Playwright MCP server][next-lesson] を使い、Copilot がサイトを直接操作できるようにします。

## Skill の例

以下は追加課題ではなく、参考用のコミュニティ サンプルです。

- [Agent Skills 仕様][skill-spec]
- [コントリビューション workflow: `make-repo-contribution`][contribution-example]
- [要件ドキュメント: `prd`][prd-example]
- [図と export script: `drawio`][drawio-example]
- [ブラウザー テスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
