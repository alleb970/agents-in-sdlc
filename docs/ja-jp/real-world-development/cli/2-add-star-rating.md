---
title: "レッスン 2 - 星評価を追加する"
description: "Copilot CLI を使ってゲームカードを小さく変更し、転送されたブラウザーで確認して、最初のプルリクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI をインストールして会話を試したので、プロジェクトへの最初の変更を行います。変更は小さく保ちます。ゲームには既に星評価データがありますが、ホームページのゲームカードには表示されていません。エージェントに表示を依頼し、変更をレビューして最初のプルリクエストとしてマージします。

## シナリオ

各ゲームには星評価があり、ゲーム詳細ページでは既に表示されています。一方、ホームページのカードにはタイトル、カテゴリ、発行元、説明のみが表示されています。ウォームアップとして、エージェントに既存の評価を各カードへ表示させます。

## 会話を開始して変更を依頼する

1. Codespace を開きます。
2. ターミナルを開きます。
3. Copilot を起動するには次を実行します。

   ```bash
   copilot --yolo
   ```

4. `/new` を実行し、<kbd>Enter</kbd> キーを押して新しいセッションを開始します。
5. 次のプロンプトで変更を依頼します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

## 差分をレビューする

小さな変更でも、AI が生成した変更はすべてマージ前にレビューします。

1. `/diff` を実行し、変更されたファイルをすべて確認します。
2. 評価がある場合は数値が表示され、`starRating` が `null` の場合は `No rating yet` が表示されることを確認します。
3. 両方の状態をテストでカバーしていることを確認します。
4. 実行されたチェックの結果を確認し、失敗があれば修正を依頼します。

> [!NOTE]
> Copilot を含む生成 AI は確率的なツールであるため、実装は毎回少し異なる場合があります。特定の実装ではなく動作をレビューしてください。

## 変更を確認する

1. Copilot にアプリを起動してもらいます。

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces がポート `4321` を利用可能と通知したら、**Open in Browser** を選択します。
3. ゲームカードに 5 点満点の評価が表示されることを確認します。

## 最初のプルリクエストを作成してマージする

1. レビュー済みの変更をコミットするよう Copilot に依頼します。
2. `/pr create` を実行します。
3. 表示された PR URL を開き、変更ファイルとチェックを確認します。
4. **Merge pull request** を選択し、マージを確認します。
5. `/exit` で Copilot CLI を終了し、ローカルの `main` を更新します。

## 概要と次のステップ

Copilot CLI を使って最初の変更を公開し、ブラウザーで確認してプルリクエストをマージしました。次は[フィルター Issue を起点に Plan モードと Autopilot モードを使う][next-lesson]演習へ進みます。

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
