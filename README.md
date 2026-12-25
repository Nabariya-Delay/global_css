```
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/Nabariya-Delay/global_css@v1.0.0/utility.css"/>
```

# Global CSS Utilities

HTMLの `data-*` 属性を利用して、マージン、パディング、サイズ、文字、レイアウトなどを直接指定するユーティリティCSS。

CSSの `attr()` を利用しているため、数値ごとにクラスを定義する必要がなく、JavaScriptも不要。

## 1. 導入方法

HTMLの `head` 内でグローバルCSSを読み込む。

```html
<link rel="stylesheet" href="global.css" />
```

## 2. 基本的な使い方

HTML要素に属性と数値を記述する。

```html
<div data-m="16" data-p="24">Content</div>
```

上記は以下のCSSと同等。

```css
margin: 16px;
padding: 24px;
```

複数の属性を同時に指定できる。単位は属性ごとに定義されているため、数値のみを記述する。

## 3. 属性一覧

### Margin — 外側の余白

| 属性      | CSSプロパティ | 単位 |
| --------- | ------------- | ---- |
| `data-m`  | margin        | px   |
| `data-mx` | margin-inline | px   |
| `data-my` | margin-block  | px   |
| `data-mt` | margin-top    | px   |
| `data-mr` | margin-right  | px   |
| `data-mb` | margin-bottom | px   |
| `data-ml` | margin-left   | px   |

```html
<div data-mx="16" data-mt="32"></div>
```

通常の横書きでは `mx` が左右、`my` が上下の余白を指定する。

### Padding — 内側の余白

| 属性      | CSSプロパティ  | 単位 |
| --------- | -------------- | ---- |
| `data-p`  | padding        | px   |
| `data-px` | padding-inline | px   |
| `data-py` | padding-block  | px   |
| `data-pt` | padding-top    | px   |
| `data-pr` | padding-right  | px   |
| `data-pb` | padding-bottom | px   |
| `data-pl` | padding-left   | px   |

```html
<div data-px="32" data-py="16"></div>
```

### Gap — 要素間の間隔

| 属性        | CSSプロパティ | 単位 |
| ----------- | ------------- | ---- |
| `data-gap`  | gap           | px   |
| `data-gapx` | column-gap    | px   |
| `data-gapy` | row-gap       | px   |

```html
<div class="grid" data-gapx="16" data-gapy="32">...</div>
```

### Size — 幅・高さ

| 属性        | CSSプロパティ | 単位 |
| ----------- | ------------- | ---- |
| `data-w`    | width         | px   |
| `data-h`    | height        | px   |
| `data-minw` | min-width     | px   |
| `data-minh` | min-height    | px   |
| `data-maxw` | max-width     | px   |
| `data-maxh` | max-height    | px   |
| `data-wp`   | width         | %    |
| `data-hp`   | height        | %    |

```html
<div data-wp="100" data-maxw="1200"></div>
```

### Position — 位置

| 属性          | CSSプロパティ | 単位 |
| ------------- | ------------- | ---- |
| `data-top`    | top           | px   |
| `data-right`  | right         | px   |
| `data-bottom` | bottom        | px   |
| `data-left`   | left          | px   |
| `data-inset`  | inset         | px   |
| `data-z`      | z-index       | 整数 |

```html
<div data-top="16" data-right="24" data-z="10"></div>
```

位置指定に必要な `position` は別途指定する。

### Typography — 文字

| 属性      | CSSプロパティ  | 単位 |
| --------- | -------------- | ---- |
| `data-fs` | font-size      | px   |
| `data-fw` | font-weight    | なし |
| `data-lh` | line-height    | なし |
| `data-ls` | letter-spacing | px   |

```html
<p data-fs="16" data-fw="400" data-lh="1.8" data-ls="0.5">Typography</p>
```

### Border — 境界線・角丸

| 属性        | CSSプロパティ              | 単位 |
| ----------- | -------------------------- | ---- |
| `data-bw`   | border-width               | px   |
| `data-br`   | border-radius              | px   |
| `data-brtl` | border-top-left-radius     | px   |
| `data-brtr` | border-top-right-radius    | px   |
| `data-brbl` | border-bottom-left-radius  | px   |
| `data-brbr` | border-bottom-right-radius | px   |

```html
<div data-br="16"></div>
```

特定の角のみ丸くする場合：

```html
<div data-brtl="16" data-brbr="16"></div>
```

