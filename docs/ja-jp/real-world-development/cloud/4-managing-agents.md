---
title: "演習4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agentは非同期・自律的に動作しますが、割り当てたタスクを監視し、必要に応じて操作できることが重要です。GitHubのエージェントページでは、オープンなプルリクエストを持つすべてのエージェントタスクを確認し、実行内容を調査し、進行中のセッションを操作できます。

このレッスンでは、次を行います。

- エージェントページでcloud agentのタスクを監視する。
- 実行中のセッションに追加機能を依頼する。

## タスクを確認する

1. [Copilotエージェントページ](https://github.com/copilot/agents)を開きます。
2. 割り当て済みタスクの一覧と状態を確認します。
3. 実行中のタスクを選択し、リポジトリのチェックアウト、環境の作成、MCPサーバーのセットアップ、タスクの実行などを確認します。
4. 右側のプルリクエストペインで変更内容を確認します。

## セッションを操作する

ハイコントラストモードに加えてライトモードも追加してもらいます。

1. ハイコントラストモードを追加中のセッションを選択します。
2. セットアップが完了し、作業が開始されたことを確認します。
3. **Steer active session while Copilot is working** ダイアログに、次の内容を入力します。

```plaintext
While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
```

4. <kbd>Enter</kbd>を押して送信します。

Copilotはセッション中の作業に追加リクエストを組み込みます。

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
