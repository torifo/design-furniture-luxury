# VELA — design-furniture-luxury Spec

**Status:** Approved  
**Author:** torifo  
**Created:** 2026-05-19  
**Updated:** 2026-12-24

---

## 1. Overview

### Problem Statement
ラグジュアリー家具の購買層（40〜60代、高所得）が訪れる店舗サイトは「カタログ的に商品を並べる」か「ミニマルすぎて素材の価値が伝わらない」かに分かれており、美術館のように一点一点を丁寧に見せる体験を提供するサイトが少ない。

### Goal
「VELA」という架空のラグジュアリー家具ブランドのランディングページを実装し、Chapter形式（製品1点＝1画面）という構造で「急がずに選ぶ」購買体験を設計する。

### Non-Goals
- カート・決済機能
- CMS連携
- ローダー・マーキー・grain overlay・カスタムカーソル（HVILEとの差別化）

### Background
- VELAは架空ブランド。実在のブランド・商品ではない
- `design-furniture-luxury` リポジトリ予定
- HVILEとの比較：同じ家具カテゴリでペルソナ・構造・美学がどれだけ変わるかを検証

---

## 2. User Stories

| ID | Persona | Want to | So that |
|----|---------|---------|---------|
| US-01 | ラグジュアリー層 (40–60代) | 一度に1製品だけを見たい | 比較ではなく「この椅子が自分に必要か」を深く考えられる |
| US-02 | 同上 | 素材・寸法・製作期間を一画面で確認したい | カタログを別途見る必要がない |
| US-03 | 同上 | 問い合わせを気軽にできる形式で送りたい | 購入意思が固まった瞬間にアクションを取れる |
| US-04 | 同上 | どのデバイスでも格調高い体験を得たい | PCでもモバイルでもブランドへの信頼が維持される |

### Acceptance Criteria (EARS notation)

**US-01: Chapter形式スクロール**
- WHEN ページを開いた THEN 題字の下に、最初の製品の写真がのぞく
- WHEN PCでページをスクロールした THEN 各製品セクションが、頭の帯を引いた画面の高さ（100svh − 72px）以上になり、1画面に1製品が収まる
- WHEN 右端の目盛りをクリックした THEN 対応するChapterへスムーズスクロールする
- WHEN 次のChapterの頭が画面の中央を越えた THEN 針が次の目盛りにはまり、章の番号がめくれる

**US-02: 製品スペック表示**
- WHEN Chapterが表示された THEN 素材・仕上げ・サイズ・リードタイムの4項目が、どの幅でも2×2グリッドで表示される
- WHEN 製品画像にホバーした THEN scale 1.03のズームが1.2s easeで実行される

**US-03: Enquireフォーム**
- WHEN ChapterのEnquireを押した THEN フォームへ移り、その製品が選ばれている
- WHEN フォームを送信した THEN バリデーションが実行され（名前・メール必須）、架空の店のため送られないことを伝える文が表示される

**US-04: モバイル対応**
- WHEN 360px幅で閲覧した THEN 頭の帯が店名とメニューボタンの1行になり、Chapter画像とテキストが縦積みになる
- WHEN 900px未満で閲覧した THEN 章の目印は、頭の帯の下の線の上を動く短い金の針になる

---

## 3. Functional Requirements

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-01 | イントロ画面：中央大型ブランド名 + フェードイン | P0 | ローダーなし。高さは画面より24rem（スマホ17rem）短くし、最初の写真をのぞかせる |
| FR-02 | 章の目印（6つの目盛りと、いまの章にはまる金の針・番号） | P0 | 900px以上は右端、未満は頭の帯の下の線 |
| FR-03 | Chapter形式製品セクション（画面1枚の高さ、画像60%/テキスト40%交互） | P0 | 3製品分 |
| FR-04 | 製品スペック2×2グリッド | P0 | 素材・仕上げ・サイズ・リードタイム |
| FR-05 | Enquire CTAボタン（各Chapter） | P0 | ページ内スクロール→フォームへ |
| FR-06 | ブランド引用セクション（全画面ダーク背景、中央イタリック） | P1 | |
| FR-07 | ストーリーセクション（2段組テキスト、max-width 860px） | P1 | 見出しと左端をそろえる |
| FR-08 | デュオ画像セクション（素材の見本+工房の道具、2分割） | P1 | |
| FR-09 | Enquireフォーム（名前・メール・製品・時期・相談内容） | P0 | |
| FR-10 | スクロールリビール（opacity + translate、0.8s ease） | P1 | Chapterの文だけ。開いたときに画面より下にあるものだけ隠す |
| FR-11 | モバイル対応 | P0 | 360px基準（320pxでもはみ出さない） |

