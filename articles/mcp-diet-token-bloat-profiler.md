---
title: "MCPサーバーの隠れトークン消費を可視化・削減する「mcp-diet」と8ボット同時確認ツール"
emoji: "🥗"
type: "tech"
topics: ["mcp", "claude", "cursor", "ai", "opensource"]
published: true
---

Claude Code や Cursor に複数の MCP サーバーを接続すると、**最初のプロンプトを打つ前から** 冗長なツール説明文で数千トークンが消費されています。

## 1. [`mcp-diet`](https://github.com/emirflux/mcp-diet)（MIT・依存ゼロ）

- **ブラウザ版（データ送信なし）：** https://ornitorank.me/mcp-diet

```bash
git clone https://github.com/emirflux/mcp-diet.git
cd mcp-diet
node bin/mcp-diet.mjs scan --demo
node bin/mcp-diet.mjs diet examples/sample-mcp-tools.json --out slim-tools.json
```

同梱の 12 ツールサンプルでは、スキーマの必須キーを保持したまま **`2,218 → 1,716` トークン（`-22.6%`）** に圧縮できます。

## 2. Live AI Bot Matrix

`robots.txt` と実際の Edge 応答（`200` / `403` / Challenge）の矛盾を 8 クライアントで同時検出します：

**https://ornitorank.me/bot-matrix**
