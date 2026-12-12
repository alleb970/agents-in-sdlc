---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot cloud agent][cloud-agent]** を使うと、GitHub Copilot がクラウドで非同期に作業できます。GitHub Issue を割り当てると、cloud agent がバックグラウンドでリポジトリを調査し、変更を行い、プルリクエストを作成します。

演習では、cloud agent が従うカスタム命令を追加し、GitHub Issue を割り当てて実装させます。カスタム エージェントで作業方法を調整し、agents dashboard でセッションを監視・操作し、プルリクエストをレビューして結果を反復改善します。

## 演習

| 演習 | トピック | 説明 |
|------|----------|------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成する |
| [1. カスタム命令][ex1] | コンテキスト | cloud agent が従うカスタム命令を追加する |
| [2. Cloud Agent][ex2] | 非同期エージェント | Copilot cloud agent に Issue を割り当てる |
| [3. カスタム エージェント][ex3] | 専門エージェント | カスタム エージェントを確認して使用する |
| [4. エージェントの管理][ex4] | 監視 | エージェント セッションを監視・操作する |
| [5. 結果の反復改善][ex5] | レビュー | PR をレビューし、変更を反復改善して次のステップを選ぶ |

## 前提条件

- [ ] Copilot Student、Pro、Pro+、Business、Enterprise のいずれかが有効な GitHub アカウント
- [ ] アカウントまたは組織で Copilot cloud agent が有効になっていること

## はじめる

**[演習 0: 前提条件から開始する →][ex0]**

[cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
