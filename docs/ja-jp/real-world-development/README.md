---
title: "実世界のソフトウェア開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオ、完全なアプリケーション、共有されたバックログを使用して、ソフトウェア開発ライフサイクル全体でGitHub Copilotを体験します。変更の計画、コードの作成、動作のテスト、プルリクエストのレビュー、エージェントを使った作業管理を反復的に行います。

## シナリオ

Tailspin Toysはボードゲームのクラウドファンデーションを提供する架空の企業です。受講者はこの企業の新しい開発者として、フィルターやページネーションなどの機能追加に加えて、アクセシビリティやコーディング規約の改善も含む、GitHub Issueで管理されたチームのバックログから作業を選びます。

## 環境を選択する

GitHub Copilotは、作業環境に応じて利用できます。使用する環境に合わせてワークショップを選択してください。各ワークショップは独自のセットアップで始まり、共有されたTailspin Toysのシナリオを使用します。

### [GitHub Copilot CLI][cli]

ターミナルでエージェント型アシスタントを使用します。PlanモードとAutopilotモード、指示、スキル、カスタムエージェント、Playwright MCP、Agent Merge、実用的なスラッシュコマンドを使用します。

### [GitHub Copilot app][app]

並行エージェントセッションの実行、セッションモードの切り替え、キャンバスでのコラボレーション、GitHub Issueとプルリクエストの管理を行います。

### [GitHub Copilot cloud agent][cloud]

GitHub Issueを非同期エージェントに割り当て、作業を案内し、進捗を監視し、エージェントが作成するプルリクエストを確認します。

### [Visual Studio Code][vscode]

Visual Studio CodeとGitHub CodespacesでGitHub Copilotを使用します。エディターを離れることなく、Copilot Chatのエージェントモード、MCPサーバー、カスタムエージェントを使用します。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
