---
title: "レッスン 12 - GitHub Pagesでサイトを公開する"
description: "GitHub Copilot appを使用してPagesワークフローを設定し、プルリクエストを確認して、公開されたSpace Quizを検証します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pagesを使ってSpace Quizを公開します。Copilotはワークフローの準備とデプロイ手順の案内を支援できますが、変更内容の確認とサイトが公開されていることの検証は受講者の責任です。

このレッスンでは、次の作業を行います。

- CopilotにGitHub Pagesのデプロイ設定を依頼します。
- ワークフローとプルリクエストをマージ前に確認します。
- デプロイ状況を確認し、公開されたサイトを検証します。

## シナリオ

Space QuizはすでにGitHubリポジトリにありますが、利用者が簡単に試せる公開方法が必要です。GitHub Pagesで単一ファイルのサイトを公開すると、サーバーやランタイムの依存関係を追加せずに、公開URLからアクセスできます。

## Copilotにデプロイの準備を依頼する

> [!WARNING]
> プルリクエストを作成すると、コードのコミットとプッシュが行われる場合があります。このプロンプトを送信する前に、承認設定と対象リポジトリを確認してください。**Approve all** を使用している場合、個別の確認プロンプトは表示されません。

Copilot appで `space-quiz` セッションを開き、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローとプルリクエストを確認する

1. リポジトリにREADMEがない場合だけREADMEが追加されていることを確認します。
2. ワークフローのビルドおよびデプロイ手順、トリガー、権限など、プルリクエストの変更を確認します。
3. ワークフローがマージされていないプルリクエストではなく、デフォルトブランチからデプロイすることを確認します。
4. 修正を依頼し、更新された差分を確認します。マージを承認する前に、必要なプルリクエストチェックがすべて通過するまで待ちます。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトを送信すると、エージェントにプルリクエストのマージ、リポジトリのPages設定変更、サイトの公開を承認します。確認済みのレビューとリポジトリ、プルリクエストを再確認してから送信してください。承認設定によっては、追加の確認なくこれらの操作が許可される場合があります。

確認したプルリクエストの番号で `<PR_NUMBER>` を置き換え、次のプロンプトを別途送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![マージされたspace-quizのプルリクエスト、Build website、Upload artifact、Deploy to Pagesを含むGitHub Actionsのデプロイ実行、およびyourname.github.io/space-quiz/で公開されるSpace Quizを示す3段階の図](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを検証する

1. GitHub Actionsのデプロイ実行を完了まで確認します。
2. 報告されたURLを開き、Space Quizが読み込まれることを確認します。

エージェントがPagesの有効化やマージを実行できない場合は、指示された手順に従ってください。デプロイが完了し公開サイトが読み込まれるまで、作業完了とはみなさないでください。

## まとめと次のステップ

Space Quizを公開し、エージェントの報告だけでなく実際のデプロイを検証できました。[レッスン13：確認と次のステップ][next-lesson]に進んでください。

[next-lesson]: ../13-review/
