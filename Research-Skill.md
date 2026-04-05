# Research Skill (調査スキル)

## 概要

`.claude/skills/research/SKILL.md` に定義されたClaude Codeスキルが、調査の全パイプラインを制御します。

## 実行フロー

```
Phase 0: モード判定
  ├── mode:'update' → 既存データを読み込み、修正・追記対象を特定
  ├── mode:'translate' → sourceSlugのデータを読み込み、翻訳パイプラインへ
  └── mode:'new'（デフォルト） → 通常の新規調査フローへ
          │
Phase 1: テーマ解析
  ├── テーマからURL安全なslugを生成
  └── 3-5個の検索クエリバリエーションを生成
          │
Phase 2: Web検索
  ├── WebSearch × 3-5回（異なる角度のクエリ）
  ├── 重複除去 → 10-15件のWebソース
  ├── 重要な結果にWebFetchで詳細取得
  └── 各ソースをタイプ分類 (news/blog/org/gov/encyclopedia/other)
          │
Phase 3: 学術論文検索
  ├── Semantic Scholar API × 2-3回
  │   URL: https://api.semanticscholar.org/graph/v1/paper/search
  │   fields: title,abstract,year,authors,url,citationCount,openAccessPdf,venue
  ├── paperIdで重複除去 → 15-20件の論文
  ├── authors: [{authorId, name}] → name[]に変換
  └── openAccessPdf: {url, status} → urlを抽出
          │
Phase 4: 分析・統合
  ├── 概要 (summary): 2-4段落（Markdown形式）
  ├── 主要な発見 (keyFindings): 5-8項目（Markdown形式）
  ├── 重要性 (significance): 1段落
  ├── キーワード (keywords): 15-25個 + relevance/category/relatedTerms
  ├── 統計 (statistics): counts, yearRange, topAuthors
  ├── 落合式要約 (ochiaiSummary): 各論文に6項目生成
  └── 拡張データ (extensions): テーマに応じてtable/chart/timeline/map/profileを生成
          │
Phase 5: JSONファイル出力
  ├── Write: public/data/{slug}.json
  ├── Read: public/data/index.json
  └── Write: public/data/index.json (新規エントリ追加)
          │
Phase 6: 完了レポート
  └── 収集結果のサマリーを出力
```

## Semantic Scholar API

| 項目 | 値 |
|------|-----|
| Endpoint | `GET https://api.semanticscholar.org/graph/v1/paper/search` |
| Query Params | `query` (必須), `limit` (default 10, max 100), `offset`, `fields` |
| Recommended Fields | `title,abstract,year,authors,url,citationCount,openAccessPdf,venue` |
| Rate Limit | 100 requests / 5 min (認証なし) |
| API Key | 不要 |

## 言語対応

バックエンド（`server/research-api.ts`）がCLI起動時に `--system-prompt-file` 内で言語指示を付与:

```
CRITICAL LANGUAGE INSTRUCTION: ALL content you generate (overview summary,
key findings, significance, keyword terms, ochiai summaries, snippets)
MUST be written in {langName}.
```

これにより、UIの設定言語に合わせた言語でコンテンツが生成されます。

## 落合陽一式論文要約

各論文のabstractから以下の6項目を生成:

| フィールド | 質問 | 目的 |
|-----------|------|------|
| what | どんなもの？ | 論文の概要把握 |
| novelty | 先行研究と比べてどこがすごい？ | 新規性の理解 |
| method | 技術や手法のキモ？ | 核心技術の把握 |
| validation | どうやって有効だと検証した？ | 信頼性の確認 |
| discussion | 議論はある？ | 限界・課題の認識 |
| next | 次に読むべき論文は？ | 学習の継続 |

## Markdown対応

概要 (`summary`)、主要な発見 (`keyFindings`)、重要性 (`significance`) などのテキストフィールドはMarkdown形式で生成されます。フロントエンドの `MarkdownContent.tsx` が `react-markdown` + `remark-gfm` を使用してレンダリングします。

## 拡張データ生成

調査テーマの特性に応じて、以下の拡張データを `extensions` 配列に自動生成します:

| type | 生成条件 | 例 |
|------|---------|-----|
| table | 比較データが存在する場合 | 手法比較表、製品スペック表 |
| chart | 数値データが存在する場合 | 市場規模推移、引用数分布 |
| timeline | 時系列の歴史・変遷がある場合 | 技術発展の年表 |
| map | 地理的情報がある場合 | 研究機関の分布 |
| profile | 人物・組織が主題の場合 | 研究者プロフィール |

## 更新モード（mode:'update'）

既存トピックの部分修正・追記を行います:

1. Phase 0 で既存の `{slug}.json` を読み込む
2. 修正対象フィールドを特定し、ResearchCorrection を生成
3. 変更を適用して ResearchVersion を追加
4. 更新済みJSONを書き出す

## 翻訳モード（mode:'translate'）

既存トピックを別言語に翻訳します:

1. Phase 0 で `sourceSlug` のデータを読み込む
2. 全テキストフィールドを指定言語に翻訳
3. 文化的差異の評価を付与
4. `meta.sourceSlug` / `meta.sourceLang` を設定して新規トピックとして保存
