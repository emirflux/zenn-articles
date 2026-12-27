---
title: "3つの自律AIエージェントに$500仮想ウォレットを持たせて実サイト18社を巡回させた結果"
emoji: "🛒"
type: "tech"
topics: ["ai", "aiagent", "nodejs", "rust", "opensource"]
published: true
---

従来の SEO や GEO は「AI が自社名に言及してくれたか？」を測定します。
私たちはその一歩先を検証するオープンソース CLI **AgentCart Arena（MIT、npm 依存ゼロ、Node 18+）** を公開しました。

- **GitHub (MIT):** https://github.com/emirflux/agentcart
- **オンライン Sandbox（ログイン不要）:** https://ornitorank.me/arena

## 3エージェント構成（デフォルト $0・API キー不要）

1. **Buyer Agent（購買）** — 対象ページを取得（任意で 3.2 MB の Rust 製 HTML 圧縮ツール [`slimdom`](https://github.com/emirflux/slimdom) を併用可能）。
2. **Auditor / KYA Agent（監査）** — `JSON-LD`、`Accept: text/markdown`、`/llms.txt`、`/.well-known/ucp`、A2A Agent Card を決定論的に検証。`HTTP 403/429/503` は `AGENT_BLOCKED_REVENUE` として記録。
3. **Settlement Agent（決済）** — 仮想予算内で最も信頼スコアの高い候補を選択し、`data/arena-runs.jsonl` に再現可能なトレースを保存。

## 実測結果（`2026-12-26 UTC`、`AgentCart/0.1`）

### グローバル EC（`--preset global-tech`）

| ストア | 判定 | スコア | `JSON-LD` | `/llms.txt` | `/.well-known/ucp` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`decathlon.com`** | `TRUSTED` | **90/100** | Yes | Yes | **Yes** |
| **`logitech.com`** | `TRUSTED` | **80/100** | Yes | Yes | No |
| **`target.com`** | `TRUSTED` | **80/100** | Yes | Yes | No |
| `keychron.com` | `PARTIAL` | 70/100 | No | Yes | **Yes** |
| `nike.com` | `PARTIAL` | 70/100 | Yes | No | No |
| `amazon.com` | `PARTIAL` | 50/100 | No | No | No |
| `electronics.sony.com` | `BLOCKED_HTTP_403` | **0** | — | — | — |
| `bhphotovideo.com` | `BLOCKED_HTTP_403` | **0** | — | — | — |

**`decathlon.com` と `keychron.com` がすでに本番で `/.well-known/ucp` を公開していた**一方、Sony US や B&H Photo は `AgentCart/0.1` に対して `HTTP 403` を返しました。

### SaaS / SDK 調達（`--preset saas-sdk`）

- **`clerk.com` / `resend.com`**：**95/100**（`JSON-LD` + `Accept: text/markdown` + `/llms.txt`）
- `docs.stripe.com`：75/100、`neon.tech`：75/100、`docs.kinde.com`：55/100、`docs.lemonsqueezy.com`：45/100

## クイックスタート

```bash
git clone https://github.com/emirflux/agentcart.git
cd agentcart
node bin/agentcart.mjs arena --preset global-tech --out data/arena-runs.jsonl
```

エッジケースや `UCP` / `A2A` の判定漏れがあれば、GitHub Issue / PR でぜひ教えてください！
