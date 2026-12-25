---
title: "APIドキュメント50件のAgent可読性HTTPシグナルを実測（HTTP 405の誤判定も修正）"
emoji: "📊"
type: "tech"
topics: ["ai", "mcp", "devtools", "llms", "opensource"]
published: true
---

Claude Code・Cursor・Codex などのコーディングエージェントは、ライブラリ選定や実装時に HTTP 経由で API ドキュメントを取得します。そこで、Auth・Database・Payments・Email・AI Infra の5カテゴリ・**50件の公式ドキュメント**を対象に、再現可能な MIT ライセンスの HTTP シグナル検証ベンチマークを作成しました。

- リポジトリ（CSV/JSON・検証ログ付き）：https://github.com/emirflux/coding-agent-sdk-bench
- 自分のドキュメントを無料でチェック：https://ornitorank.me/tools/agent-docs-qa?utm_source=zenn&utm_medium=article

> **前提（スコープの明示）**  
> 本検証は `OrnitoBot/1.0 (+https://ornitorank.me/bot)` による**決定論的な HTTP シグナル計測**（`2026-12-25 UTC`）であり、Claude Code や Cursor を実際にタスク実行させた評価ではありません。また、`403` 応答は未知のクローラに対する WAF 設定を示すのみで、OpenAI/Anthropic 公式 IP のブロックを証明するものではありません。

## 公開前に防げた重大なミス：`HTTP 405` ≠ リンク切れ

初回実行では、`/llms.txt` 内のリンク検証で「49件中8件にリンク切れがある」と判定していました。公開前に全エラーの生 URL・ステータスコードをログ化したところ、次の事実が判明しました。

- うち **6件（Clerk・Auth0・Better Auth・Resend・Twilio・OpenRouter、計8 URL）** は `GET` に対して **`HTTP 405 Method Not Allowed`** を返していました。
- いずれも `https://mcp.clerk.com/mcp` のような **POST 前提の Streamable HTTP MCP エンドポイント**であり、リンク切れではありません。

そのため最新版では `HTTP 405` を減点対象から除外（`0` 点減点）し、[`data/verification-evidence.md`](https://github.com/emirflux/coding-agent-sdk-bench/blob/main/data/verification-evidence.md) に透明性を保ったまま別表で記録しています。

## 実測サマリー（`2026-12-25 UTC`）

- **49 / 50 が HTTP `200` 到達可能**（トランスポートエラー `0` 件）
- **1 / 50（`Algolia`）**：`OrnitoBot/1.0` に `HTTP 403`（Cloudflare チャレンジ）を返却
- **1 / 49（`Convex`、74/100）**：JS なし生 HTML の可視単語数がわずか `3` 語（`JS_SHELL_RISK`）
- **11 / 49（`22.4%`）**：`Accept: text/markdown` 非対応（Supabase、Appwrite、Prisma、PostHog、PayPal、Square、Adyen、Chargebee、Kinde、Descope、Lemon Squeezy）
- **3 / 49（`6.1%`）**：`/llms.txt` 最大8件サンプリング内に `405` 以外のエラー
  - `CockroachDB`：2× `404`（`/download/`、`/pricing.json`）
  - `Polar`：1× `404`（`/docs/package.json`）
  - `Square`：1× `503`（`/docs/build-basics/common-api-patterns/idempotency`）
- **18 / 49** が HTTP ヒューリスティック評価で **100/100**（平均 `94.4` 点）

### カテゴリ別平均スコア

| カテゴリ | 到達数 | 平均スコア | `text/markdown` 対応率 |
| :--- | :---: | :---: | :---: |
| Scraping & AI Infra | 9/10（1 WAF） | **98.0** | 88.9% |
| Email & Notifications | 10/10 | **97.6** | **100.0%** |
| Auth | 10/10 | **95.2** | 80.0% |
| Database & Backend | 10/10 | **91.6** | 70.0% |
| Payments & Billing | 10/10 | **89.8** | **50.0%** |

## 手元で再現する

```bash
pip install ornitorank httpx
python bench/run_sdk_docs_bench.py
python scripts/generate_charts.py
```

詳しい計算式と制限事項は [`METHODOLOGY.md`](https://github.com/emirflux/coding-agent-sdk-bench/blob/main/METHODOLOGY.md) をご覧ください。追加したい SDK や修正 PR も歓迎しています。
