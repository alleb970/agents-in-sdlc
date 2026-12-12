---
slug: ja-jp/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Copilot CLI のモード、カスタマイズ、MCP ツール、プルリクエストの自動化を学びながら、Tailspin Toys に 2 つの変更を実装、検証、提供します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)** は、ターミナルで GitHub Copilot をエージェント型のコーディング アシスタントとして利用できるようにします。コードベースを探索し、コードを生成し、コマンドを実行し、外部ツールに接続できます。すべてコマンド ラインから行えるため、グラフィカル エディターに切り替えずに作業の流れを保てます。

このワークショップでは、1つの継続的な Tailspin Toys ワークフローを通して Copilot CLI を使います。プロジェクトを準備し、星評価を追加し、フィルター機能を計画・実装し、カスタム命令とスキルで Copilot を案内し、Playwright MCP と QA エージェントで検証し、プルリクエストをレビューしてマージします。最後に、スラッシュ コマンドや任意の cloud delegation を確認します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと codespace を作成する |
| [1. Copilot CLI のインストール][ex1] | インストール | Copilot CLI をインストールして認証する |
| [2. 星評価を追加する][ex2] | 最初の変更 | カードに既存の評価と未評価状態を表示し、最初の PR をマージする |
| [3. エージェント モード][ex3] | エージェント モード | Issue から機能を計画し、Autopilot で構築し、Interactive でレビューする |
| [4. カスタム命令で案内する][ex4] | コンテキスト | 命令を確認して更新し、フィルター作業に適用する |
| [5. 品質チェック スキル][ex5] | 繰り返しチェック | 既存スキルを確認し、レポート形式を変更して実行する |
| [6. Playwright MCP で検証する][ex6] | ブラウザー確認 | CLI の MCP を設定し、フィルター動作を確認する |
| [7. QA エージェントを作成する][ex7] | 要件とカバレッジ | 専門エージェントを作成して最終証拠を確認する |
| [8. 機能 PR を作成してマージする][ex8] | レビューとマージ | 完全な変更をレビューし、PR を作成して Agent Merge を使う |
| [9. スラッシュ コマンド][ex9] | CLI 機能 | コンテキスト、モデル、共有、任意の cloud delegation を確認する |
| [10. 振り返りと次のステップ][ex10] | 概要 | ワークフロー、再利用可能なカスタマイズ、リソースを振り返る |
| [オプション: Foundry を組み込む][foundry] | ホスト型エージェント | モデルを準備し、カタログに基づいた Backer Concierge を構築してデプロイし、Web サイトに接続する |

## 前提条件

このワークショップに参加する前に、次を準備してください。

- [ ] **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかの有効なプランがある GitHub アカウント
- [ ] リポジトリと Codespace を作成する権限
- [ ] ターミナル / コマンド ライン操作の基本的な知識
- [ ] インストール済みで設定済みの Git

> [!TIP]
> 有料プランがありませんか。認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用する agent、MCP、code review、Copilot CLI の機能が含まれているため、すべての harness を完了できます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合は、管理者が Copilot CLI を有効にしていることを確認してください。

## はじめる

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
