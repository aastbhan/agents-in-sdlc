---
title: "レッスン 4 - カスタム指示で Copilot を導く"
description: "リポジトリの指示を確認し、ドキュメント標準を追加して、フィルタリングのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを進める必要がある場合は、Copilot がそのガイダンスを参照できるようにします。[Instruction file][instruction-files]は、どのようなコードを作るかだけでなく、どのような構造にするかも伝えます。フィルタリング機能を実装したので、Copilot が使った指示を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの instruction とパス単位の instruction file が agent に渡る仕組みを確認する。
- コーディング標準を守れるよう instruction file を更新する。
- instruction file がコードに与える影響を確認する。

## シナリオ

Tailspin Toys には開発プラクティスに関するガイドラインがあります。

- コメントは、コードを言い換えるのではなく、意図とわかりにくい決定の理由を説明します。
- `db/` と `src/lib/` の export 関数には、目的、パラメーター、戻り値を説明する TSDoc/JSDoc を付けます。注入可能な `db` 引数がある場合はその説明も含めます。
- 再利用可能な Astro component は `Props` contract を説明します。関連コードを変更するときはコメントも更新します。
- 既存の formatting と lint のガイダンスを維持します。

Instruction file を使うと、Copilot がこれらのプラクティスに沿ってタスクを進めるための情報を提供できます。

## Instruction file

カスタム指示は、Copilot にコンテキストや設定を伝え、コーディング スタイルや要件を理解させます。優先するコーディング規約、ライブラリ、コードに含めるコメントの種類などを指定できます。リポジトリ全体に適用する指示も、特定のファイル種別に適用する指示も作成できます。

Instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、このリポジトリへの**すべての**リクエストで Copilot に渡す単一の指示ファイルです。ほとんどのリクエストに関係するプロジェクト全体の情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル種別、タスク向けのガイドラインを記載します。

> [!NOTE]
> ほかの instruction 形式への対応は環境によって異なります。特定の形式を利用する前に、[カスタム指示のサポートに関するリファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム指示ファイルを確認する

スターター プロジェクトに含まれる instruction file を確認し、変更する前の状態を見ておきます。

1. Codespace に戻ります。
2. Codespaces editor で (ターミナルではなく) `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディング ガイダンスを確認します。この指示は、このリポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、Astro、Drizzle データ レイヤー、テストなどの指示を確認します。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` が、指示を適用するファイルを決める glob であることを確認します。
6. `.github/instructions/drizzle.instructions.md` のリンク先も確認します。指示を小さく再利用しやすいファイルに分け、Copilot に例を示せます。

## チームのガイダンスに合わせて instruction file を更新する

既存のファイルは出発点になりますが、TypeScript に新しく生成するコードへ TSDoc comment を追加するルールがありません。中心となる `copilot-instructions.md` を更新します。

1. `.github/copilot-instructions.md` を開き、35 行目付近にある **Code formatting guidance** セクションを探します。
2. 最後の箇条書きとして、次の行を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話の開始時にリポジトリの instruction file を読み込みます。更新後に会話を終了してフィルタリングの会話を再開すると、機能のコンテキストを保ったまま新しい指示を使えます。

1. フィルタリングの会話が開いている場合は `/exit` を入力します。Copilot CLI は会話を自動的に保存します。
2. `game-filters-cli` ブランチのリポジトリ root から、保存済みの会話を再開します。

   ```bash
   copilot --resume
   ```

   選択肢が表示されたらフィルタリングの会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。

3. Copilot に更新したガイダンスを適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を実行して変更された TypeScript ファイルを確認します。新しい TSDoc comment が追加され、コードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が instruction file からコンテキストを得る方法を確認し、機能に新しい標準を適用しました。このレッスンでは、次のことを行いました。

- リポジトリの instruction とパス単位の instruction file が agent に渡る仕組みを確認する。
- コーディング標準を守れるよう instruction file を更新する。
- instruction file がコードに与える影響を確認する。

次は[再利用可能な quality-checks skill をカスタマイズして実行][next-lesson]し、lint とテストを一貫して実行します。

## リソース

- [Copilot CLI のカスタム指示を追加する][instruction-files]
- [カスタム指示のサポート][custom-instructions-support]
- [カスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