---

## 4. Architecture

### Page Structure

```
index.html
├── a.skip                # 「本文へ」（選んだときだけ出る）
├── header.top-nav        # 頭の帯（店名・#site-menu のリンク。900px未満はメニューで開く）
├── nav.side-nav          # 右端の章の目印（900px以上）
├── section.intro         # イントロ（中央タイポ、下に最初の写真がのぞく）
├── section.chapter       # Chapter 01（60/40分割）
├── section.chapter.reverse # Chapter 02（40/60分割）
├── section.chapter       # Chapter 03
├── section.quote-section # ダーク引用（100svh）
├── section.story-section # ブランドストーリー（2段組）
├── div.duo-section       # 2分割画像（素材・工房）
├── section.material-board # 素材の一覧（石・木・金属）
├── section.enquire-section # Enquireフォーム
└── footer                # 3要素1行（店名・習作の断り・先頭へ）
```

### Component Responsibilities

| Component | Responsibility |
|-----------|---------------|
| side-nav・needle | ページ位置の可視化。スクロールのたびに、章の頭の位置から針の場所を決める |
| .chapter | 1製品1画面。画像とスペック情報の並置 |
| .quote-section | ダーク反転でリズムを作る |
| .enquire-section | 受注制作のための問い合わせ起点 |

### Key Design Decisions

| Decision | Chosen | Rationale | Rejected alternatives |
|----------|--------|-----------|----------------------|
| レイアウト | Chapter（1製品1画面） | 「比較」ではなく「対話」させる体験 | 商品グリッド（カタログ的すぎる） |
| ローダー | なし | 即座に内容へ。待機は体験を損なう | あり（ARCH/HVILEと被る） |
| マーキー | なし | 急かす印象を与える | あり（ラグジュアリーに合わない） |
| grain/cursor | なし | 最小限の手数でプレミアム感を出す | あり（装飾過多） |
| ナビ | 右端の目盛りと針＋頭の帯のリンク3つ | 読書のしおり的体験。針は章を読み進むと次へ少し傾き、境を越えるとはまる | 点が縦棒に変わるだけの目印（どこまで読んだか伝わらない） |
| 最初の画面 | 題字＋最初の製品の写真の上側 | 余白を保ったまま、家具の店だと一目で分かる | 題字だけの全画面（何の店か伝わらない） |
| 写真 | 製品ごとに、素材と形が合う一点だけの写真 | 章の文を写真で確かめられる | 部屋全体の写真（どれが製品か分からない） |
| CTA | アウトラインボタン（hover反転） | 押し売りしない品格 | 塗りつぶし（攻撃的） |

---

## 5. Design System

### Color Palette
```css
--bg:       #FAFAF8;   /* ニュートラルウォームホワイト */
--sand:     #F2EEE8;   /* 素材の一覧の地 */
--fg:       #141210;   /* リッチブラック */
--dark:     #171411;   /* 引用の地 */
--muted:    #6A625B;   /* 本文と添え書きの文字（地に対して5.7:1） */
--gold-ink: #80612F;   /* 金の文字・ボタン（5.5:1） */
--gold:     #B8945A;   /* 飾りの金：針・枠・下線。文字には使わない */
--border:   #E5DED5;   /* サトルライン。文字には使わない */
```

