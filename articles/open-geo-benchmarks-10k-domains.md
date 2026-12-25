---
title: "10,344ドメインのAI検索対応度を実測：53.1%がEntity JSON-LD未設定（MIT公開データ）"
emoji: "🔎"
type: "tech"
topics: ["seo", "ai", "geo", "jsonld", "opensource"]
published: true
---

`OrnitoBot/1.0 (+https://ornitorank.me/bot)` を使い、`robots.txt` を遵守したうえで **10,344 ドメイン**の AI 検索対応度を決定論的ルール（LLM 採点なし）で実測し、CSV/JSON データセットおよび再現可能な 5 テストの GEO エンジンベンチマークを MIT ライセンスで公開しました。

- GitHub（CSV/JSON・ベンチマーク付き）：https://github.com/emirflux/open-geo-benchmarks
- 競合が AI 回答で参照される第三者ソースを調べる（無料）：https://ornitorank.me/tools/citation-hijack?utm_source=zenn_geo

## 実測サマリー（`10,344` ドメイン）

- **到達可能（HTTP `200`）**：**`4,573`** ドメイン（WAF ブロック `1,279`、`robots.txt` 拒否 `215`、到達不能/タイムアウト `4,277`）
- **Entity JSON-LD 未設定**：到達可能サイトの **`53.1%`**（`2,429 / 4,573`）。設定済みは `46.9%` のみ。
- **`/llms.txt` 公開率**：`24.1%`（未公開でも本ベンチマークの減点は `0` 点・参考項目）
- **ライブ AI 検索ボット拒否率**：`5.8%`（`OAI-SearchBot` / `PerplexityBot` / `Claude-SearchBot`）
- **学習ボット拒否率**：`12.2%`（`GPTBot` / `ClaudeBot` / `Google-Extended`）
- **OpenGraph**：`65.2%` / **`<html lang>`**：`90.1%` / **`/.well-known/ucp`**：`2.3%`

### カテゴリ別平均スコア（到達可能ドメイン）

| カテゴリ | 平均スコア |
| :--- | :---: |
| Agencies | **95.5** |
| AI Platforms | **95.2** |
| GEO Tools | **93.6** |
| Indie SaaS | **93.2** |
| B2B SaaS | **92.7** |
| E-Commerce | **92.2** |
| Global Web（一括収集） | **83.7** |

## 再現方法

```bash
git clone https://github.com/emirflux/open-geo-benchmarks
cd open-geo-benchmarks
python bench/run_geo_engine_bench.py
```

関連：[coding-agent-sdk-bench（API ドキュメント50件）](https://github.com/emirflux/coding-agent-sdk-bench) · [OrnitoRank（MIT CLI + 10ツール MCP）](https://github.com/emirflux/ornitorank)
