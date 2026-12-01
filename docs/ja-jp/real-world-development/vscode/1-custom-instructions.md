---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにします。Copilot と情報を共有する方法はいくつかあります。その中心となるのが [instruction file][instruction-files] です。コード生成で何をするかだけでなく、どのように進めるかも Copilot に伝えます。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパス単位の instruction file を確認し、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどう伝わるかを学ぶ。
- *現在の* 指示を使って、フィルタリング用の最初のデータ部分 (publishers helper) を生成する。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加する。
- 同じプロンプトをもう一度実行し、生成コードが新しい標準に沿うことを確認する。
- 指示の更新とフィルタリングの基礎を `main` に commit し、次の演習で Copilot が利用できるようにする。

> [!CAUTION]
> 生成コードが設定した標準から外れることがあります。Copilot は確率的に動作します。この演習では、指示の更新後に動作の傾向がどう変わるかを確認します。出力を一字一句一致させることが目的ではありません。

## Instruction file

### シナリオ

Tailspin Toys には開発プラクティスに関するガイドラインがあります。

- データ レイヤーには必ずユニットテストを用意します。
- UI はダーク モードに対応し、モダンな印象にします。
- コードのドキュメントには TSDoc doc comment を使います。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

Instruction file を使うと、Copilot がこれらのプラクティスに沿ってタスクを実行するための情報を提供できます。

### カスタム指示

カスタム指示は、Copilot にコンテキストや設定を伝え、コーディング スタイルや要件を理解させます。優先するコーディング規約、ライブラリ、コードに含めるコメントの種類などを指定できます。リポジトリ全体に適用する指示も、特定のファイル種別に適用する指示も作成できます。

Instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、このリポジトリへの**すべての**リクエストで Copilot に渡す単一の指示ファイルです。技術スタック、プロジェクト概要、ベスト プラクティスなど、ほとんどのチャットや CLI リクエストに関係する情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別に適用します。TypeScript や Astro などの言語、UI component の作成、ユニットテストの追加といったタスクのガイドラインに使えます。

> [!NOTE]
> IDE では、instruction file は Copilot Chat のコード生成に使われます。コード補完や next-edit suggestion には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの指示と `applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使います。
>
> Copilot は [ほかの標準に基づく instruction file][custom-instructions-support] (AGENTS.md や CLAUDE.md など) もサポートしています。

### Instruction file を管理するためのベスト プラクティス

Instruction file の作成方法を詳しく扱うことは、このワークショップの範囲外です。サンプル プロジェクトの例から、次の方針を確認できます。

- `copilot-instructions.md` には、作成中のもの、プロジェクト構造、全体に適用するコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` は、ユニットテスト、Astro component、データ レイヤーなどのファイル種別や、特定のタスクに関する指示に使います。
- 自然言語で明確に書き、望ましいコードと望ましくないコードの例を示します。

Instruction file の作成にも AI の利用にも、唯一の正解はありません。試しながらプロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、十分な instruction file を用意しましょう。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けの指示があります。
>
> Copilot に instruction file を作成してもらうこともできます。VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` など、利用する surface によって方法が異なります。各ハーネスの該当レッスンで説明します。
>
> テンプレートや出発点を探す場合は、instruction file、カスタム エージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリに含まれる instruction file を読みます。中心となる `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** に関するガイダンスにも注目します。これらの指示は Copilot とのすべてのやり取りに適用されます。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データ レイヤー、テストなどの instruction file があります。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。リポジトリ ルートからの相対 glob で、指示を適用するファイルを決めます。たとえば `**/*.test.ts` に一致する TypeScript のテスト ファイルが対象です。
5. このプロジェクトのユニットテスト作成に関する指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて末尾まで確認します。`unit-tests.instructions.md` などの別の instruction file や、プロジェクト内の既存ファイルへのリンクがあります。大きな指示を小さく再利用しやすいファイルに分け、Copilot に例を示せます。ここに記載されたパスはリポジトリ ルートではなく instruction file からの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** にはコーディング標準がありますが、コード内ドキュメントの要件はまだありません。次の手順で TSDoc doc comment とファイル コメント ヘッダーのルールを追加します。

## 変更用ブランチを作成する

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の手順を始める前に Codespace に戻り、Copilot Chat パネルを開きます。**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

カスタム指示の効果を確認するため、まず現在の指示でプロンプトを実行します。その後、指示を更新して同じプロンプトを送り、変化を確認します。

