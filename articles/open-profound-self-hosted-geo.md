---
title: "Profound・Otterly代替のセルフホストCLI「open-profound」とAI対応テンプレート集を公開（MIT）"
emoji: "🧰"
type: "tech"
topics: ["ai", "opensource", "nextjs", "rust", "docker"]
published: true
---

AI 検索・エージェント対応の分野で、開発者が実際に **セルフホスト・コピペ・ローカル利用** できる 3 つの MIT オープンソースリポジトリを公開しました。

## 1. [`open-profound`](https://github.com/emirflux/open-profound)

Profound / Otterly.ai / Peec AI / AthenaHQ のオープンソース代替。npm 依存ゼロ（Node 18+）、Docker Compose 対応：

```bash
git clone https://github.com/emirflux/open-profound.git
cd open-profound
node bin/open-profound.mjs serve
# または: docker compose up --build
```

- 履歴を `./data/runs.jsonl` にローカル保存
- OpenAI / OpenRouter / Perplexity / Ollama 対応（`--provider demo` あり）
- `robots.txt` と Edge の矛盾検知、`Accept: text/markdown`、`JSON-LD`、`/llms.txt`、`/.well-known/ucp`、`A2A` を決定論的にチェック

## 2. [`agent-ready-templates`](https://github.com/emirflux/agent-ready-templates)

Next.js App Router、Cloudflare Workers/WAF、Shopify Liquid、Express、FastAPI 向けの即コピペできる **14 テンプレート**（CI 検証済み）。

## 3. [`slimdom`](https://github.com/emirflux/slimdom)

Claude Code・Cursor・Computer-Use 向けの **3.20 MB Rust 製 HTML 圧縮リーダー & MCP サーバー**（ブラウザ不要・約 1 ms・**89.5%–97.2%** トークン削減）。

ブラウザで 2 サイトをライブ比較：**https://ornitorank.me/arena**
