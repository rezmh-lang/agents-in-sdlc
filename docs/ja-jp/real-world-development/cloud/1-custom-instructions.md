---
title: "演習1 - カスタムインストラクション（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン：前提条件][previous-lesson] · [次のレッスン：Copilot cloud agent →][next-lesson]

生成AIで作業する際は、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合や、Copilotが参照すべき背景情報がある場合は、それを利用可能な形で提供します。[Instructionファイル][instruction-files]を使用すると、Copilotが何をするかだけでなく、どのように行うかも理解できます。

この演習では、次の作業を行います。

- リポジトリのカスタムインストラクションとパス別instructionファイルから、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準がCopilotに届く仕組みを確認する。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加する。

## Tailspin Toysのガイドライン

Tailspin Toysには、開発手法に関する次のガイドラインがあります。

- データ層では常に単体テストを作成する。
- UIはダークモードを基本とし、モダンなデザインにする。
- TSDocコメントとしてコードにドキュメントを追加する。
- 各ファイルの先頭に、ファイルの目的を説明するコメントブロックを追加する。

カスタムインストラクションは、Copilotにコーディングスタイルや要件のコンテキストを提供する機能です。

- `.github/copilot-instructions.md`：リポジトリ全体のリクエストに毎回送信される単一のファイルです。
- `.github/instructions/*.instructions.md`：特定のタスクやファイル形式に適用するファイルです。

> [!TIP]
> プロジェクト固有のガイドラインは `copilot-instructions.md` に、ファイル形式やタスク固有の指示は `*.instructions.md` に記載します。

## カスタムインストラクションを追加する

1. `.github/copilot-instructions.md` を開きます。
2. **Code formatting requirements** セクションを見つけます。
3. ファイルヘッダーとTSDocコメントを要求する次の行を既存の標準の直下に追加します。

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

4. `copilot-instructions.md` を保存します。

## コミット、プッシュ、マージ

cloud agentが変更を参照できるよう、指示ファイルを `main` ブランチに反映します。

```bash
git checkout -b custom-instructions-cloud
git add .github/copilot-instructions.md
git commit -m "Add doc comment and file-header standards to copilot instructions"
git push -u origin custom-instructions-cloud
```

GitHubでプルリクエストを作成し、`main` にマージします。

## まとめ

instructionファイルからCopilotがコンテキストを取得する仕組みを確認し、リポジトリ全体のドキュメント標準を追加しました。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
