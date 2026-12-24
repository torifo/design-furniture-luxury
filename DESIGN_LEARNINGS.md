# VELA Design Learnings

## 目的

ラグジュアリー家具ペルソナ（40–60代、富裕層）は「比較」ではなく「対話」を求める。VELAでは、1製品1章（Chapter形式）という構造によって「急がずに選ぶ」体験を設計した。

VELAは架空ブランドであり、実在の店舗・商品ではない。

---

## このペルソナで捨てたもの

| 捨てたもの | 理由 |
|-----------|------|
| ローダー | 待機はラグジュアリー体験を損なう |
| マーキー | 急かす印象を与える。品格に反する |
| grain overlay | 装飾を最小化することでプレミアム感を出す |
| カスタムカーソル | HVILEとの差別化。カーソルは無言のサービスが担う |
| 商品グリッド | 並列比較より一点集中。美術館のような体験を優先 |
| features strip | スペックは各Chapterに内包。別セクションとして切り出さない |

---

## レイアウト

```
イントロ（下に最初の写真がのぞく）→ Chapter 01（60/40）→ Chapter 02（40/60）→ Chapter 03（60/40）
→ 引用（100svh・ダーク）→ ストーリー（2段組）→ デュオ画像 → 素材の一覧 → Enquireフォーム
```

`grid-template-columns: 3fr 2fr` の交互配置が「雑誌見開き」感を作る。`.chapter.reverse` で向きを反転させることで、単調な反復を防ぎながらリズムを維持する。

---

## CSS

主要な判断:

```css
/* Chapter単位の全画面。頭の帯のぶんを引く */
.chapter {
  min-height: calc(100svh - var(--head));   /* svhでモバイルアドレスバー対応 */
  display: grid;
  grid-template-columns: 3fr 2fr;
  box-shadow: 0 -1px var(--border);  /* 唯一の区切り。章の頭で止まると帯の線に重なる */
}

/* Chapter番号は金の文字色、製品名はセリフ */
.chapter-no { color: var(--gold-ink); letter-spacing: .14em; }
h2          { font-family: var(--font-serif); font-weight: 400; font-size: clamp(3rem, 7vw, 7rem); }

/* CTAはアウトライン。hover反転で品格を維持しながら行動を促す */
.btn {
  border: 1px solid var(--gold);
  color: var(--gold-ink);
  transition: background-color .25s, color .25s, border-color .25s, scale .1s;
}
.btn:hover { background-color: var(--gold-ink); border-color: var(--gold-ink); color: var(--bg); }
```

`1px solid var(--border)` がVELAの設計言語。線が多いほど区切りが強調され、ラグジュアリー感が薄れる。

---

## フォント

- Display: `Playfair Display weight 400 / italic` — 古典的な品格。ハイエンドの「時代を超える」感覚
- Body: `Jost weight 300/400` — Outfitより細く、Cormorant Garamondより現代的

Playfair Displayは題字・見出し・引用と、スマホのメニューだけに使用。本文には入れない。それがセリフの希少価値を維持する。

---

## 章の目印

```css
.side-nav a::before    { width: 4px; height: 4px; border-radius: 50%; background: var(--muted); }  /* 目盛り */
.side-nav .needle i    { width: 4px; height: 22px; background: var(--gold); }                      /* 針 */
.side-nav .needle      { translate: 0 calc(var(--at) * 44px); transition: translate .35s var(--spring); }
```

金の縦棒1本が目盛りの間を動く、読書のしおり的なUX。章を読み進むあいだは次の目盛りへ少しだけ傾き、次の章の頭が画面の中央を越えると、はまって番号がめくれる。写真や暗い面の上でも読めるよう、目盛りの下に本の小口の見出しのような細い紙を敷く。スマホでは同じ針を横にして、頭の帯の下の線の上を動かす。

---

## アニメーション

- イントロは `opacity 0 → 1`（0.9秒）だけ
- 画像hover: `scale(1.03)` を `1.2s ease`。即座に戻らない「重さ」を演出
- リビール: Chapterの文だけ、`opacity` と16pxの `translate` を `.8s ease` で。急がないブランドの性格
- 押せるものは150〜350ms。下線は左から伸び、ボタンは塗りに変わり、押すと0.97倍に沈む

---

## furniture シリーズとの対比

| 軸 | HVILE（nordic） | VELA（luxury） |
|----|----------------|----------------|
| 構造 | ヒーロー→グリッド→マーキー→ダーク→フッター | Chapter×3→引用→フォーム |
| 製品表示 | カードグリッド | 全画面Chapter |
| ローダー | あり | なし |
| マーキー | あり | なし |
| フォント | Cormorant Garamond | Playfair Display |
| アクセント | セージ #3A5537 | ゴールド #B8945A |
| grain | あり (0.025) | なし |
| カーソル | あり（ウォームドット） | なし |

---

## 2026-12 の見直し

- 題字だけの全画面は、余白としては美しくても何の店か伝わらない。高さを24rem（スマホ17rem）縮めて最初の写真をのぞかせると、余白を保ったまま家具の店になる。
- 金 `#B8945A` は白い地で2.7:1しかなく、文字には使えない。針・枠・下線は明るい金、文字は濃い金 `#80612F` と、最初から2つに分ける。
- 写真は「高級そうな部屋」ではなく、章の文に書いた素材（革と木、大理石と真鍮、艶のない黒い収納）が写った一点だけのものを選ぶ。文と写真が互いの裏付けになる。
- 動きは新しい部品を足さず、もともとある章の目印に付ける。位置を示す部品が動くと、飾りではなく案内になる。
- 固定した帯と章の線は、章の頭で止まったときに2本に見える。線は `box-shadow: 0 -1px` で1px上に引く。
