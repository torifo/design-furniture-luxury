# VELA — design-furniture-luxury

> **架空ブランド注記**: VELAは本デザイン研究のために作成した架空ブランドです。実在のブランド・店舗・商品ではありません。

---

## Overview

**furniture design research series** の「ラグジュアリー」ペルソナ作品。

ラグジュアリー家具の購買層（40〜60代、高所得）が求める「比較ではなく対話」という体験を、Chapter形式（製品1点 = 1全画面）で実現する。美術館のように、一点一点を急がずに見せる設計。

---

## Brand

| | |
|--|--|
| **Brand** | VELA |
| **Tagline** | Furniture for the Discerning Eye |
| **Aesthetic** | ラグジュアリー・アトリエ × ミュージアム体験 |
| **Target Persona** | 40–60代、高所得、家具を一生ものの投資として選ぶ |
| **Color** | Warm White `#FAFAF8` + Sand `#F2EEE8` + Dark `#171411` + Gold `#B8945A`（飾り）・`#80612F`（文字） |
| **Display Font** | Playfair Display |
| **Body Font** | Jost |

---

## Design Approach

従来の家具ECが採用する「商品グリッド」を一切使わない。代わりに：

- **最初の画面**: 題字の下に、最初の製品の写真をのぞかせる。余白を保ったまま、家具の店だと一目で伝える
- **Chapter形式**: 製品3点がそれぞれ画面1枚の高さを占有
- **60/40 split**: 画像とテキストが等価に並ぶ。見開き雑誌の参照。写真は、章の文の素材と形が合う一点だけのもの
- **Side chapter nav**: 右端の6つの目盛りと金の針。読み進むと次の目盛りへ少し傾き、章の境を越えるとはまって番号がめくれる。スマホでは頭の帯の下の線の上を動く
- **Enquire CTA**: カートではなく問い合わせ。受注制作ブランドのフロー

**排除したUI要素**: ローダー・マーキー・grain overlay・カスタムカーソル・featurestrip

---

## Tech

- Vanilla HTML / CSS / JS — single file (`index.html`)
- Google Fonts: [Playfair Display](https://fonts.google.com/specimen/Playfair+Display), [Jost](https://fonts.google.com/specimen/Jost)
- ビルドツール不要

## Local Development

```bash
open index.html
# または
python3 -m http.server 8080
```

---

## Install as a skill / スキルとして導入

This repo ships a cross-agent **`SKILL.md`** (open standard) usable by both Claude Code and Codex CLI as a design-reference skill. Link the repo into the agent's skills directory:

このリポジトリは Claude Code / Codex CLI 共通の **`SKILL.md`**（オープン標準）を同梱し、デザイン参照スキルとして使えます。

```bash
# Claude Code
ln -s "$(pwd)" ~/.claude/skills/design-furniture-luxury
# Codex CLI
ln -s "$(pwd)" ~/.codex/skills/design-furniture-luxury
```

Restart the agent; it is matched automatically by the skill's `description` (skill name: `design-furniture-luxury`). / エージェント再起動後、`description` に基づき自動マッチします。

## Series

このリポジトリは **furniture design research series** の一作です。

| Theme | Brand | Aesthetic | Persona | Site |
|-------|-------|-----------|---------|------|
| nordic | HVILE | 北欧オーガニック | 30–45代、素材重視の住まい手 | [design.furniture-nordic.riumu.net](https://design.furniture-nordic.riumu.net/) |
| **luxury** | **VELA** | **ラグジュアリー・アトリエ** | **40–60代、ラグジュアリー層** | [design.furniture-luxury.riumu.net](https://design.furniture-luxury.riumu.net/) |
| artisan | BURL | 職人工房・カタログ | 25–45代、クラフト志向 | [design.furniture-artisan.riumu.net](https://design.furniture-artisan.riumu.net/) |
| urban | BLOC | アーバン・グラフィック | 20–35代、都市生活者 | [design.furniture-urban.riumu.net](https://design.furniture-urban.riumu.net/) |

同一カテゴリ（家具）でも、ペルソナが変われば構造・美学・UIパターンがどれだけ変わるかを探る研究です。

## ライセンス

© 2026 torifo. All rights reserved.

無断での利用・改変・再配布はできません。

同梱の `SKILL.md` を手元のエージェントに読ませて、デザインの参考にすることはできます。

写真は Unsplash のもので、[Unsplash License](https://unsplash.com/license) に従います。
