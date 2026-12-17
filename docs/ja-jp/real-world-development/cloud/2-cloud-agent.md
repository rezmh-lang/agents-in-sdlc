---
title: "演習2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン：カスタムインストラクション][previous-lesson]

GitHub Copilotのcloud agentは、コード更新や機能追加などのタスクを自律的に実行できます。完了後、開発者がレビューするドラフトプルリクエストを作成するため、反復的な作業を任せて、より重要な作業に集中できます。

この演習では、次の内容を確認します。

- コード生成用の環境をカスタマイズする方法
- 操作を安全に実行する方法
- Issueのスコープを明確にする重要性
- IssueをCopilotに割り当てる方法

## シナリオ

Tailspin Toysでは、技術的負債の解消とゲーム発見機能の改善を検討しています。最初のタスクは、エクスポートされた関数にTSDocコメントを追加することです。もう一つのタスクは、ゲーム詳細ページに同じカテゴリの関連ゲームを表示することです。

## Cloud agentを利用する

[GitHub Copilot cloud agent][cloud-agent-overview]はバックグラウンドで作業し、ドラフトプルリクエストを作成し、セッションを開始します。[GitHub IssueをCopilotに割り当てる][assign-issue]と、進捗を確認でき、レビューが必要になるとプルリクエストで通知されます。

作業を依頼する前に、リポジトリのinstructionファイルを確認します。

- `.github/copilot-instructions.md`
- `.github/instructions/unit-tests.instructions.md`

## Issueを作成して割り当てる

1. リポジトリで**Issues**タブを開きます。
2. **New issue**を選択し、**Blank issue**を作成します。
3. タイトルを `Code lacks documentation` にします。
4. 説明には、TSDocコメントと既存コードの更新を依頼する内容を記述します。
5. **Create**を選択します。
6. 右側で**Assign to Copilot**を選択し、Issueを割り当てます。
7. セッションを監視し、cloud agentが作成するプルリクエストを確認します。

## 関連ゲームを追加する

同様に、ゲーム詳細ページに関連ゲームを表示するIssueを作成し、Copilotに割り当てます。

このIssueには、次の要件を含めます。

- 指定されたゲームと同じカテゴリの他のゲームを返すヘルパーを `src/lib/` に追加する。
- ヘルパーを使用する **Related games** セクションをゲーム詳細ページに表示する。
- 関連ゲームがない場合を処理する。
- 新しいヘルパーの単体テストを作成する。
- PR作成前にすべてのテストを通過させる。

## まとめ

Cloud agentは、技術的負債や機能開発などのタスクを非同期で実行できます。実行中は他の作業に集中し、完了後に提出された作業をレビューできます。

[previous-lesson]: ../1-custom-instructions/
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
