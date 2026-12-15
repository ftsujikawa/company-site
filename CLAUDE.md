# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 概要

架空のソフトウェア開発会社「スカイライン・テクノロジーズ」の 1 ページ構成コーポレートサイト。
HTML・CSS・JavaScript をすべて `index.html` 1 ファイルにまとめている。社名・人物・住所・数字はすべて架空のサンプル。

## コマンド

ビルド・リンタ・テスト・パッケージマネージャはない。動作確認はブラウザで行う。

```bash
xdg-open index.html            # 直接開く（macOS は open）
python3 -m http.server 8000    # ローカルサーバー → http://localhost:8000
```

## アーキテクチャ（index.html の構成）

ファイルは `<style>` → 静的 HTML のセクション群 → `<script>` の順。外部依存は Google Fonts のみで、他のライブラリや CDN は使わない。

### テーマ（ライト／ダーク）

- 色はすべて `:root` の CSS 変数で、`light-dark(ライト値, ダーク値)` で定義している。基本は変数の値を変えるだけで両テーマに反映される。
- `:root[data-theme=light|dark]` で OS 設定を上書きできる。変数を使わずにダーク専用のルールを書く場合は、`:root[data-theme=dark] ...` と `@media(prefers-color-scheme:dark){:root:not([data-theme=light]) ...}` の **両方** に書く（既存の `.wk .tag` が例）。

### JavaScript で描画する部分

`<script>` 全体はブロック `{ ... }` で囲み、グローバル変数を作らないようにしている。

| 描画先 | 元データ／処理 |
| --- | --- |
| `#city`（ヒーローの街並み SVG） | `layer()`・`cloud()` が生成。固定シード（`seed = 7`）の乱数を使う |
| `#wk`（開発実績） | 配列 `works`（`pic` はインライン SVG 文字列） |
| `#stk`（技術スタック） | 配列 `stack` |
| `#jobs`（採用情報） | 配列 `jobs` |
| `#f`（お問い合わせフォーム） | 配列 `rules` の `[入力 id, エラー表示 id, チェック関数]` で検証 |

注意点:

- **街並みの乱数**: 毎回同じ見た目にするため固定シードにしている。`rnd()` の呼び出し順・回数を変えると、それ以降の建物がすべて変わる。
- **SVG の色**: 街並みはテーマで切り替わるよう `var(--b1)` などの CSS 変数を使う。`works` のイラストは固定の 16 進カラー。
- **innerHTML**: 配列の文字列はエスケープせずに `innerHTML` へ入れている。中身はコードに直接書いた信頼できるデータに限る。
- **フォーム**: `novalidate` で独自に検証し、`aria-invalid` を付けて最初のエラー項目にフォーカスを移す。送信先がないため、意図的に「送信しました」とは表示しない。

### その他

- お知らせ（`<section class="news">`）、サービス、開発プロセス、会社概要は静的 HTML に直接書いている。
- `<head>` の `<meta name="claude:search">` にページ内容の説明がある。セクション構成を変えたら合わせて更新する。
- アクセシビリティ: 各セクションは `aria-labelledby` で見出しと結び付け、`prefers-reduced-motion` ではスムーススクロールを止めている。新しいセクションも同じ形にそろえる。

## リポジトリの運用

- ドキュメント・コミットメッセージは日本語。
- `feature/*` ブランチを切り、PR を作って `main` にマージする流れ。
- ページ構成や編集方法を変えたら `README.md`（ページ構成表・編集のヒント）も更新する。
