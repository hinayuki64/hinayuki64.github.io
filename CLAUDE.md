# CLAUDE.md

研究者個人ホームページ(GitHub Pages / Jekyll)。ビルドツールなしの素の HTML/CSS/JS。

## 構成

- 4 ページ構成。`/` はクリエイター向け(動画編集・note・趣味)、`/research/` は研究者向け(自己紹介・スキル・経歴)。
  - 日本語: `index.html`, `research/index.html` / 英語: `en/index.html`, `en/research/index.html`
  - **構造・クラス名の変更は必ず日英の両方に入れる**(文言だけ言語ごとに変える)。お知らせ・連絡先はページごとに中身が違う。
  - 互いのページへはナビの末尾(とクリエイター側ヒーローの `.hero-sublink`)からリンクする。
- `css/style.css`: 共通 CSS。色・フォントは `:root` の CSS 変数に集約。
- `js/main.js`: 共通 JS(IIFE。モバイルナビ・論文フィルター・ナビのアクティブ表示・フェードイン)。
- `_includes/footer.html`, `_includes/analytics.html`: Jekyll include。各ページ先頭の front matter(`---` 2 行)は消さない。
- `assets/`: 画像・PDF。`en/`・`research/` からは `../assets/...`、`en/research/` からは `../../assets/...` で参照(CSS・JS も同様)。
- `DESIGN_PLAN.md`: デザイン仕様書(トークン、各セクションの実装、決定事項の履歴 §4)。デザインを触る前に該当箇所を読む。

## やらないこと

- npm パッケージやビルドステップ(Sass、バンドラ等)を追加しない。
- `_includes/analytics.html` に触らない。
- 経歴・自己紹介などの既存の文章を勝手に書き換えない。内容の変更はユーザーの指示があるときだけ。
- 公開したくないファイル(仕様書・メモなど)を追加したら `_config.yml` の `exclude` にも足す。

## 守ること

- アクセシビリティ: 見出し階層、`aria-*`、フォーカス可視、本文コントラスト 4.5:1 以上、`prefers-reduced-motion` 対応。
- JS 無効でも全コンテンツが見えること。
- ブレークポイントは `1100px`(ナビ折りたたみ)と `768px`(1 カラム化)を踏襲。
- 現在のデザイン方針は「落ち着かせる」。装飾・色数を増やす変更は避ける(経緯は DESIGN_PLAN.md §4 #14〜#18)。

## ローカル確認

- `bundle exec jekyll serve --livereload`(http://localhost:4000)。include も展開され、保存で自動リロードされる。
- 以前使っていた live-server は依存に既知の脆弱性があり更新も止まっているため外した。npm での開発サーバーは戻さない。

## Git

- コミットメッセージは日本語・1 行・句点終わり(例: `ヒーローのキャッチコピーを削除する。`)。
- `main` に直接コミットせず、作業ブランチを切って PR にする。
