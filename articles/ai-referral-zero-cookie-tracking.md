---
title: "Cookie ゼロで ChatGPT / Perplexity / Claude 流入と AI クローラを計測する方法（Next.js Edge & Cloudflare Workers）"
emoji: "📈"
type: "tech"
topics: ["nextjs", "cloudflare", "ai", "analytics", "opensource"]
published: true
---

GA4 や標準のアナリティクスでは、ChatGPT・Perplexity・Claude などからの流入が `Direct` や曖昧な `Referral` に埋もれがちです。さらに、WAF（Cloudflare Bot Fight Mode 等）が `OAI-SearchBot` や `PerplexityBot` を `HTTP 403` で静かに遮断していても気づきにくいのが課題です。

本記事では **Cookie ゼロ・IP 保存ゼロ** のまま、Next.js Edge Middleware や Cloudflare Worker で **AI 検索ボットアクセス** と **人間ユーザーの AI リファラ流入** を切り分ける実装パターンを紹介します。

- ライブで検証・スニペット生成：https://ornitorank.me/tools/ai-traffic-tracker?utm_source=zenn&utm_medium=pillar3
- MIT CLI & 10ツール MCP：https://github.com/emirflux/ornitorank

## 1. 検索ボットと学習ボットを分離する

まず `User-Agent` を以下の2系統に分けて計測するのがポイントです。

- **ライブ検索ボット（許可推奨）**：`OAI-SearchBot`、`PerplexityBot`、`Claude-SearchBot`
- **モデル学習ボット（方針に応じて制御）**：`GPTBot`、`ClaudeBot`、`Google-Extended`

WAF や `robots.txt` で両方をまとめて遮断すると、AI 検索の引用対象そのものから外れてしまいます。

## 2. 人間ユーザーの AI リファラ判定（Cookie ゼロ）

```ts
const AI_REFERRERS: Array<[RegExp, string]> = [
  [/(^|\.)chatgpt\.com$/i, "ChatGPT"],
  [/(^|\.)chat\.openai\.com$/i, "ChatGPT"],
  [/(^|\.)perplexity\.ai$/i, "Perplexity"],
  [/(^|\.)claude\.ai$/i, "Claude"],
  [/(^|\.)gemini\.google\.com$/i, "Gemini"],
  [/(^|\.)copilot\.microsoft\.com$/i, "Copilot"],
];

export function detectAiReferrer(referer: string | null): string | null {
  if (!referer) return null;
  try {
    const host = new URL(referer).hostname;
    const hit = AI_REFERRERS.find(([re]) => re.test(host));
    return hit ? hit[1] : null;
  } catch {
    return null;
  }
}
```

## 3. CLI でワンライナー検証

```bash
pip install ornitorank
ornito telemetry referral "https://chatgpt.com/?q=best+open+source+geo+tool"
# ChatGPT (vendor=OpenAI, via=referer, ai_ref=True)
```

これにより、個人情報を保持せずに「どの AI エンジンから、どのランディングページに着地したか」を正確に記録できます。

### 3本柱シリーズ（READ · RECOMMEND · PROVE）

- **READ**：[APIドキュメント50件のAgent可読性HTTPシグナル実測](https://emirflux.github.io/coding-agent-sdk-bench/)
- **RECOMMEND**：[AI検索が自社より第三者記事を約5倍引用する理由と Citation Gap 監査](https://ornitorank.me/tools/citation-hijack?utm_source=zenn&utm_medium=pillar3)
- **PROVE**：[Cookie ゼロ AI リファラ計測ツール](https://ornitorank.me/tools/ai-traffic-tracker?utm_source=zenn&utm_medium=pillar3)
