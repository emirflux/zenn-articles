---
title: "AI検索が自社サイトより第三者記事を約5倍引用する理由と「Citation Gap」の監査手順"
emoji: "🎯"
type: "tech"
topics: ["ai", "seo", "opensource", "python", "webdev"]
published: true
---

ChatGPT や Perplexity などの AI 検索でカテゴリ推奨を調べると、多くの場合**自社ドメインではなく、第三者の比較記事・開発者ブログ・GitHub リポジトリ・ディレクトリ**が引用されます。

公開データセット [`Albert-Weasker/awesome-geo-benchmarks`](https://github.com/Albert-Weasker/awesome-geo-benchmarks)（45 SaaS ブランド・1,256 回答・8,835 引用 URL）でも、**自社ドメインより第三者ページが約 5 倍多く引用される**傾向が確認されています（例：`dev.to` や `github.com` などの高信頼ドメインが頻出）。

## 「AI 可視性スコア」だけでは足りない理由

単なるスコア監視ダッシュボードは 2026 年時点で急速にコモディティ化しています。エンジニアやグロースチームに本当に必要なのは、次の2点です。

1. **技術的な前提（AI クローラ可読性）**：`10,344` ドメインの自社実測（HTTP `200` 到達 `4,573` 件）では、**`53.1%` が検証済みの Entity JSON-LD を欠いていました**（MIT データセット：[`open-geo-benchmarks`](https://github.com/emirflux/open-geo-benchmarks)）。
2. **外部引用ギャップ（Citation Gap / Hijack）**：競合が推奨されている第三者の比較記事・ディレクトリ・記事の「どの表・どの段落」が根拠になっているかを特定し、正確な自社データ・比較表・OSS 事例で更新依頼・寄稿を行うこと。

## 決定論的なローカル抽出で高速に監査する

ヘッドレスブラウザとクラウド LLM だけで 1,000 ページを解析すると数秒/ページ・`$5〜$20` の API コストがかかります。MIT ライセンスの CLI **`ornitorank`**（+ 任意の高速 HTML 抽出）を使えば、ローカルで決定論的に構造・スキーマ・比較表シグナルを検証できます。

```bash
pip install ornitorank

# サイトの AI 検索技術監査（robots / JSON-LD / /llms.txt）
ornito audit https://example.com

# フレームワーク別のゼロハルシネーション修正パッチ生成
ornito fix https://example.com --framework nextjs
```

### 公開インタラクティブデータ・ツール

- **ライブ Citation Hijack 監査ツール（無料）**：https://ornitorank.me/tools/citation-hijack?utm_source=zenn&utm_medium=citation_guide
- **10,344 ドメイン & GEO エンジン比較ベンチマーク（MIT）**：https://emirflux.github.io/open-geo-benchmarks/
- **API ドキュメント50件の HTTP 可読性ベンチマーク（MIT）**：https://emirflux.github.io/coding-agent-sdk-bench/
- **OrnitoRank CLI & 10ツール MCP**：https://github.com/emirflux/ornitorank
