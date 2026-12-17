---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[**GitHub Copilot cloud agent**](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)を使うと、GitHub Copilotがクラウドで非同期に作業できます。GitHubで作業を割り当てると、cloud agentがバックグラウンドでリポジトリを調査し、変更を行い、プルリクエストを作成します。受講者はその間、他の作業を進められます。

演習では、cloud agentが従うカスタムインストラクションを追加し、GitHub Issueを割り当てて実装を依頼します。カスタムエージェントで作業方法を調整し、エージェントダッシュボードでセッションを監視・操作し、プルリクエストを確認して結果を反復改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリとcodespaceを作成します |
| [1. カスタムインストラクション][ex1] | コンテキスト | cloud agentが従うカスタムインストラクションを追加します |
| [2. Cloud agent][ex2] | 非同期エージェント | Copilot cloud agentにIssueを割り当てます |
| [3. カスタムエージェント][ex3] | 専門エージェント | カスタムエージェントを確認して使用します |
| [4. エージェントの管理][ex4] | 監視 | エージェントセッションを監視して操作します |
| [5. 繰り返し改善][ex5] | レビュー | PRを確認し、Copilotの作業を反復改善して次のステップを選択します |

## 前提条件

受講前に、次を確認してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、またはEnterprise** プランを含むGitHubアカウント
- [ ] アカウントまたはOrganizationでCopilot cloud agentが有効になっていること

> [!TIP]
> 有料プランをお持ちでない場合は、GitHub Educationの確認済み学生として無料で利用できる場合があります。[GitHub Education][callout-student-plan-education]の **Copilot Student** プランには、このワークショップで使用するエージェント、MCP、コードレビュー、Copilot CLIの機能が含まれます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Cloud agentは **Copilot Student、Pro、Pro+、Business、Enterprise** で利用できます。Copilot Freeを除きます。Copilot BusinessまたはEnterpriseでは、管理者がOrganizationで有効化する必要があります。

> [!NOTE]
> このワークショップではMCPを扱いません。MCPサーバーの使用方法については、[CLIワークショップ](../cli/)または[VS Codeワークショップ](../vscode/)を参照してください。

## はじめに

**[演習0：前提条件から開始する →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
