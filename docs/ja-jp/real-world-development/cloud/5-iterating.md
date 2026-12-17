---
title: "演習5：GitHub Copilotの作業を反復改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

複数のタスクに対してGitHub Copilotを使用したため、生成されたコード変更を確認し、必要に応じてフィードバックを送ります。

## セキュリティとCloud agent

cloud agentは監督なしで非同期に作業するため、リポジトリへの読み取り権限と、作業ブランチへの書き込み権限に制限があります。GitHub Actionsのワークフローは実行前に人間の承認が必要です。[外部リソースへのアクセス][agent-firewall]は、MCPサーバーを含めデフォルトで制限されています。

## ドキュメントのPRを確認する

1. リポジトリで**Pull Requests**を開きます。
2. Copilotが作成したドキュメント更新のPRを開きます。
3. **Files changed**タブで、TSDocコメント、TypeScript規約、ファイルヘッダーを確認します。
4. 問題がなければ、ワークフローを承認してチェックを実行します。

Copilotに変更を依頼する場合は、PRまたはコード行のコメントで**@copilot**をタグ付けします。例として、次の変更を依頼できます。

- 各ファイルの先頭に目的を説明するコメントヘッダーを追加する。
- TypeScriptとAstroファイルにTSDocコメントを追加する。
- Astroアプリの構造を説明するREADMEを作成する。

## 関連ゲーム機能を確認する

1. 関連ゲームを表示するIssueから作成されたPRを開きます。
2. **Files changed**タブで生成されたコードを確認します。
3. 必要に応じて、表示件数やドキュメントコメントについてフィードバックします。

## アクセシビリティ機能を確認する

ハイコントラストモードとライトモードを実装したPRを確認します。トグルUI、localStorage、CSS、アクセシビリティ属性、モード切り替えのJavaScriptまたはTypeScriptを確認し、必要に応じてブラウザーでテストします。

## まとめ

Cloud agent harnessを完了しました。カスタムインストラクションを確認し、Issueを割り当て、カスタムエージェントを使用し、エージェントページでセッションを監視し、PRをレビューしてフィードバックを送る方法を確認しました。

[previous-lesson]: ../4-managing-agents/
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
