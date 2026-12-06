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

5次方程式には一般的な代数的な解の公式が存在しないことが証明されている。しかし、特殊関数などの級数を用いることによって、解析解によって解の公式を書くことは可能であることが知られており、ここではガウスの超幾何函数による解の公式(Kleinによる)を生成AIを活用して生成した。プライベートレポジトリ内ではTeXコードが解として妥当であることの検証ができているが、PDFに書かれた解の直接的な検証は今後の課題である。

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
