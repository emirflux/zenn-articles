---
title: "GitHub Actions で API ドキュメントの Agent 可読性を自動検査する（Marketplace v1.0.0）"
emoji: "⚙️"
type: "tech"
topics: ["githubactions", "ci", "ai", "devtools", "opensource"]
published: true
---

API や SDK のドキュメント変更を PR でマージしたあと、知らないうちに `/llms.txt` がリンク切れになったり、`Accept: text/markdown` 応答が壊れたりするケースがあります。

そこで、**GitHub Marketplace** にゼロ依存の再利用可能 Action **`Agent Docs Readability CI Gate (v1.0.0)`** を公開しました（MIT ライセンス）。

- GitHub Marketplace：https://github.com/marketplace/actions/agent-docs-readability-ci-gate
- リポジトリ & 50件ベンチマークデータ：https://github.com/emirflux/coding-agent-sdk-bench
- 50件の個別監査ディレクトリ（81ページ）：https://ornitorank.me/sdk?utm_source=zenn&utm_medium=gh_action_guide

## ワークフローへの追加例

```yaml
name: Agent Docs Check

on:
  pull_request:
    paths: ["docs/**"]
  schedule:
    - cron: "0 9 * * 1"

jobs:
  readability:
    runs-on: ubuntu-latest
    steps:
      - uses: emirflux/coding-agent-sdk-bench@v1.0.0
        with:
          docs-url: https://docs.yourcompany.com
          min-score: "80"
          fail-on-waf: "true"
          fail-on-js-shell: "true"
```

## チェック内容（決定論的 HTTP シグナル）

- **WAF 遮断検知**：`OrnitoBot/1.0` への `403`/`429`/`503` チャレンジ応答を検出
- **JS シェル検知**：JavaScript なし生 HTML の可視単語数が `40` 未満を警告
- **`Accept: text/markdown` 交渉**：Markdown 応答とトークン削減率の推定
- **`/llms.txt` リンク検証**：最大 8 件をサンプリング。なお **POST 前提 MCP エンドポイントの `HTTP 405` は誤判定を避けるため減点対象外（`0` 点減点）** としています。

結果は GitHub Step Summary に Markdown 表で出力されます。
