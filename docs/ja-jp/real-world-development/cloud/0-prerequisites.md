---
title: "演習0：前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agentの演習を始める前に、必要な環境を準備します。[template][template-repository]からTailspin Toysリポジトリを自分用に作成し、instructionファイルの編集とcloud agentの作業レビューに使用する[Codespace][codespaces]を起動します。

## ラボリポジトリをセットアップする

作成したコード用のリポジトリを用意するには、[Tailspin Toysテンプレート][tailspin-template]から自分用のコピーを作成します。

1. 新しいブラウザーウィンドウで[Tailspin Toysテンプレート][tailspin-template]を開きます。
2. **Use this template**を選択し、**Create a new repository**を選択します。

    ![テンプレートボタンを示す画面](../../../_images/ex0-use-template.png)

3. イベント主催者の指示に従うか、GitHub Copilotへのアクセス権があるOrganizationにリポジトリを作成します。
4. 作成したリポジトリパス（**organization-or-user-name/repository-name**）を記録します。

## Codespaceを作成する

1. 新しく作成したリポジトリに移動します。
2. 緑色の**Code**ボタンを選択します。
3. **Codespaces**タブで**+**を選択します。

![Codespaceを作成するボタン](../../../_images/ex0-create-codespace.png)

## まとめ

ラボリポジトリのコピーとcodespaceを作成しました。次は[演習1：カスタムインストラクション][next-lesson]で、cloud agentが参照するプロジェクト固有の指示を追加します。

[codespaces]: https://github.com/features/codespaces
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[next-lesson]: ../1-custom-instructions/
