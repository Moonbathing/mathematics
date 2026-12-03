# 线性代数知识体系

本目录从本次上传的 19 份课程 `.tex` 讲义中提炼知识，并与仓库已有的微积分、复分析体系建立交叉链接。它保存的是可持续扩展的数学知识正文，不是原始课件归档。

## 整理边界

- 以**数域、线性方程组、矩阵、向量组、抽象线性空间、线性变换、内积与谱理论**为主线。
- 定义、定理、推论、证明、适用条件、逆命题边界和反例尽量成体系保留。
- 讲义明确讲授的内容标为**课程讲义正文**；为衔接知识而补写的证明、推论或交叉联系标为**整理推导**；此前对话中涉及、但不在本次讲义中的内容标为**既有对话补充**。
- 课件中可确认的笔误或条件遗漏会显式列出，不悄悄改写成“原文如此”。
- 讲义中标星的极小多项式、Cayley–Hamilton 等内容保留为拓展层，不与主线混为一谈。
- 本次只上传提炼后的知识体系，不上传 19 份原始 `.tex` 文件。

## 知识目录

| 文件 | 主题 |
|---|---|
| [01-fields-and-linear-systems.md](./01-fields-and-linear-systems.md) | 数域、线性方程组、Gauss 消元、Hermite 标准型 |
| [02-matrix-operations-and-block-matrices.md](./02-matrix-operations-and-block-matrices.md) | 矩阵类型、运算、转置、共轭、迹、分块矩阵 |
| [03-determinants.md](./03-determinants.md) | 排列、行列式定义、性质、展开、乘积与分块公式 |
| [04-invertibility-and-elementary-matrices.md](./04-invertibility-and-elementary-matrices.md) | 逆矩阵、伴随矩阵、初等矩阵、矩阵方程 |
| [05-rank-and-equivalence.md](./05-rank-and-equivalence.md) | 矩阵秩、相抵、秩不等式、满秩分解 |
| [06-vector-groups-and-linear-relations.md](./06-vector-groups-and-linear-relations.md) | 线性表示、相关与无关、极大无关组、向量组的秩 |
| [07-vector-spaces-and-subspaces.md](./07-vector-spaces-and-subspaces.md) | 抽象线性空间、子空间、生成空间、交与和 |
| [08-basis-dimension-and-coordinates.md](./08-basis-dimension-and-coordinates.md) | 基、维数、坐标、同构、基变换 |
| [09-solution-structure.md](./09-solution-structure.md) | 齐次与非齐次方程组的解空间结构 |
| [10-inner-products-and-orthogonality.md](./10-inner-products-and-orthogonality.md) | 内积、范数、Cauchy–Schwarz、正交补、Gram–Schmidt |
| [11-linear-transformations.md](./11-linear-transformations.md) | 线性变换、矩阵表示、像、核、秩—零度定理 |
| [12-eigenvalues-and-diagonalization.md](./12-eigenvalues-and-diagonalization.md) | 特征值、特征向量、相似、对角化、代数与几何重数 |
| [13-orthogonal-matrices-and-spectral-theorem.md](./13-orthogonal-matrices-and-spectral-theorem.md) | 正交矩阵、实对称矩阵、正交相似对角化 |
| [14-householder-qr-and-cross-links.md](./14-householder-qr-and-cross-links.md) | 既有对话补充：Householder、QR、与其他数学分支的连接 |
| [knowledge-map.md](./knowledge-map.md) | 全局知识依赖图与跨分支连接 |
| [00-source-register.md](./00-source-register.md) | 19 份来源文件、讲义页帧定位、来源边界 |
| [coverage-gaps.md](./coverage-gaps.md) | 已覆盖范围、未覆盖主题与后续补充边界 |
| [formula-sheet.tex](./formula-sheet.tex) | 核心定义与公式的 LaTeX 速查表 |

## 建议阅读顺序

1. 01–05：方程组、矩阵、行列式、可逆性与秩。
2. 06–09：向量组、线性空间、基与方程组解结构。
3. 10–11：内积空间与线性变换。
4. 12–13：特征值、相似、对角化和实对称谱定理。
5. 14：数值线性代数补充及跨分支联系。

## 来源标签

- **课程讲义正文**：本次 `.tex` 讲义中明确出现的定义、定理、例证或证明。
- **整理推导**：为使知识体系自洽而补写的证明、等价刻画、推论或适用条件。
- **既有对话补充**：此前数学讨论中出现、但不属于本次 19 份讲义的知识点。
- **待核对**：来源文字存在歧义、资料不完整或需要回看原始教材的内容。

## 版本与维护

本轮整理日期：2026-12-03。

每个知识文件末尾列出主要来源文件及其 TeX frame 编号。frame 编号是 `.tex` 中 `\\begin{frame}` 的顺序，不等同于原 PDF 页码。来源登记中不虚构 PDF 页码或原始网页链接。
