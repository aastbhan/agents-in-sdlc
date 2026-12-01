---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

継続する Tailspin Toys のワークフロー全体で GitHub Copilot CLI を使いました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールし、プロジェクトを確認して、登録済みのフィルタリング issue を見つける。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージする。
- フィルタリング issue から始め、Plan モードで方針を決め、Autopilot モードで実装し、Interactive モードでレビューする。
- カスタム指示でエージェントを導き、既存の `quality-checks` スキルをカスタマイズして、ユニットテスト、lint、型チェックを実行する。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルタリングを確認する。
- 品質保証 (QA) カスタム エージェントを作成して選択し、要件、テスト範囲、スキルの結果、ブラウザーでの確認結果を評価する。
- フィルタリングの変更全体をレビューし、フィルタリング PR に Agent Merge を許可する。
- コンテキスト、モデル、共有、cloud agent への任意の委任に使うスラッシュ コマンドを確認する。

## リリースしたもの

このワークショップでは、更新済みの `main` から作成した各ブランチで 2 つの PR を進めました。

1. **星評価:** ゲーム カードに既存の `starRating` と未評価状態を明示して表示します。
2. **フィルタリングと品質ワークフロー:** フィルタリングを実装し、指示を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルを作成して関連テストを追加します。

フィルタリングを計画してから PR を作成するまで、同じ会話とブランチを使いました。作業を続けながら各ツールを試せるよう、一連の作業を 1 つの PR にまとめました。

## さまざまな検証方法

自動テスト、自分で行うブラウザー確認、MCP を通じた Copilot のブラウザー操作など、複数の方法でコードを確認しました。`quality-checks` スキルでユニットテスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA エージェントは PR の前に、要件とテスト範囲のレビューをこれらの結果と照らし合わせました。

追加するテストは、実際に不足している部分を補うものにします。QA の実行時に新しいテストが不要な場合もあります。マージを許可する前にコードと検証結果をレビューし、変更後は影響する検証結果を更新してください。

## ベスト プラクティス

Copilot に与えるコンテキストとツールが、作業の質に影響します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを設定しました。これらのカスタマイズは会話をまたいで再利用し、チームのニーズに合わせて調整できます。指示は標準を定め、スキルは繰り返し可能なタスクを説明し、カスタム エージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合った **モードとモデル** を選びます。実装前に方針を考えるには **Plan**、範囲を絞った変更を対話しながら進めるには **Interactive**、範囲が明確なタスクには **Autopilot** を使います。定型的な編集には高速なモデルを、複雑な作業にはより高性能なモデルを選びます。

環境と同じくらいコンテキストも重要です。何を、なぜ、どのように作りたいかを明確に伝えることで、出力は大きく変わります。

## さらに試す

基本的なワークフローを学びました。Copilot CLI には、さらに便利な機能があります。

- `/review` で code review agent に変更を分析してもらう。
- `/rubber-duck` で問題を相談し、別の視点を得る。
- `/fleet` で独立したサブタスクを並行して調整する。
- `/worktree` で別のタスクを分離する。
- `/delegate` でタスクを Copilot cloud agent に送る。

## 次のステップ

どのツールでも、上達する最善の方法は使い続けることです。本番コード、趣味のコード、何年も考えていたけれどまだ作っていない小さなアプリなど、さまざまな場面で活用してください。学びをチームと共有し、チームからも学びましょう。そして、ドキュメントを確認してください。

ターミナルから Tailspin Toys をさらに拡張したい場合は、オプションの[Foundry Backer Concierge シリーズ][foundry]に進んでください。別の環境と比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