境界線を表示するには `border-style` などを別途指定する。

### Flex — フレックスボックス

| 属性          | CSSプロパティ | 単位 |
| ------------- | ------------- | ---- |
| `data-grow`   | flex-grow     | なし |
| `data-shrink` | flex-shrink   | なし |
| `data-basis`  | flex-basis    | px   |
| `data-order`  | order         | 整数 |

```html
<div class="flex">
    <div data-grow="1">A</div>
    <div data-grow="2">B</div>
</div>
```

### Grid — グリッドレイアウト

| 属性           | 機能           | 単位     |
| -------------- | -------------- | -------- |
| `data-cols`    | 均等な列の数   | 正の整数 |
| `data-rows`    | 均等な行の数   | 正の整数 |
| `data-colspan` | 占有する列の数 | 正の整数 |
| `data-rowspan` | 占有する行の数 | 正の整数 |

```html
<div class="grid" data-cols="3" data-gap="16">
    <div data-colspan="2">A</div>
    <div>B</div>
    <div>C</div>
</div>
```

### Transform — 変形

| 属性          | CSSプロパティ | 単位 |
| ------------- | ------------- | ---- |
| `data-rotate` | rotate        | deg  |
| `data-scale`  | scale         | なし |

```html
<div data-rotate="45" data-scale="1.2"></div>
```

### Appearance — 外観

| 属性           | CSSプロパティ | 単位         |
| -------------- | ------------- | ------------ |
| `data-opacity` | opacity       | なし（0〜1） |

```html
<div data-opacity="0.5"></div>
```

## 4. 数値の指定

### 整数

```html
<div data-m="16"></div>
```

### 小数

```html
<div data-m="12.5"></div>
```

### 負数

```html
<div data-mt="-16"></div>
```

負数はmargin、位置指定、回転など、CSSの仕様上負数を許容するプロパティで使用できる。

### ゼロ

```html
<div data-m="0" data-p="0"></div>
```

### パーセント

```html
<div data-wp="50"></div>
```

単位は属性側で定義されているため、`16px` や `50%` ではなく、数値のみを記述する。

## 5. 複数指定時の優先順位

```html
<div data-m="16" data-mt="32"></div>
```

上記は通常、以下の指定と同等になる。

```css
margin: 16px;
margin-top: 32px;
```

HTMLに記述する属性の順番は優先順位に影響しない。優先順位はCSS側の記述順、詳細度、カスケードなどによって決まる。

グローバルCSSでは、全方向、二方向、一方向の順番で定義している。

## 6. 実装例

### カード

```html
<article data-w="320" data-p="24" data-br="12">
    <h2 data-fs="24" data-mb="16">Title</h2>
    <p data-fs="14" data-lh="1.6">Description</p>
</article>
```

### コンテナ

```html
<main data-wp="100" data-maxw="1200" data-px="24">Content</main>
```

### グリッド

```html
<section class="grid" data-cols="3" data-gap="24">
    <article data-p="16">A</article>
    <article data-p="16">B</article>
    <article data-p="16">C</article>
</section>
```

## 7. 補足・制約

- `display: flex` や `display: grid` は別途指定する。
- `flex`、`grid` クラスは使用例であり、別途CSSで定義する必要がある。
- 属性に `auto`、`calc()`、`clamp()` などは指定できない。
- `data-m="16 24"` のような複数値の指定には対応していない。
- メディアクエリによる属性値の切り替えには対応していない。
- 数値が不正な場合、そのCSS宣言は有効な値として適用されない。
- 通常のCSSと併用できる。

## 8. ブラウザ対応

本ユーティリティは、`content` 以外のプロパティで利用できる拡張されたCSS `attr()` を使用している。

古いブラウザでは動作しない可能性があるため、公開前に対象ブラウザで動作を確認すること。

参考資料：[MDN — attr()](https://developer.mozilla.org/ja/docs/Web/CSS/attr)

## 9. 属性の追加方法

新しい属性は以下の形式で追加できる。

```css
[data-name] {
    property: attr(data-name px);
}
```

単位による書き分け：

```css
/* ピクセル */
attr(data-name px)

/* パーセント */
attr(data-name %)

/* 角度 */
attr(data-name deg)

/* 単位なしの数値 */
attr(data-name type(<number>))

/* 整数 */
attr(data-name type(<integer>))
```

必要なプロパティのみを追加し、用途に合わせてグローバルCSSを拡張する。
