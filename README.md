# Quintic formula (五次方程式の解の公式)

## 1. Overview for Engilish (AI generated)
While the Abel-Ruffini theorem proves that the general quintic equation

```math
a x^5 + b x^4 + c x^3 + d x^2 + e x + f = 0 \quad (a \neq 0)
```

cannot be solved using only elementary arithmetic operations and radicals, it **can** be solved in closed form using **Gauss's hypergeometric functions** ($`{}_2F_1`$), following Felix Klein's icosahedral theory.

This repository provides:
1. **Fully Inlined LaTeX Formula:** An explicit closed-form expression for the roots written solely in terms of the original coefficients ($`a, \dots, f`$), radicals, and $`{}_2F_1`$, without any intermediate variables.
2. **Compiled PDF Documents:** Chunked PDF files of the expanded formula.

## 2. Acknowledgments and License for Engilish (AI generated)
The specifications, Python code, and LaTeX formulas in this repository were generated using AI (Gemini / Antigravity) under human architectural design and verified against high-precision numerical root-finding (`mpmath`). Released under the **MIT License**.

## 3. 日本語による解説

### 概要

5次方程式

```math
a x^5 + b x^4 + c x^3 + d x^2 + e x + f = 0 \quad (a \neq 0)

```

の解の公式を、ガウスの超幾何函数と元の係数のみで書き下したものである。

### 背景

5次方程式には一般的な代数的な解の公式が存在しないことが証明されている。しかし、特殊関数などの級数を用いることによって、解析的な解の公式を書くことは可能であることが知られており、ここではガウスの超幾何函数による解の公式(Kleinによる)を、生成AIである Gemini 4 Neon および Gemini 4 Hydrogen を活用して生成した。

### 内容

* ここでは解の公式のみ(PDF, TeX)を置いている。

### 作成方法

* 別のプライベートレポジトリ内で作成過程を残している。PythonコードによりTeXファイルを作成させ、それをPDFに変換している。
* 別のプライベートレポジトリ内では、検証も残している。TeXコードが解として妥当であることの検証はできている。
* PDFに書かれた解の直接的な検証(OCRにての読み取り)や、数学的な手続きの詳細理解は今後の課題である。

### ファイル構成

以下の通りである。ただし、GitHubに置けるファイル容量の都合上、TeX形式、PDF形式とも分割されているため、まとめる場合は結合が必要である。

```text
project-root/
├── pdf/
│   └── *.pdf               # PDF 形式の解の公式
├── tex/
│   └── *.tex               # TeX 形式の解の公式
├── LICENSE                 # ライセンスファイル（MIT）
└── README.md               # 本解説
```

## 4. バージョン履歴(ここでのみ管理)
* 2026/11/30: 1.0.0 作成しました。
* 2026/12/06: 1.1.0 解の配置を整えました。

## 5. 補足：3次方程式の解の公式について

* 応用上、3次方程式の解の公式は知っておいても良い部類に入るため、紹介していく予定である。
* 3次方程式

```math
ax^3 +bx^2 +cx +d =0\quad (a \neq 0)
```

の解の公式は、

```math
\begin{eqnarray}
x&=&-\dfrac{b}{3a}-\sqrt[3]{\dfrac{2b^3 -9abc +27a^2 d}{54a^3} +\sqrt{\left( \dfrac{2b^3 -9abc +27a^2 d}{54a^3}\right)^2 -\left( \dfrac{b^2 -3ac}{9a^2}\right)^3}}\nonumber\\&&
-\sqrt[3]{\dfrac{2b^3 -9abc +27a^2 d}{54a^3} -\sqrt{\left( \dfrac{2b^3 -9abc +27a^2 d}{54a^3}\right)^2 -\left( \dfrac{b^2 -3ac}{9a^2}\right)^3}}, \nonumber\\
&&-\dfrac{b}{3a}-\dfrac{-1+\sqrt{3}i}{2}\sqrt[3]{\dfrac{2b^3 -9abc +27a^2 d}{54a^3} +\sqrt{\left( \dfrac{2b^3 -9abc +27a^2 d}{54a^3}\right)^2 -\left( \dfrac{b^2 -3ac}{9a^2}\right)^3}}\nonumber\\&& -\dfrac{-1-\sqrt{3}i}{2}\sqrt[3]{\dfrac{2b^3 -9abc +27a^2 d}{54a^3} -\sqrt{\left( \dfrac{2b^3 -9abc +27a^2 d}{54a^3}\right)^2 -\left( \dfrac{b^2 -3ac}{9a^2}\right)^3}}, \nonumber\\
&&-\dfrac{b}{3a}-\dfrac{-1-\sqrt{3}i}{2}\sqrt[3]{\dfrac{2b^3 -9abc +27a^2 d}{54a^3} +\sqrt{\left( \dfrac{2b^3 -9abc +27a^2 d}{54a^3}\right)^2 -\left( \dfrac{b^2 -3ac}{9a^2}\right)^3}}\nonumber\\&& -\dfrac{-1+\sqrt{3}i}{2}\sqrt[3]{\dfrac{2b^3 -9abc +27a^2 d}{54a^3} -\sqrt{\left( \dfrac{2b^3 -9abc +27a^2 d}{54a^3}\right)^2 -\left( \dfrac{b^2 -3ac}{9a^2}\right)^3}} \nonumber
\end{eqnarray}
```

あるいは

```math
\begin{eqnarray}
x=-\dfrac{b}{3a}-\dfrac{2\sqrt{b^2 -3ac}}{3a} \cos \left\{ \dfrac{1}{3}\cos^{-1} \dfrac{2b^3 -9abc +27a^2 d}{2(b^2 -3ac)\sqrt{b^2 -3ac}} +\dfrac{2}{3}n\pi \right\} \ \ \ (n=0,1,2) \nonumber
\end{eqnarray}
```

である。ただし、逆三角関数の表記の慣例に従って、余弦関数の逆関数を $`\cos ^{-1}`$ と表記している。

* 前者はよく知られており、2次方程式の延長の方法により導かれる、いわゆる代数的な解の公式である。Niccolò Fontana らによって主な部分が導出され Gerolamo Cardano の **"Artis magnae"** により知られている。
* 後者は **"Vietaの公式"** と呼ばれる表記で、前者から変形して導出できる。平方根の中身が負であることを想定し、ド・モアブルの公式を用い前者の立方根を開くことで形式的には導かれる。こちらは、三角関数と逆三角関数を用いているため代数的とはいえないが、短く書けているため覚えるのに便利である。機械系の教科書にもみられるものである。なお、よく知られている導出は3倍角の公式からのものであるが、それでは前者と等価であることが分かりにくい。

