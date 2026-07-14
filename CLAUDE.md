# ガジェットラボ (gadget-lab)

日本語のガジェットレビュー×Amazonアフィリエイトサイト。素のHTML/CSSのみで構成され、GitHub Pagesの**プロジェクトページ**（`https://utahito.github.io/gadget-lab/`）として公開。ビルド工程なし、mainブランチがそのまま本番。

## サイト規約（鉄の掟）

- **パス**: nav・logo・footerのリンクは絶対パス `/gadget-lab/`・`/gadget-lab/articles/`・`/gadget-lab/#about`。CSSや記事間リンクは相対パス（記事からは `../css/style.css`）。裸の `href="/"` はサブパス配信で壊れる（過去に事故あり: commit `ab1a5ea`）
- **アフィリエイト**: Amazonアソシエイトタグは `utauhito-22` 固定。全記事にCTAボタン必須。リンク形式は `https://www.amazon.co.jp/dp/{ASIN}?tag=utauhito-22`（ASIN確実時）または `https://www.amazon.co.jp/s?k={キーワード}&tag=utauhito-22`（不確実時）。ASINの創作は厳禁
- **画像は使わない**: `<img>` タグゼロ運用。カードのビジュアルは絵文字1文字（`.card-img`）
- **依存追加禁止**: フレームワーク・ビルドツール・npm等は導入しない
- **記事追加時**: `articles/` にHTMLを置き、`articles/index.html` にカードを追加。トップ `index.html` は厳選枠（現在7本）なので自動では足さない
- **主要CSSクラス**: `.article-wrap`（本文コンテナ）・`.spec-table`（スペック/比較表）・`.buy-btn`（CTA）・`.tag`（カテゴリバッジ）・`.card` 系（一覧カード）・`.rank-list`（ランキング）
- **自動化**: `.github/workflows/update-ranking.yml` が毎週月曜 9:00 JST にトップのランキング見出しへ更新日を差し込む（※既知バグあり、下記参照）

## AI社員名簿（`.claude/agents/`）

| 呼び名 | agent名 | 役職 | 任せる仕事 | モデル |
|---|---|---|---|---|
| ソラ | `sora` | 副編集長（大樹さんの分身） | 仕事のフォローアップ、現状把握、優先順位付け、方針判断、部下への指示書作成 | sonnet |
| シオリ | `shiori` | 専属ライター | 記事の新規執筆・リライト（文体・テンプレを完全踏襲） | sonnet |
| テスタ | `tesuta` | 品質検査係 | 公開前チェック、規約違反・リンク・HTML構造の検査（読み取り専用） | haiku |
| アンテナ | `antenna` | リサーチ係 | ネタ探し、製品・価格・競合の調査 | haiku |

### 呼び出し方

- チャットで名前を出して頼むだけ: 「**ソラ**、続きやっといて」「**シオリ**にUSBハブの記事を書かせて」「**テスタ**で全ページ検査して」「**アンテナ**で夏のガジェットネタ探して」
- `/asakai` — 朝会コマンド。現状把握→（必要なら）検査→「今日の3手」提案まで一気に実行
- コスト設計: 判断と執筆はsonnet（ソラ・シオリ）、機械的な検査と偵察はhaiku（テスタ・アンテナ）。軽い仕事は安い2人に振ること

## 既知の課題（2026-07-14 編集部発足時の棚卸し）

1. 【高】`update-ranking.yml:16-17` のsedが**非冪等** — 実行されるたびに見出しへ日付が累積連結される（「…ランキング（7/21更新）（7/14更新）…」と無限に伸びる）。既存の日付サフィックスごと置換する形への修正が必要
2. 【高】同ワークフローに `permissions: contents: write` が無く、`git push` が権限不足で失敗する可能性。実際、リポジトリ作成後5回の月曜を経過して自動コミット実績ゼロ（GitHub側のActions実行ログ要確認）
3. 【中】トップ `index.html` から直接リンクされている記事が20本中7本のみ — 内部リンクが薄く回遊・SEOで機会損失
4. 【中〜低】OGP・canonical・sitemap.xml・robots.txt・favicon・商品画像が未整備（SNSシェア・検索流入・CTRの改善余地）