### Typography
```css
--font-serif: 'Playfair Display', Georgia, serif;
--font-sans:  'Jost', sans-serif;
```
- Google Fonts: `Playfair Display:ital,wght@0,400;1,400` + `Jost:wght@300;400`。最初の描画を止めないよう `media="print"` で読み、届いたら `all` に替える
- 日本語の段落は `word-break: keep-all` にし、文節に `<wbr>` を入れて折る

### Motion
```css
--ease:   cubic-bezier(.4, 0, .2, 1);       /* 写真・現れる演出 */
--out:    cubic-bezier(.16, 1, .3, 1);      /* メニュー・下線・目盛り */
--spring: cubic-bezier(.3, 1.45, .5, 1);    /* 針が目盛りにはまる */
/* image hover: scale 1.03, 1.2s */
/* reveal: opacity + translate 16px, .8s */
/* needle: translate .35s、番号 .26s、針の伸び縮み .3s */
```

---

## 9. Testing Strategy (Visual QA)

| Layer | Scenarios |
|-------|-----------|
| Desktop (1280px) | 章の目印・Chapter 60/40切り替え・hover zoom |
| Tablet (768px) | 縦積み・メニュー・フォーム2列 |
| Mobile (360px) | 頭の帯1行・メニューの開閉（指・Esc・キー）・帯の下の針・フォーム操作 |
| Enquireフォーム | 章から移ったときの製品・バリデーション動作・送信後の文 |
| 章の目印 | Chapter切り替え時に針と番号が変わる・動きを減らす設定では傾かず目盛りへ直接移る |

---

## 10. Implementation Notes

- 高さは `svh` で決める（モバイルアドレスバー対応）。Chapterは `min-height: calc(100svh - var(--head))`、`scroll-padding-top` は帯の高さと同じ
- 写真は枠（`position: relative; overflow: hidden`）の中に `position: absolute; inset: 0; object-fit: cover` で敷く。写真の大きさが章の高さを押し広げない
- `.chapter.reverse` は `grid-template-columns: 2fr 3fr` かつ画像側の `order` を1に
- 章の区切り線は `box-shadow: 0 -1px` で1px上に引く。章の頭で止まったときに帯の線と重なり、2本に見えない
- 針の場所は `--at`（0〜5の章の番号 ± 最大.16の傾き）で渡し、PCは縦、スマホは横の `translate` に使う
- フォームバリデーションはHTML5 `required` 属性 + JS `.checkValidity()`

---

## ボタンと配置の決まり（2026-12）

| 項目 | 決まり |
|------|--------|
| ボタンの大きさ | 標準＝文字16px（Enquire・Send enquiry）、小＝文字14px（Menu）。高さはどちらも46px |
| 太さ・角丸 | 400・0 |
| ボタンの見た目 | 標準は金の枠と金の文字で、触れると `--gold-ink` で塗る。小（Menu）は枠なし。塗りの主ボタンは置かない |
| ボタンの幅 | 標準は600px未満で幅いっぱい（仕様の表と両端がそろう）、600px以上は文字の幅 |
| 頭の帯 | 高さ64px（900px以上は72px）、地は `--bg`。900px未満は店名とMenuの1行、リンク3つは `popover` で開く |
| 左右の余白 | `--edge`＝`clamp(1.5rem,5vw,5rem)`。帯・見出し・文・表・フォーム・フッターの左端がそろう |
| 節の間隔 | `--sec`＝4.5rem（900px未満）／8rem（900px以上） |
| 文字の色 | 本文 `--fg`・`--muted`、金の文字 `--gold-ink`。`--gold` と `--border` は飾りだけ |
| 文字の大きさ | 段落16px、仕様の値15px、帯のリンク・題字の下の一文14px、小さな見出し13px、章の番号12px |
| この店らしい動き | 章の目印の針。手本は UI Moments の Detent Dial（読み進むと次の目盛りへ少し傾き、境を越えるとはまって番号がめくれる） |
