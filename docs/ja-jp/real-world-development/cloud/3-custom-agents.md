---
title: "演習3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[Custom agents][custom-agents-concept]を使用すると、開発ワークフローの特定タスクに合わせた専門的なAIアシスタントを作成できます。`.github/agents` にMarkdownファイルを配置し、対象作業の指示、ベストプラクティス、コーディングパターン、ドメイン知識を定義します。

## シナリオ

Tailspin Toysは、視覚能力や表示設定にかかわらず、すべての利用者が利用できるサイトを目指しています。現在のダークテーマはコントラストが不足して読みにくいというフィードバックがあります。利用者がオン・オフできるハイコントラストモードを実装します。

## アクセシビリティカスタムエージェントを確認する

1. `.github/agents/accessibility.md` を開きます。
2. 必須の `name` と `description` を含むYAML frontmatterを確認します。
3. コード生成時のアクセシビリティ責任、ベストプラクティス、コード例、一般的な落とし穴を確認します。

## Issueを作成して割り当てる

1. リポジトリで**Issues**タブを開きます。
2. タイトルを `Add high contrast mode to website` にします。
3. サイトにハイコントラストモードの切り替えを追加し、ブラウザーのlocalStorageに設定を保存するIssueを作成します。
4. **Assign to Copilot**を選択します。
5. カスタムエージェント一覧から **Accessibility agent** を選択します。
6. **Assign**を選択します。

## まとめ

カスタムエージェントを使用して、チームの専門知識と基準を再利用可能な形で提供し、特定の作業をCopilotに実行させます。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
