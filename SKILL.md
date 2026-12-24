---
name: design-furniture-luxury
description: "furniture brand landing-page design study — 'luxury' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'luxury'-style furniture brand site aesthetic. Furniture for the Discerning Eye. furniture brandの「luxury」テーマLPのデザイン参照スキル。"
---

# design-furniture-luxury

A landing-page **design study** for a fictional **luxury**-theme furniture brand (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「luxury」テーマのfurniture brand LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'luxury'-style furniture brand site — match its palette, typography and layout discipline.
- **JP:** 「luxury」系のfurniture brandサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — the whole page in one file: markup, CSS (design tokens in `:root` at the top of `<style>`) and vanilla JS (end of `<body>`) / ページ全体。CSS の変数は `<style>` の先頭の `:root`、JS は末尾
- `spec.md` — design decisions, plus the button and layout rules / 設計の決定と、ボタンと配置の決まり
- `DESIGN_LEARNINGS.md` — why it looks this way, and what to carry over / この形にした理由と、次に効くこと
- `README.md` — brand context and series links / ブランドの背景とシリーズへのリンク

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### Overview
**furniture design research series** の「ラグジュアリー」ペルソナ作品。

ラグジュアリー家具の購買層（40〜60代、高所得）が求める「比較ではなく対話」という体験を、Chapter形式（製品1点 = 1全画面）で実現する。美術館のように、一点一点を急がずに見せる設計。

---

### Brand
| | |
|--|--|
| **Brand** | VELA |
| **Tagline** | Furniture for the Discerning Eye |
| **Aesthetic** | ラグジュアリー・アトリエ × ミュージアム体験 |
| **Target Persona** | 40–60代、高所得、家具を一生ものの投資として選ぶ |
| **Color** | Warm White `#FAFAF8` + Sand `#F2EEE8` + Dark `#171411` + Gold `#B8945A`（飾り）・`#80612F`（文字） |
| **Text colors** | 題字・見出し・値 `#141210`、本文と添え書き `#6A625B`、金の文字 `#80612F`、暗い地の上 `#E8DFD4`。飾りの金と細い線 `#E5DED5` は文字に使わない |
| **Display Font** | Playfair Display（400・400 italic） |
| **Body Font** | Jost（300・400。日本語は端末のゴシック） |
| **Buttons** | 標準16px（金の枠。600px未満は幅いっぱい）と小14px（文字だけの Menu）。高さ46px、太さ400、角丸0 |
| **Header & menu** | 固定の1行（64px、900px以上は72px）。900px未満は店名とMenu、リンク3つは `popover` で帯の下に開く |
| **Section rhythm** | 上下の余白は 4.5rem（900px未満）／8rem（900px以上）、左右は `clamp(1.5rem,5vw,5rem)` |

---

### Design Approach
従来の家具ECが採用する「商品グリッド」を一切使わない。代わりに：

- **最初の画面**: 題字の下に、最初の製品の写真をのぞかせる。余白を保ったまま、家具の店だと一目で伝える
- **Chapter形式**: 製品3点がそれぞれ画面1枚の高さを占有
- **60/40 split**: 画像とテキストが等価に並ぶ。見開き雑誌の参照。写真は、章の文の素材と形が合う一点だけのもの
- **Side chapter nav**: 右端の6つの目盛りと金の針。読み進むと次の目盛りへ少し傾き、章の境を越えるとはまって番号がめくれる。スマホでは頭の帯の下の線の上を動く
- **Enquire CTA**: カートではなく問い合わせ。受注制作ブランドのフロー

**排除したUI要素**: ローダー・マーキー・grain overlay・カスタムカーソル・featurestrip

---

## Tech / 技術
- Vanilla HTML / CSS / JS — single file (`index.html`)
- Google Fonts: [Playfair Display](https://fonts.google.com/specimen/Playfair+Display), [Jost](https://fonts.google.com/specimen/Jost)
- ビルドツール不要

## How to apply / 適用方法
1. Reuse the custom properties in `:root` (top of the `<style>` in `index.html`: color / type / spacing tokens) as the design-system base.
2. Copy `index.html` layout as the starting structure, then swap brand name and content.
3. Keep the palette, font pairing and layout discipline described above.

## 流用するときの決まり / Rules when reusing
- **題字だけで画面を埋めない / Never fill the first screen with the name alone.** 題字の節を画面より 24rem（スマホ 17rem）短くし、最初の製品の写真をのぞかせる。 / Let the first product photo rise into view below the wordmark.
- **金は2つに分ける / Two golds.** 明るい金は針・枠・下線だけ。文字は濃い金。白い地に明るい金の文字は 2.7:1 しかない。 / Light gold for the needle, borders and underlines; dark gold for text.
- **1章に1点 / One piece per chapter.** 写真は、章の文に書いた素材と形が写った一点だけのものを、本番の枠で切り抜いて見てから選ぶ。部屋全体の写真と、ロゴの写ったものは使わない。 / Match the photo to the stated materials; no room shots, no visible logos.
- **動きは章の目印に1か所だけ / Motion on the chapter marker only.** 針は次の目盛りへ最大 0.16 傾き、章の頭が画面の中央を越えたらばねの動きではまる。スマホでは横にして帯の下の線に載せる。動きを減らす設定では傾けない。 / The needle leans, then snaps; on phones it rides the header line.
- **左端を1本にそろえる / One left edge.** 帯・見出し・文・表・フォーム・フッターは同じ `--edge` から始める。中央に置くのは題字と引用だけ。 / Only the wordmark and the quote are centered.
- **日本語は文節で折る / Break Japanese by phrase.** 段落は `word-break:keep-all` にして `<wbr>` を入れる。見出しは欧文を `<br>` で2行に組む。 / `keep-all` plus `<wbr>`; English headings set in two lines.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
