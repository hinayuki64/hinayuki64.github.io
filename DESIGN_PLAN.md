# デザインリニューアル実装計画

対象: `hinayuki64.github.io`(Jekyll / GitHub Pages、ビルドツールなしの静的サイト)
コンセプト: **「経済学 × 情報科学」をビジュアル化**(案A)をベースに、**数字スタット**と**路線図タイムライン**(案B)を部分採用する。2026-12-02 に「全体がうるさい」ため装飾を整理した(ヒーロー背景の二部グラフ・Latest バッジ・キャッチコピーを廃止、数字スタットは全廃、路線図はグレー 1 色、動画セクションは白背景。§4 #14〜#17)。

このドキュメントは実装者(人間でも AI でも)向けの仕様書。上から順に進めれば完成する構成にしてある。

---

## 0. 前提・制約

- **ファイル構成**
  - `index.html`(日本語)と `en/index.html`(英語)の 2 ページ。**両方に同じ変更を入れる**(クラス名・構造は共通、文言だけ変える)。
  - 共通 CSS: `css/style.css`(CSS 変数は `:root` に集約)。
  - 共通 JS: `js/main.js`(IIFE、モバイルナビ・論文フィルター・ナビのアクティブ表示)。
  - `_includes/footer.html`, `_includes/analytics.html` は Jekyll include。`index.html` 先頭の `---` 2 行(front matter)は削除しない。
  - 画像・PDF は `assets/`。`en/` からは `../assets/...`、`../css/...` で参照している。
- **やってはいけないこと**
  - npm パッケージやビルドステップ(Sass、バンドラ等)を追加しない。素の HTML/CSS/JS で完結させる。
  - `_includes/analytics.html` に触らない。
  - 既存の文章(経歴・自己紹介など)の内容を勝手に書き換えない。構造とスタイルの変更のみ。例外は Step 11(動画編集セクション)で、ここは**新規の文章**を追加する。文面は Step 11-2 のとおり(§4 で本人確定済み)。
- **守ること**
  - アクセシビリティ: 見出し階層、`aria-*`、フォーカス可視、コントラスト比 4.5:1 以上(本文)、`prefers-reduced-motion` 対応。
  - 既存ブレークポイント `1100px`(ナビ折りたたみ)と `768px`(1 カラム化)を踏襲。
  - JS 無効でも全コンテンツが見えること(フェードインは JS 有効時のみ隠す)。
  - このファイルは `_config.yml` の `exclude` に追加済み(公開サイトには含まれない)。
- **ローカル確認**
  - 最も手軽: `npm install && npm run dev`(live-server、ポート 8000)。ただし Jekyll include(`footer`/`analytics`)は展開されない。
  - Jekyll で確認する場合: `bundle install && bundle exec jekyll serve`(`Gemfile` あり)。

---

## 1. デザイントークン(`css/style.css` の `:root`)

### 1-1. カラー

既存の青 1 色から、**ネイビー + アンバー**の 2 トーンへ。

| 変数 | 値 | 用途 |
|---|---|---|
| `--color-ink` | `#0f172a` | ヒーロー背景、見出し、強調テキスト |
| `--color-ink-soft` | `#1e293b` | ヒーロー内のカード背景など |
| `--color-bg` | `#fafaf9` | ページ背景(わずかに暖色寄りに) |
| `--color-bg-alt` | `#f3f1ec` | `.section-alt` 背景 |
| `--color-surface` | `#ffffff` | カード |
| `--color-text` | `#0f172a` | 本文 |
| `--color-text-muted` | `#55607a` | 補助テキスト |
| `--color-accent` | `#b45309` | **明るい背景上の**リンク・テキスト用アンバー(白地でコントラスト約 5:1) |
| `--color-accent-hover` | `#92400e` | リンクホバー |
| `--color-accent-bright` | `#f59e0b` | **塗り・ダーク背景上**のアンバー(ボタン、下線、ドット) |
| `--color-border` | `#e4e2dc` | 罫線 |
| `--color-on-ink` | `#f8fafc` | ダーク背景上の本文 |
| `--color-on-ink-muted` | `#cbd5e1` | ダーク背景上の補助テキスト |
| `--color-rail` | `#c3c8d1` | 路線図(Step 6)の線と駅の枠。全区間この 1 色 |
| `--color-youtube` | `#ff0000` | YouTube ブランドレッド。Step 11 のチャンネルカードのアイコン・チップにのみ使う(文字色には使わない) |

路線図は**企業カラーを使わず、グレー 1 色**で描く(決定済み、2026-12-02 に変更。§4 #14)。色が付くのは在籍中の駅マーク(`--color-accent-bright`)だけ。`--color-rail` は線・駅枠などのグラフィック要素のみに使い、文字には使わない。

既存の `--color-badge-*`(論文バッジ用)はそのまま残す。
`.skip-link`, `.btn-primary`, `.filter-btn.active`, `.timeline-item::before` など `--color-accent` を**塗り**で使っている箇所は `--color-accent-bright` に置き換える(文字色として使う箇所は `--color-accent` のまま)。

### 1-2. タイポグラフィ

| 変数 | 値 |
|---|---|
| `--font-sans` | `"Noto Sans JP", "Hiragino Sans", "Yu Gothic UI", Meiryo, sans-serif`(本文、変更なし) |
| `--font-display` | `"Inter", "Zen Kaku Gothic New", var(--font-sans)`(見出し・名前・数字) |
| `--font-mono` | `"JetBrains Mono", ui-monospace, "SFMono-Regular", Menlo, Consolas, monospace`(ラベル・セクション番号・座標軸) |

Google Fonts の `<link>` を両ページで次に差し替える:

```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@500;700;800&family=JetBrains+Mono:wght@400;500&family=Noto+Sans+JP:wght@400;500;700&family=Zen+Kaku+Gothic+New:wght@700&display=swap" rel="stylesheet">
```

- `h1`, `h2.section-title`, `.logo` → `font-family: var(--font-display)`。
- `.hero-label`, `.section-num`, `.timeline-period`, `.news-list time`, `.cert-date` → `font-family: var(--font-mono)`。

### 1-3. その他

- `--radius: 10px`, `--radius-lg: 18px` を追加。
- `--shadow-lg: 0 20px 40px -20px rgba(15, 23, 42, 0.35)` を追加(ヒーロー写真には使わなくなった。変数は残す)。

---

## 2. 実装ステップ

### Step 1: トークンとフォントの差し替え

1. §1 の変数を `:root` に反映。
2. 両ページの Google Fonts `<link>` を差し替え。
3. `a` の色は `--color-accent`、ホバーは `--color-accent-hover`。
4. `.btn-primary` は `background: var(--color-accent-bright); color: var(--color-ink);`(アンバー地に濃紺文字)。ホバーは `#fbbf24`。
5. `.btn-outline` はヒーロー内(ダーク背景)で使うので、`.hero .btn-outline { border-color: rgba(255,255,255,.35); color: var(--color-on-ink); }` を追加。
6. `assets/favicon.svg` の `fill="#2563eb"` を `#0f172a` に、文字色を `#f59e0b` に変更(新配色に合わせる)。

### Step 2: ヒーローの刷新(ダーク + 写真)

ヒーローは**名前・肩書き・所属・紹介文・ボタン・写真だけ**のシンプルな構成にする(§4 #16)。キャッチコピー、背景の二部グラフ・ドット、写真裏のオフセットブロック、キャッチコピー末尾の四角、Latest バッジ、数字スタットは置かない。

**構造**(JA 版。EN 版は文言のみ差し替え):

```html
<section class="hero">
  <div class="container hero-inner">
    <div class="hero-text">
      <p class="hero-label">Project Researcher</p>
      <h1>棚橋 悠</h1>
      <p class="hero-affiliation">
        東京大学大学院経済学研究科 松井研究室 特任研究員<br>
        東京大学マーケットデザインセンター(UTMD) リサーチアシスタント
      </p>
      <p class="hero-bio">東京大学で経済学と情報科学を学び、経済学と情報科学の融合領域で研究を行っています。</p>
      <div class="hero-links">
        <a href="mailto:yutanahashi795@g.ecc.u-tokyo.ac.jp" class="btn btn-primary">Email</a>
        <a href="assets/cv.pdf" class="btn btn-outline">CV (PDF)</a>
      </div>
    </div>
    <figure class="hero-photo">
      <img src="assets/profile.webp" alt="Yu TANAHASHI のプロフィール写真" width="320" height="400">
    </figure>
  </div>
</section>
```

- EN 版の文言: label `Project Researcher`（`//` はコメントアウトに見えるため付けない）。所属 2 行目は `the University of Tokyo Market Design Center (UTMD), Research Assistant`(肩書きを先頭と末尾に重複させない)。
- 数字スタットは置かない(ヒーローにも趣味欄にも。§4 #17)。

**スタイルの要点**:

- `.hero { position: relative; overflow: hidden; background: var(--color-ink); color: var(--color-on-ink); padding: 5rem 0; }`(スタットがないので上下同じ余白)
- `.hero-label { font-family: var(--font-mono); color: var(--color-accent-bright); letter-spacing: .04em; text-transform: none; }`(現状の uppercase は外す)。
- `.hero h1 { font-family: var(--font-display); font-size: clamp(2.8rem, 7vw, 4.5rem); letter-spacing: -0.02em; line-height: 1.05; margin: 0 0 1.25rem; }`(キャッチコピーがないので所属との間を少し広めに)
- `.hero-affiliation`, `.hero-bio` は `color: var(--color-on-ink-muted)`。
- `.hero-photo`: 丸をやめ、**縦長の角丸カード**にする。背面のブロックや影は付けない。
  ```css
  .hero-photo { position: relative; margin: 0; width: 320px; }
  .hero-photo img { position: relative; width: 320px; height: 400px; object-fit: cover; border-radius: var(--radius-lg); }
  ```
- レスポンシブ: `768px` 以下で写真は `order: -1`、幅 220×275、中央寄せ。ボタンも中央寄せ。
- ヘッダー: ヒーローが暗いので、`.site-header` は白のまま残す(境界が出て締まる)。ロゴは `font-family: var(--font-display)`。

### Step 3: セクション見出しのナンバリング

各 `h2.section-title` の直前に番号を置く。

```html
<h2 class="section-title"><span class="section-num" aria-hidden="true">01</span>自己紹介</h2>
```

番号は JA/EN 共通: 01 自己紹介 / 02 スキル / 03 趣味・特技 / 04 動画編集 / 05 学歴・職歴 / 06 ニュース / 07 連絡先(コメントアウト中の研究・論文は復活時に採番し直す)。

> **注**: 04 動画編集は Step 11 で追加するセクション。Step 11 を実装するまでは 04 学歴・職歴 / 05 ニュース / 06 連絡先 のままでよく、Step 11 で 3 つの番号を 1 つずつ繰り下げる。

```css
.section-title { font-family: var(--font-display); font-size: clamp(1.6rem, 3vw, 2rem); border-bottom: none; padding-bottom: 0; display: flex; align-items: baseline; gap: .75rem; }
.section-num { font-family: var(--font-mono); font-size: .9rem; font-weight: 500; color: var(--color-accent); }
.section-title::after { content: ""; display: block; width: 2.5rem; height: 3px; background: var(--color-accent-bright); margin-left: .25rem; align-self: center; }
```

既存の `border-bottom: 2px solid var(--color-accent)` と `display: inline-block` は削除。

### Step 4: 研究関心を「2 軸マップ」に

`#about` の `aside.about-sidebar` 内の `ul.tag-list` を次に置き換える(リストの意味は保つ)。

```html
<aside class="about-sidebar">
  <h3>研究関心領域</h3>
  <figure class="interest-map" aria-label="研究関心の位置づけ: 横軸は経済学から情報科学、縦軸は理論から実装">
    <span class="axis axis-x" aria-hidden="true"><span>経済学</span><span>情報科学</span></span>
    <span class="axis axis-y" aria-hidden="true"><span>理論</span><span>実装</span></span>
    <ul class="interest-list">
      <li style="--x: 22%; --y: 16%">ゲーム理論</li>
      <li style="--x: 58%; --y: 30%">インフォメーションデザイン</li>
      <li style="--x: 36%; --y: 52%">マーケットデザイン</li>
      <li style="--x: 30%; --y: 82%">障害と経済</li>
      <li style="--x: 70%; --y: 68%">交通経済学</li>
    </ul>
  </figure>
</aside>
```

- 座標は左上原点。`--x` 0% = 経済学、100% = 情報科学。`--y` 0% = 理論、100% = 実装。
- スタイル: `.interest-map { position: relative; aspect-ratio: 1; border: 1px solid var(--color-border); border-radius: var(--radius); background-color: var(--color-surface); }`。中心に薄い十字線を `::before/::after` で引く。ドット地は右上が空白に見えて意味が伝わらないため入れない。見出し直下に「横軸は経済学から情報科学、縦軸は理論から実装。」(EN: `Horizontal: economics to information science. Vertical: theory to implementation.`) を置く。768px 以下のタグ雲ではこの説明を隠す。縦軸ラベル用に左へ `4.6rem` あけ、横軸ラベルと重ならないようにする。
- `.interest-list li { position: absolute; left: var(--x); top: var(--y); transform: translate(-50%, -50%); }` にして、見た目は既存の `.tag-list li`(ピル)を流用。重なりそうなら座標を微調整。
- 実装時の調整: 英語ラベル(Disability and Economics / Transportation Economics)がはみ出して重なったため、上の座標に動かした。プロット領域は軸ラベル用に `inset: 1.75rem 0.6rem 1.7rem` で内側へ寄せ、ピルは `max-width: 9.2rem` で折り返す。768px 以下のタグ雲では `max-width: none`。
- 軸ラベルは `font-family: var(--font-mono); font-size: .7rem; color: var(--color-text-muted);`。X 軸は下辺の左右端、Y 軸は左辺の上下端に置く。
- **768px 以下**ではマップをやめて従来のタグ雲に戻す(`.interest-map { aspect-ratio: auto; background: none; border: 0; } .interest-list { position: static; display: flex; flex-wrap: wrap; gap: .5rem; } .interest-list li { position: static; transform: none; } .axis { display: none; }`)。
- `.about-grid` の比率は `3fr 2fr` に変更(マップに幅を与える)。

### Step 5: スキルを 2 列グリッドに

現状は `max-width: 36rem` の 1 列で縦に長いので、`skills-grid` を 2 列カードにする。

```css
.skills-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 1.5rem; max-width: none; }
.skill-group { background: var(--color-surface); border: 1px solid var(--color-border); border-radius: var(--radius); padding: 1.5rem; }
.skill-group-title { font-family: var(--font-mono); font-size: .8rem; letter-spacing: .06em; color: var(--color-accent); text-transform: uppercase; }
```

「所持資格等」はアイテム数が多いので `grid-column: 1 / -1` で全幅にし、中の `.cert-list` を 2 列(`grid-template-columns: repeat(auto-fit, minmax(280px, 1fr))`)にする。768px 以下は 1 列。英語の資格名や `Academic reading & conversational` が 320px で横にはみ出すので、`.skill-group` / `.language-item` / `.cert-item` に `min-width: 0` を付け、768px 以下では項目を `flex-wrap` し、レベル・日付の `white-space: nowrap` を外す。

### Step 6: 路線図タイムライン(職歴・学歴)

既存の `.timeline` を**路線図風**に作り替える。既存のマークアップは維持し、各 `li.timeline-item` に**ステータス用クラス**を追加するだけで済むようにする。路線は全区間グレー 1 色で、会社ごとの色分け・凡例は付けない(§4 #14)。

**マークアップの変更**(JA/EN 共通):

```html
<ol class="timeline route-map">
  <li class="timeline-item is-current"> ... UTMD ... </li>
  <li class="timeline-item is-current"> ... 松井研 ... </li>
  <li class="timeline-item"> ... アトラエ ... </li>
  <li class="timeline-item"> ... LINEヤフー ... </li>
  <li class="timeline-item"> ... ヤフー ... </li>
</ol>
```

学歴の `ol` も同じ `route-map` クラス(ステータス用クラスなし)。

- `is-current`: 在籍中。駅マークをアンバー(`--color-accent-bright`)で塗りつぶす。路線図の中で色が付くのはここだけ。外側のリングは付けない。
- 乗換駅(転職で会社が変わった地点)を二重丸で示す `is-transfer` は使わない(§4 #18)。在籍中以外の駅はすべて同じ〇。
- 各 `li` の `::before` が「駅」、`::after` が**その項目から次の項目へ伸びる路線セグメント**。セグメントは全区間 `--color-rail`。

**スタイル**:

```css
.route-map { --station: 16px; --track: 4px; }
.route-map::before { display: none; }           /* 既存の 1 本線は使わない */
.timeline-item { --line: var(--color-rail); }
.timeline-item::after {                           /* 路線セグメント */
  content: ""; position: absolute;
  left: calc(var(--timeline-date-width) - var(--track) / 2 + 1px);
  top: calc(0.4rem + var(--station) / 2); bottom: calc(-1 * var(--station) / 2 - 0.4rem);
  width: var(--track); background: var(--line); border-radius: 999px;
}
.timeline-item:last-child::after { display: none; }
.timeline-item::before {                          /* 駅 */
  left: calc(var(--timeline-date-width) - var(--station) / 2 + 1px);
  top: 0.4rem; width: var(--station); height: var(--station);
  background: var(--color-surface); border: 3px solid var(--line); box-shadow: none; border-radius: 50%;
}
.timeline-item.is-current::before { background: var(--color-accent-bright); border-color: var(--color-accent-bright); } /* 現在地 */
.timeline-period { font-family: var(--font-mono); }
```

- 1 行目の `.timeline-item::before`/`::after` の `left` 計算は既存の `--timeline-date-width: 6.5rem` 基準。768px 以下では既存どおり `left` を 0 基準に付け替える(既存のモバイル用ルールを `--station`/`--track` ベースで書き直す)。
- 凡例(`.route-legend`)と役職名の前の色チップ(`.timeline-role::before`)は置かない。色分けがないので不要。
- 2026.05 と 2026.06 の 2 件は並走しているが、路線図上は 1 本に並べてよい(どちらも `is-current` で現在地が 2 駅並ぶ形)。

### Step 7: ニュースの整理

1. `#news` の `li` を**新しい順**に並べ替える(現状 06 → 05 → 09 になっている)。JA/EN 両方。
2. `.news-list time` を `font-family: var(--font-mono)` に。
3. 先頭 1 件に `class="is-latest"` を付け、左に `3px` のアンバーボーダー(`border-left: 3px solid var(--color-accent-bright); padding-left: 1rem;`)。

### Step 8: スクロール時のフェードイン

`js/main.js` の IIFE 先頭で `document.documentElement.classList.add("js")` を実行し、以下を追加:

```js
// Reveal on scroll
var revealEls = document.querySelectorAll(".reveal");
var reduceMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
if (revealEls.length && "IntersectionObserver" in window && !reduceMotion) {
  var revealObserver = new IntersectionObserver(function (entries) {
    entries.forEach(function (entry) {
      if (entry.isIntersecting) {
        entry.target.classList.add("is-visible");
        revealObserver.unobserve(entry.target);
      }
    });
  }, { threshold: 0.15 });
  revealEls.forEach(function (el) { revealObserver.observe(el); });
} else {
  revealEls.forEach(function (el) { el.classList.add("is-visible"); });
}
```

CSS:

```css
.js .reveal { opacity: 0; transform: translateY(14px); transition: opacity .6s ease, transform .6s ease; }
.js .reveal.is-visible { opacity: 1; transform: none; }
@media (prefers-reduced-motion: reduce) { .js .reveal { opacity: 1; transform: none; transition: none; } }
```

`reveal` を付ける対象: 各 `section.section > .container`、`.timeline-item`(`transition-delay` を `nth-child` で 60ms ずつずらすと路線が順に点灯する演出になる)。

### Step 9: EN ページへの反映

`en/index.html` に Step 2〜8 の構造変更をすべて反映する。パスは `../assets/...`。文言は Step 2 の EN 案を使い、セクション番号・クラス名・`style="--x/--y/--line"` は JA と完全に同一にする。

### Step 10: QA チェックリスト

- [x] JA/EN 両方で、320px / 768px / 1100px / 1440px 幅のレイアウト崩れがない(1100px は既存どおりナビ折りたたみ。横スクロールなしを確認)
- [x] ヒーロー文字色とダーク背景のコントラスト比 ≥ 4.5:1(`--color-on-ink-muted` `#cbd5e1` on `#0f172a` は約 11:1)
- [x] 明るい背景上のリンク色 `--color-accent` `#b45309` のコントラスト比 ≥ 4.5:1(白地で約 5:1)
- [x] キーボードで全リンク・ボタンにフォーカスでき、フォーカスリングが見える(ダーク背景上は `outline-color: var(--color-accent-bright)`)。`:focus-visible` を追加済み
- [x] JS を無効にしてもすべてのセクションが表示される(`.js` が無いと `.reveal` は隠さない)
- [x] `prefers-reduced-motion: reduce` でアニメーションが無効(フェードイン)
- [x] 2 軸マップが 768px 以下でタグ雲にフォールバックしている
- [x] 路線図がグレー 1 色で、凡例・色チップがない / 在籍中の駅だけアンバーで塗りつぶし / それ以外の駅はすべて同じ〇
- [x] ニュースが新しい順(2026.09 → 2026.06 → 2026.05)
- [x] `bundle exec jekyll build` が通り、`_site/` にフッターと analytics が展開されている
- [ ] Lighthouse(モバイル)で Performance 90+、Accessibility 95+(この環境に Chrome が無く未計測)

### Step 11: 動画編集セクション(YouTube チャンネル案内 + 編集依頼の受付)

研究者・エンジニアに加えて**動画編集者としての経歴**をサイトに載せる。内容は 3 点:

1. 動画編集者としての経歴(いつから・何を編集してきたか)
2. YouTube チャンネル **[@hinayuki64](https://www.youtube.com/@hinayuki64)** の案内
3. **動画編集の依頼を受け付けている**旨と、依頼の導線(メール)

置き場所は `#hobbies`(03 趣味・特技)の直後、`#education` の直前。趣味の延長ではなく「経歴 + 仕事の窓口」なので独立セクションにする。背景は**他のセクションと同じ白**(`section` のみ。ダーク帯にはしない。§4 #15)。並びは 趣味=alt → 動画=白 → 学歴=白 → ニュース=alt → 連絡先=白。

**11-1. ナビ・採番**(JA/EN 両方)

- `.site-nav` の「趣味・特技」の次に `<li><a href="#video">動画編集</a></li>`(EN: `Video`)を追加。項目が 7 つになるので、1100px 直上でナビが折り返さないことを確認する。折り返す場合は `.site-nav a` の `padding` を左右 `.6rem` 程度に詰める。
- `section-num` を 04 動画編集 / 05 学歴・職歴 / 06 ニュース / 07 連絡先 に振り直す。

**11-2. マークアップ**(JA 版。文言は §4 で確定済み)

```html
<!-- Video Editing -->
<section id="video" class="section">
  <div class="container reveal">
    <h2 class="section-title"><span class="section-num" aria-hidden="true">04</span>動画編集</h2>
    <div class="video-grid">
      <div class="video-main">
        <p>
          2026年より動画編集に本格的に取り組んでいる。編集ソフトは AviUtl2 を使用し、カット編集からテロップ・BGM の調整、書き出しまでを一人で行っている。
        </p>
        <p>
          YouTube チャンネル「<a href="https://www.youtube.com/@hinayuki64" target="_blank" rel="noopener">@hinayuki64</a>」では、旅行・散歩の記録動画を公開している。
        </p>
        <div class="video-request">
          <h3 class="video-request-title">動画編集のご依頼について</h3>
          <p>
            個人・団体を問わず、動画編集のご依頼を受け付けています。ジャグリングやパフォーマンスの演技動画、イベント記録、旅行 Vlog など、素材をお送りいただければ構成の相談から対応します。料金・納期は内容に応じてご相談のうえ決めています。まずはメールでお気軽にご連絡ください。
          </p>
          <div class="video-request-links">
            <a class="btn btn-primary" href="mailto:ytana795.clubpassing@gmail.com?subject=%E5%8B%95%E7%94%BB%E7%B7%A8%E9%9B%86%E3%81%AE%E3%81%94%E4%BE%9D%E9%A0%BC">動画編集を依頼する</a>
          </div>
        </div>
      </div>
      <a class="channel-card" href="https://www.youtube.com/@hinayuki64" target="_blank" rel="noopener" aria-label="YouTube チャンネル @hinayuki64 を開く(新しいタブ)">
        <!-- 代表動画: 【調査】池袋の繁華街はどこから始まるのか？北池袋から歩いて調べてみた(https://youtu.be/2OoMuJyv89M) -->
        <img class="channel-thumb" src="https://img.youtube.com/vi/2OoMuJyv89M/hqdefault.jpg" alt="" width="480" height="360" loading="lazy" decoding="async">
        <span class="channel-meta">
          <span class="channel-name">
            <svg viewBox="0 0 24 24" width="22" height="22" aria-hidden="true" focusable="false"><path fill="currentColor" d="M23.5 6.2a3 3 0 0 0-2.1-2.1C19.5 3.6 12 3.6 12 3.6s-7.5 0-9.4.5A3 3 0 0 0 .5 6.2 31 31 0 0 0 0 12a31 31 0 0 0 .5 5.8 3 3 0 0 0 2.1 2.1c1.9.5 9.4.5 9.4.5s7.5 0 9.4-.5a3 3 0 0 0 2.1-2.1A31 31 0 0 0 24 12a31 31 0 0 0-.5-5.8zM9.6 15.6V8.4l6.2 3.6-6.2 3.6z"/></svg>
            @hinayuki64
          </span>
          <span class="channel-desc">旅行・散歩の記録動画を公開中</span>
          <span class="channel-cta">YouTube で見る →</span>
        </span>
      </a>
    </div>
  </div>
</section>
```

- **メールアドレスの使い分け(決定済み。宛先・件名・ボタン文言は 2026-12-02 に変更、現行は §4 #13)**: 学問系(研究・大学関連)は `yutanahashi795@g.ecc.u-tokyo.ac.jp`、動画編集などの**依頼系は `ytana795.clubpassing@gmail.com`** に寄せる。依頼ボタンの `mailto:` は Gmail の方。ヒーローの `Email` ボタンと連絡先の `Email:` 行は学問系のまま変えない。
- 依頼ボタンの `mailto:` には件名「動画編集のご依頼」を URL エンコードして付けてある(EN 版は `mailto:ytana795.clubpassing@gmail.com?subject=Video%20editing%20request`)。問い合わせフォームは置かない(静的サイトでバックエンドなし。必要になったら Google フォームのリンクに差し替える)。
- 代表動画(決定済み): [【調査】池袋の繁華街はどこから始まるのか？北池袋から歩いて調べてみた](https://youtu.be/2OoMuJyv89M)(ID `2OoMuJyv89M`)。`hqdefault.jpg`(480×360)を使う。この動画は `maxresdefault.jpg`(1280×720)も存在するので、Retina 向けに `srcset="https://img.youtube.com/vi/2OoMuJyv89M/hqdefault.jpg 480w, https://img.youtube.com/vi/2OoMuJyv89M/maxresdefault.jpg 1280w" sizes="(max-width: 768px) 420px, 40vw"` を付けてもよい(動画を差し替える際は maxres の有無を再確認)。
- サムネイルは `<iframe>` 埋め込みにしない(YouTube の埋め込みは JS 数百 KB を読むため Lighthouse が落ちる)。`img.youtube.com/vi/<ID>/hqdefault.jpg` の静止画 + リンクで済ませる(§3-4)。
- `channel-thumb` の `alt` は空にして、リンク全体の `aria-label` で読み上げさせる(画像とテキストの二重読みを防ぐ)。
- `.channel-card` は `<a>` 1 つで囲む(カード全体をクリック可能にする)。中に別のリンクを入れない。
- YouTube への導線は本文中のリンクとチャンネルカードだけにする。依頼ブロックに「YouTube チャンネルを見る」ボタンは置かない(カードと重複するため)。

**EN 版の文言**(`en/index.html`。構造・クラス・ID は JA と同一):

- nav: `Video` / section title: `Video Editing`
- 経歴: `I have been editing video in earnest since 2026. I work in AviUtl2 and handle everything from cutting to captions, music and export on my own.`
- チャンネル: `On my YouTube channel <a>@hinayuki64</a>, I publish travel and city-walk videos.`
- 依頼見出し: `Video editing requests` / 本文: `I take on video editing work for individuals and groups: juggling and performance videos, event recordings, travel vlogs and more. Send me your footage and we can start from the overall structure. Pricing and turnaround are decided case by case, so feel free to get in touch by email.`
- ボタン: `Request video editing`
- カード: `channel-desc` = `Travel and city-walk videos` / `channel-cta` = `Watch on YouTube →`
- `aria-label`: `Open the YouTube channel @hinayuki64 (new tab)`

**11-3. スタイル**

```css
.video-grid { display: grid; grid-template-columns: 3fr 2fr; gap: 2.5rem; margin-top: 2rem; align-items: start; }
.video-main p { line-height: 1.8; margin: 0 0 1rem; }

/* 依頼ブロック: 左にアンバーの縦線 */
.video-request { margin-top: 2rem; padding: 1.25rem 1.5rem; border-left: 3px solid var(--color-accent-bright); background: var(--color-bg-alt); border-radius: 0 var(--radius) var(--radius) 0; }
.video-request-title { font-size: 1rem; font-weight: 700; margin: 0 0 .6rem; color: var(--color-ink); }
.video-request p { margin: 0 0 1rem; }
.video-request-links { display: flex; flex-wrap: wrap; gap: .75rem; }

/* チャンネルカード */
.channel-card { display: block; overflow: hidden; border-radius: var(--radius-lg); background: var(--color-surface); border: 1px solid var(--color-border); color: var(--color-text); text-decoration: none; box-shadow: var(--shadow); transition: transform var(--transition), border-color var(--transition); }
.channel-card:hover { transform: translateY(-3px); border-color: var(--color-text-muted); color: var(--color-text); }
.channel-thumb { display: block; width: 100%; height: auto; aspect-ratio: 16 / 9; object-fit: cover; }  /* hqdefault は 4:3 で上下に黒帯があるため 16:9 にトリミング */
.channel-meta { display: grid; gap: .35rem; padding: 1rem 1.25rem 1.25rem; }
.channel-name { display: inline-flex; align-items: center; gap: .5rem; font-family: var(--font-display); font-weight: 700; font-size: 1.05rem; }
.channel-name svg { color: var(--color-youtube); flex: none; }
.channel-desc { font-size: .85rem; color: var(--color-text-muted); }
.channel-cta { margin-top: .4rem; font-family: var(--font-mono); font-size: .8rem; color: var(--color-accent); }  /* 白地の文字なので濃いアンバー */

@media (max-width: 768px) {
  .video-grid { grid-template-columns: 1fr; gap: 2rem; }
  .channel-card { max-width: 420px; }
  .video-request-links .btn { width: 100%; justify-content: center; }
}
@media (prefers-reduced-motion: reduce) { .channel-card, .channel-card:hover { transform: none; } }
```

- コントラスト: 白地の通常セクションと同じ配色なので、本文・リンクは既存の基準(`--color-text` / `--color-accent`)で 4.5:1 を満たす。`channel-cta` は文字なので `--color-accent-bright` ではなく `--color-accent` を使う。YouTube アイコンの赤(`--color-youtube`)はアイコンのみで、文字には使わない。

**11-4. 他セクションへの反映**

- **スキル(02)**: `.skills-grid` に `skill-group` を 1 つ追加し、「動画編集」(EN: `Video Editing`)として `tag-list` に `AviUtl2` を置く(決定済み。ソフトは AviUtl2 のみ)。タグ 1 つだとカードが寂しいので、同じ `tag-list` に作業内容のタグ `カット編集` / `テロップ` / `BGM・SE 調整`(EN: `Cutting` / `Captions` / `Music & SFX`)を並べてよい。半幅カードが 4 つ(言語・プログラミング・技術ツール・動画編集)+ 全幅の資格、で 2 列グリッドがきれいに埋まる。資格カードの直前に置く。
- **連絡先(07)**: `.contact-info` の `Email:` 行を 2 行に分け、用途を明示する。
  ```html
  <p><strong>Email(研究・大学関連):</strong> <a href="mailto:yutanahashi795@g.ecc.u-tokyo.ac.jp">yutanahashi795@g.ecc.u-tokyo.ac.jp</a></p>
  <p><strong>Email(動画編集などのご依頼):</strong> <a href="mailto:ytana795.clubpassing@gmail.com">ytana795.clubpassing@gmail.com</a></p>
  ```
  EN: `Email (academic):` / `Email (video editing and other requests):`。長いアドレスが 320px ではみ出すので `.contact-info a { overflow-wrap: anywhere; }` を付ける。
  `.contact-links` の GitHub の次に YouTube を追加。アイコンは 11-2 と同じ SVG、`aria-label="YouTube"`、リンク先 `https://www.youtube.com/@hinayuki64`、`target="_blank" rel="noopener"`。
- **ヒーロー**: ボタンは `Email` / `CV (PDF)` のままにする(ボタンが 3 つ以上になると 320px で 2 行になる)。チャンネルへの導線は `#video` セクションと連絡先で足りる。
- **ニュース(06)**: チャンネル開設・依頼受付開始の告知は**今回は載せない**(決定済み)。将来載せる場合は `news-list` に 1 件追加し、`hero-latest` との整合を再確認(§4 #12)。
- **`<meta name="description">`**: 両ページとも「研究内容、論文、経歴」のみなので、末尾に「動画編集」(EN: `video editing`)を足してよい。

**11-5. QA 追加項目**

- [x] ナビが 7 項目になっても 1100px 直上で 1 行に収まる(1440px でヘッダー高さ 64px、項目は 1 行。コンテンツ幅は 960px で頭打ちなので 1100px 直上も同じ)
- [x] `#video` は白背景で、本文・リンク・ボタンのコントラスト比 ≥ 4.5:1、フォーカスリングが見える
- [x] チャンネルカード全体がキーボードで 1 つのリンクとしてフォーカスされ、スクリーンリーダーで `aria-label` が読まれる(カードは `<a>` 1 つ。JA/EN のアクセシブル名を確認)
- [x] 依頼ボタンの `mailto:` の宛先が `ytana795.clubpassing@gmail.com` で、件名が入っている(JA/EN それぞれ)。ヒーローの Email ボタンは ECC のまま
- [x] 連絡先の 2 つのメールアドレスが 320px ではみ出さない
- [x] `img.youtube.com` のサムネイルが `loading="lazy"` で読まれ、ネットワーク遮断時でもレイアウトが崩れない(`width`/`height` + `aspect-ratio` 指定)。読み込み後の表示も確認
- [x] 320px で `.video-request-links` のボタンが全幅になる
- [x] セクション番号が 01〜07 で連番になっている(JA/EN)

---

## 3. 必要な画像・アセット

### 3-1. `assets/hero-graph.svg`(廃止)

ヒーロー背景の二部グラフ(マッチング)モチーフは、2026-12-02 に廃止した(§4 #16)。ファイルも作らず、インライン SVG も置かない。

### 3-2. `assets/profile.webp`(新規・既存写真から生成)

既存の `assets/profile.jpg` は 1672 × 2508 px / 約 1.07 MB と大きい。ヒーロー表示サイズ 320 × 400(2x で 640 × 800)に合わせて縮小・変換する。

- 生成コマンド例(ImageMagick): `magick assets/profile.jpg -resize 640x800^ -gravity north -extent 640x800 -quality 82 assets/profile.webp`
- 代替(cwebp): `magick assets/profile.jpg -resize 640x800^ -gravity north -extent 640x800 /tmp/p.png && cwebp -q 82 /tmp/p.png -o assets/profile.webp`
- 目標サイズ: 60 KB 以下。quality 82 だと約 64 KB だったので、実装では quality 80(約 59 KB、640×800)にした。
- `<img>` は `<picture>` で `webp` → `jpg` フォールバックにしてもよい。`width="320" height="400"` を必ず付ける(CLS 防止)。
- 元の `profile.jpg` は残す(OGP 等で使う可能性があるため削除しない)。

### 3-3. `assets/favicon.svg`(既存・色変更のみ)

`fill="#2563eb"` → `#0f172a`、テキスト `fill="#ffffff"` → `#f59e0b`。それ以外は変更不要。

### 3-4. 用意しないもの

- 企業ロゴ(東京大学・ヤフー・アトラエ)は商標の扱いが面倒なので使わない。企業カラーも使わない(路線図はグレー 1 色)。
- YouTube のサムネイルはファイルとして置かず、公式サムネ URL `https://img.youtube.com/vi/<VIDEO_ID>/hqdefault.jpg`(480×360)を `<img>` で直接参照する(Step 11 のチャンネルカードで使用)。代表動画は `2OoMuJyv89M`(決定済み、Step 11-2 参照)。`maxresdefault.jpg` は動画によって存在しないため、`srcset` に含めるのはこの動画で存在を確認済みの場合のみ(2OoMuJyv89M は存在する)。
- YouTube のロゴ画像も置かない。Step 11 のインライン SVG(再生ボタン型アイコン)を `--color-youtube` で塗るだけにする。

---

## 4. 未確定事項(サイト所有者が決める)

実装者はこれらが未確定でも進めてよい。プレースホルダを置き、`TODO:` コメントを HTML に残す。

| # | 項目 | 現在の仮値 | 備考 |
|---|---|---|---|
| 1 | ヒーローのキャッチコピー(JA) | なし | 決定済み(2026-12-02 に廃止)。当初は「経済学の理論を、社会で動かす。」 |
| 2 | ヒーローのキャッチコピー(EN) | なし | 決定済み(2026-12-02 に廃止)。当初は "Putting economic theory to work in society." |
| 3 | スタット「訪問済み市区町村」の数値 | なし | 2026-12-02 にスタットごと廃止(#17)。当時の値は 1,335 / 1,747(分母は北方領土 6 村を含む市区町村数) |
| 4 | 差し色 | アンバー `#f59e0b` | 決定済み |
| 5 | 2 軸マップの座標 | Step 4 の調整後の値 | 英語ラベルが収まるよう初期値から動かした。見た目は本人が判断してよい |
| 6 | 動画編集の経歴文(JA/EN) | 「2026年より動画編集に本格的に取り組んでいる」 | 決定済み。実績(本数・代表作・受注実績)が増えたら本人が追記する |
| 7 | チャンネル @hinayuki64 の内容説明 | 「旅行・散歩の記録動画を公開中」 | 決定済み。`channel-desc` と本文の両方に出てくるので変えるときは両方 |
| 8 | チャンネルカードの代表動画 ID | `2OoMuJyv89M` | 決定済み(【調査】池袋の繁華街はどこから始まるのか？)。差し替える場合は `maxresdefault.jpg` の有無を確認して `srcset` を調整 |
| 9 | 動画編集の依頼受付の条件 | 「個人・団体を問わず」「料金・納期は応相談」「メールで連絡」 | 決定済み。始めたばかりで料金・納期は未設定のため、具体的な金額・日数は書かない。決まったら本文に追記。フォームを使う場合は Google フォームの URL に `btn-primary` の `href` を差し替える |
| 10 | 動画編集の使用ソフト(スキル 02) | Adobe Premiere Pro と AviUtl2 | 決定済み(2026-12-02 に Premiere Pro を追加)。研究者ページのスキル欄と、トップの動画編集の本文の両方に出てくるので変えるときは両方 |
| 11 | スタットに動画の数字を入れるか | 入れない | スタット自体を廃止したため対象外(#17) |
| 12 | ニュースに「チャンネル開設 / 依頼受付開始」を載せるか | 載せない | 決定済み(当面は載せない)。将来載せる場合は日付を確定する(ヒーローの Latest バッジは廃止済みなので整合確認は不要) |
| 13 | メールアドレスの使い分け | 学問系 `yutanahashi795@g.ecc.u-tokyo.ac.jp` / 依頼系 `hinayuki.travel@gmail.com` | 決定済み(2026-12-02 に依頼系を変更。以前は `ytana795.clubpassing@gmail.com`)。トップ(クリエイター向け)の依頼ボタン(JA「仕事を依頼する」/ EN「Work with me」)と連絡先は依頼系で、`mailto:` に件名は付けず `target="_blank"` も付けない。研究者ページのヒーローの Email ボタンと連絡先は学問系 |
| 14 | 路線図の色 | グレー 1 色 + 在籍中の駅のみアンバー | 決定済み(2026-12-02)。当初は各社コーポレートカラー(東大ブルー・Yahoo! レッド・LINE グリーン・アトラエ黒)+ 凡例だったが、ページ全体の色数が多くうるさく見えるため廃止 |
| 15 | 動画セクションの背景 | 白(通常セクション) | 決定済み(2026-12-02)。当初はヒーローと同じダーク帯だったが、ページ中央で最も目立ち研究者ページとしての重心がずれるため廃止。重複していた「YouTube チャンネルを見る」ボタンも削除。YouTube アイコンの赤は残す |
| 16 | ヒーローの構成 | 名前・肩書き・所属・紹介文・ボタン・写真のみ | 決定済み(2026-12-02)。キャッチコピー(#1・#2)も廃止。背景の二部グラフ・ドット、写真裏のアンバーの板と影、キャッチコピー末尾の四角、Latest バッジを廃止。数字スタット 3 つはいったん趣味・特技セクションの末尾へ移したのち、#17 で削除 |
| 17 | 数字スタット | なし | 決定済み(2026-12-02)。ジャグリング歴・JR全線完乗・訪問済み市区町村の 3 つを削除。鉄道の実績は趣味本文に書く(2026年11月に私鉄を含む全鉄道を完乗、と本文を更新済み) |
| 18 | 路線図の乗換駅マーク | なし | 決定済み(2026-12-02)。アトラエの駅を二重丸(`is-transfer`)にしていたが、意味が伝わりにくいため廃止し、ほかの駅と同じ〇にする |
| 19 | ページの分割 | `/` = クリエイター向け、`/research/` = 研究者向け | 決定済み(2026-12-02)。読者が違うためパスで分ける。クリエイター側のヒーローは名前・ボタン(依頼・YouTube・note)・写真・研究ページへのリンクのみで、肩書き・キャッチコピー・数字は置かない。クリエイター側: 01 動画編集 / 02 note / 03 趣味・特技 / 04 お知らせ / 05 連絡先。研究者側: 01 自己紹介 / 02 スキル / 03 学歴・職歴 / 04 お知らせ / 05 連絡先(従来のヒーローをそのまま使う)。スキルの動画編集カードは 2 列グリッドを埋めるため研究者側に残す |
| 20 | note | https://note.com/hinayuki_travel | 決定済み(2026-12-02)。毎日更新を目指しているためサイトに記事一覧は持たず、連載の前書き(#0 はじめに)を例として 1 本だけ載せ、続きは note に誘導する(記事が増えてもサイトの更新は不要) |

Step 11 関連(#6〜#13)と #14〜#20 はすべて決定済み。残る未確定事項はない。

路線図の色は §1-1 のとおりグレー 1 色で決定済み(#14)。

---

## 5. 作業の進め方(推奨)

1. ブランチを切る(例: `design-renewal`)。
2. Step 1 → 2 → 3 の順に `index.html` と `css/style.css` を変更し、都度ブラウザで確認。
3. Step 4 〜 8 を進める。
4. Step 9 で `en/index.html` に反映。
5. Step 10 のチェックリストを全部埋める。
6. Step 11(動画編集セクション)は文言・宛先・代表動画がすべて確定済みなので、そのまま実装できる。JA → EN の順で入れ、11-5 の QA を埋める。
7. コミットメッセージは既存の慣例に合わせて日本語・1 行・句点終わり(例: `ヒーローをダーク配色に刷新し、数字スタットを追加する。`)。Step ごとにコミットを分けると差分が追いやすい。
