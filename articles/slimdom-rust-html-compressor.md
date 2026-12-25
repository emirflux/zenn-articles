---
title: "ブラウザ不要・3.2 MBのRust製HTML圧縮CLI＆MCP「slimdom」"
emoji: "🦀"
type: "tech"
topics: ["rust", "mcp", "cli", "ai", "html"]
published: true
---

AI エージェントに Web ページや EC 商品ページをそのまま渡すと、ナビゲーションやスクリプト、SVG に大量のトークンが消費されます。一方で Playwright や Headless Chrome を毎回起動すると、メモリも起動時間も重くなります。

そこで、**ブラウザゼロ・単一バイナリ 3.2 MB** で HTML を **約 1 ms/ページ**・**89.5%〜97.2%** 圧縮してエージェント向け構造化データに変換する Rust 製 CLI & stdio MCP サーバー **`slimdom`** を公開しました（MIT ライセンス）。

- GitHub：https://github.com/emirflux/slimdom

## 主な特徴

- **ゼロブラウザ依存**：Chromium/Node ランタイム不要で高速に動作
- **実測圧縮率 89.5%〜97.2%**：商品価格・バリアント・クリック可能な操作マップを抽出
- **MCP ネイティブ対応**：`stdio` 経由で Claude Code・Cursor などの MCP クライアントに直接接続可能（`diet_html` / `diet_url`）
- **再現可能な統合テスト付き**：`cargo test` でサンプル fixture を検証可能

## 使い方

```bash
cargo install --git https://github.com/emirflux/slimdom

# 単一 URL を圧縮抽出
slimdom parse https://books.toscrape.com/ --stats

# stdio MCP サーバーとして起動
slimdom mcp
```

関連ツール：[OrnitoRank（MIT GEO/SEO CLI & 10-tool MCP）](https://github.com/emirflux/ornitorank) · [Coding-Agent SDK Bench](https://github.com/emirflux/coding-agent-sdk-bench)