1. 前の演習で開いたエディター タブを閉じ、Copilot が必要なコンテキストだけを使うようにします。
2. `src/lib/publishers.ts` を開き、helper の作成場所を Copilot に示します。
3. Chat ビューの agent dropdown で **Agent** を選択し、ファイルを編集できるようにします。

   ![Chat ビューの agent picker](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調べ、helper とテストなどのコードを更新します。
6. 提案された helper が型付き関数で、最初の引数に `db` client を受け取り、型付き publisher 配列を返すことを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ レイヤー規約に基づいています。
7. 提案されたコードに TSDoc doc comment とファイル レベルのコメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくても doc comment を追加する場合があります。その場合も問題ありません。重要なのは指示を更新した後の一貫性の向上です。

## リポジトリ標準を追加する

`.github/copilot-instructions.md` は、Copilot にプロジェクト全体の情報を伝えるファイルです。コード生成の質を高めるため、コーディング標準を追加します。

1. `.github/copilot-instructions.md` を再度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。現在はコーディング標準が記載されていますが、コード内ドキュメントのルールがありません。
3. 既存の標準の直後に次の Markdown 行を追加し、ファイル コメント ヘッダーと TSDoc doc comment を追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> Instruction file はリポジトリ全体のガイダンスを記載する `.github/copilot-instructions.md` にも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` にも作成できます。追加した doc comment ルールのようなプロジェクト全体の標準には、リポジトリ レベルのファイルが適しています。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択してコンテキストをクリアします。
2. `src/lib/publishers.ts` をもう一度選択し、Copilot が適切なファイルに注目するようにします。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案ファイルの先頭に、次のようなコメント ブロックがあることを確認します。

   ```typescript
   /**
    * Tailspin Toys クラウドファンディング プラットフォーム向けの publisher データ アクセス helper です。
    * データベースから publisher 情報を取得する関数を提供します。
    */
   ```

5. 提案された関数に、次のような TSDoc comment があることを確認します。

   ```typescript
   /**
    * id と名前を含むすべての publisher の一覧を返します。
    *
    * @param db - Drizzle データベース client。
    * @returns publisher object の配列に解決する Promise。
    */
   ```

Copilot に新しいプロジェクト標準を適用させ、次の演習で使うコードに反映できました。

## 指示を commit してブランチを push する

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押してターミナルを開きます。
2. 次のコマンドで指示と helper の変更を確認します。

   ```bash
   git status
   ```

3. 指示の変更と、helper の基礎コードについて Copilot が変更したファイルを stage して commit します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加の関連変更 (たとえばテスト) があれば、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリに push します。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチを push したので、バックログのドキュメント標準の issue に関連付けたプルリクエストを作成します。GitHub のツールを使って Copilot に issue を検索し、issue を閉じる PR を作成してマージしてもらいます。

> [!NOTE]
> Copilot に GitHub 上の操作を依頼する最初の演習です。テンプレートには GitHub のツールがあらかじめ設定されています。Copilot が初めて使うとき、VS Code で GitHub へのサインインが求められる場合があります。案内に従って認証してください。接続の仕組み (Model Context Protocol) は後の演習で学びます。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、agent picker で **Agent** が選択されていることを確認します。
3. instruction file の更新に関する issue を検索し、現在のブランチから PR を作成するよう Copilot に依頼します。指示の更新と、フィルタリング作業の準備として追加した publishers helper の両方を説明に含めます。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が issue を探して PR を作成します。
5. GitHub の操作を許可するよう求められたら、コマンドを確認して、適切なものを **Allow** します。
6. PR が作成されたら、次のプロンプトでマージしてローカル ブランチを `main` に戻すよう依頼します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub 操作と shell command の実行を許可するよう求められたら、内容を確認して適切に **Allow** します。

GitHub Copilot の支援でプルリクエストを作成してマージできました。

## まとめと次のステップ

このプロジェクトで Copilot が instruction file からコンテキストを得る方法を確認し、VS Code の Copilot Chat を使って次のことを行いました。

- 既存の指示でコード生成のプロンプトを実行し、結果を確認する。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加する。
- 同じプロンプトを再実行し、提案コードが新しい標準に沿うことを確認する。
- instruction の更新と helper の基礎を `main` に commit し、次の演習で利用できるようにする。

次は [agent mode][next-lesson] で指示を活用し、Copilot にコードベース全体の機能を追加してもらいます。

## リソース

- [GitHub Copilot のカスタマイズに使う instruction file][instruction-files]
- [カスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot 向けのカスタム指示をより良く書く 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
