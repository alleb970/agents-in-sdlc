---
title: "レッスン 12 - GitHub Pages でサイトを公開する"
description: "GitHub Copilot app を使って Pages のワークフローを設定し、プルリクエストをレビューし、公開された Space Quiz を確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages を使って Space Quiz を公開し、誰でもアクセスできるようにします。Copilot はワークフローを準備してデプロイを案内できますが、変更をレビューし、サイトが公開されていることを確認するのは学習者の責任です。

このレッスンでは、次のことを行います。

- Copilot に GitHub Pages デプロイの設定を依頼します。
- マージする前に、ワークフローとプルリクエストをレビューします。
- デプロイを確認し、公開されたサイトを検証します。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、簡単に試せる公開方法が必要です。単一ファイルのサイトを GitHub Pages に公開すると、サーバーやランタイムを追加せずに公開 URL から利用できるようになります。

## Copilot にデプロイを準備させる

> [!WARNING]
> プルリクエストを作成するとコードがコミットおよびプッシュされる場合があります。送信前に承認設定と対象リポジトリを確認してください。**Approve all** を使用する場合は、個別の確認プロンプトが表示されない場合があります。

`space-quiz` の Copilot app セッションで、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローとプルリクエストをレビューする

1. リポジトリに README が存在しない場合にのみ README が追加されることを確認します。
2. ビルド、デプロイ手順、トリガー、権限など、プルリクエストの変更をレビューします。
3. マージされていないプルリクエストではなく、デフォルト ブランチからデプロイされることを確認します。
4. 修正を依頼し、更新された差分をレビューします。マージを承認する前に、必要なチェックがすべて成功するまで待ちます。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、レビュー済みのプルリクエストをマージし、リポジトリの Pages 設定を変更してサイトを公開することを承認します。レビューを完了し、リポジトリとプルリクエストを確認した後にのみ送信してください。承認設定によっては、別の確認プロンプトなしでこれらの操作が許可される場合があります。

レビューしたプルリクエスト番号を `<PR_NUMBER>` に置き換えてから、別のプロンプトを送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![マージされた space-quiz のプルリクエスト、Build website、Upload artifact、Deploy to Pages の手順を含む成功した GitHub Actions Deploy website 実行、公開された yourname.github.io/space-quiz/ の Space Quiz を示す 3 ステージの図。](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを確認する

1. GitHub Actions のデプロイ実行が成功するまで確認します。
2. 報告された URL を開き、Space Quiz が読み込まれることを確認します。

エージェントが Pages の有効化やマージを実行できない場合は、エージェントの指示に従ってください。デプロイが完了し公開サイトを読み込めるまで、タスクは完了したものとして扱わないでください。

## 概要と次のステップ

Space Quiz が公開され、エージェントの報告だけでなく実際にデプロイを確認しました。[レッスン 13: レビューと次のステップ][next-lesson]へ進みます。

[next-lesson]: ../13-review/
