# Quintic formula (五次方程式の解の公式)

## 1. Overview for English (AI generated)
While the Abel–Ruffini theorem proves that the general quintic equation

```math
a x^5 + b x^4 + c x^3 + d x^2 + e x + f = 0 \quad (a \neq 0)
```

cannot be solved using only elementary arithmetic operations and radicals, it **can** be solved in closed form using **Gauss's hypergeometric functions** ($`{}_2F_1`$), following Felix Klein's icosahedral theory.

Here, Gauss's hypergeometric function $`{}_2F_1(\alpha, \beta; \gamma; z)`$ is defined for $`\vert{}z\vert{} < 1`$ by the power series

```math
{}_2F_1(\alpha, \beta; \gamma; z) = \sum_{n=0}^{\infty} \frac{(\alpha)_n (\beta)_n}{(\gamma)_n} \frac{z^n}{n!} = 1 + \frac{\alpha\beta}{\gamma} z + \frac{\alpha(\alpha+1)\beta(\beta+1)}{\gamma(\gamma+1)} \frac{z^2}{2!} + \cdots \quad (\gamma \notin \{0, -1, -2, \dots\}),
```

where $`(q)_n`$ denotes the rising Pochhammer symbol:

```math
(q)_n = \begin{cases} 1 & (n = 0), \\ q(q+1)\cdots(q+n-1) & (n \ge 1), \end{cases}
```

and is extended to the rest of the complex plane (with a branch cut along $`[1, \infty)`$) by analytic continuation.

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

　5次方程式には一般的な代数的な解の公式が存在しないことが証明されている。しかし、特殊関数などの級数を用いることによって、解析的な解の公式を書くことは可能であることが知られており、ヤコビの楕円関数によるもの、本形式によるものなどいくつかのバリエーションが知られている。その表記としては、解と係数の間に新しい変数を定義して、解の構造がよく分かるよう書かれたものが多い。しかし、2026年時点で日本の中学生・高校生が学ぶ2次方程式の解の公式は、2次係数から定数項までを $` (a,b,c) `$ の文字とするものであり、それら以外に変数を定義せずに書かれるもの、いわゆる$` a x^2 + b x + c = 0 \quad (a \neq 0) `$ の解 $`x = \frac{-b \pm \sqrt{b^2 -4ac}}{2a}`$ である。この延長として納得の行く形式で5次方程式の解の公式を書き下したい。
 
 　ここでは、水素原子のシュレディンガー方程式を解く際に登場するルジャンドルの陪多項式やヤコビの多項式もほぼ含む、ガウスの超幾何函数($`{}_2F_1`$、定義は1節を参照のこと)による解の公式(Klein、Nashによる)を、元の係数 $` (a,b,c,d,e,f) `$ のみで、生成AIである Gemini 4 Neon および Gemini 4 Hydrogen を活用して書き下した。この表記は、検討当初は書き切れるか怪しいと予想されたほど長大になり、構造の把握も困難になるが、表記は明快である。従って、中高生、理科大学生の多くにとっても納得されやすいだろうと考えている。この表記自体に数学的な新しさは無く、実用性も無いと思うが...

### 内容

* ここでは解の公式のみ(PDF, TeX)を置いている。
* 元の係数$`(a,b,c,d,e,f)`$、四則演算、冪乗と冪乗根、超幾何関数 $`{}_2F_1`$ のみで書かれている。
* 文量にして2000万字、100 MBを超えている。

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

* 応用上、3次方程式の解の公式は知っておいても良い部類に入るため、以下にて紹介していく。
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

* 前者はよく知られており、2次方程式の延長の方法により導かれる、いわゆる代数的な解の公式である。Niccolò Fontana、Scipione del Ferro によって主な部分が見出されたことが Gerolamo Cardano の **"Artis magnae"** (1545)により後世に知られている。余談であるが、 Cardano の弟子 Ludovico Ferrari によって4次方程式の解の公式が導かれ、それも "Artis magnae" に記されている。

* 前者の表記による3次方程式の解の公式については René Descartes (デカルト)の有名な "方法序説" でそれらしいことが言及されている。同じくデカルトの "幾何学" (1637)では引用され、数式として書かれている。ちなみに当時は図形で議論するのが普通の時代であり、デカルトは中学生が学ぶ、いわゆる現在の「デカルト座標」や「数式」を用いた最初期の人物とされる。
  
* 後者は **"Vietaの公式"** と呼ばれる表記で、前者から変形して導出できる。平方根の中身が負であることを想定し、ド・モアブルの公式を用い前者の立方根を開くことで形式的には導かれる。こちらは、三角関数と逆三角関数を用いているため代数的とはいえないが、短く書けているため覚えるのに便利である。機械系の教科書にもみられるものである。なお、よく知られている導出は3倍角の公式からのものであるが、それでは前者と等価であることが分かりにくい。

