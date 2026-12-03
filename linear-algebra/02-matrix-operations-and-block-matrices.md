# 02 矩阵运算与分块矩阵

## 1. 常见矩阵

- 零矩阵 \(O\)：所有元素为零。
- 单位矩阵 \(I_n\)：主对角线为 1，其余为 0。
- 对角矩阵：主对角线以外元素为 0。
- 上三角矩阵：\(i>j\) 时 \(a_{ij}=0\)。
- 下三角矩阵：\(i<j\) 时 \(a_{ij}=0\)。
- 对称矩阵：\(A^T=A\)。
- 反对称矩阵：\(A^T=-A\)，因此其对角元均为 0。

任意实方阵均可分解为对称与反对称部分：
\[
A=\frac{A+A^T}{2}+\frac{A-A^T}{2}.
\]

## 2. 加法与数乘

同型矩阵逐项相加：
\[
(A+B)_{ij}=a_{ij}+b_{ij},\qquad (cA)_{ij}=ca_{ij}.
\]
矩阵加法满足交换律、结合律，零矩阵是加法单位元，\(-A\) 是加法逆元。数乘满足
\[
1A=A,\quad k(lA)=(kl)A,\quad
k(A+B)=kA+kB,\quad (k+l)A=kA+lA.
\]

## 3. 矩阵乘法

若 \(A\in K^{m\times p}\)、\(B\in K^{p\times n}\)，定义 \(C=AB\in K^{m\times n}\)，其中
\[
c_{ij}=\sum_{k=1}^{p}a_{ik}b_{kj}.
\]
记忆方式是“左行右列”：左矩阵第 \(i\) 行与右矩阵第 \(j\) 列作内积。

矩阵乘法满足结合律和左右分配律：
\[
(AB)C=A(BC),\qquad A(B+C)=AB+AC,\qquad (A+B)C=AC+BC.
\]
但一般不满足交换律：
\[
AB\ne BA.
\]
即使 \(AB\) 与 \(BA\) 都有定义，也可能阶数不同或数值不同。

矩阵乘法存在零因子：可能 \(A\ne O,B\ne O\)，但 \(AB=O\)。因此不能直接把实数乘法中的消去律搬到矩阵乘法中。

## 4. 方阵的幂与多项式

对 \(n\) 阶方阵 \(A\)，定义
\[
A^0=I,\qquad A^k=\underbrace{AA\cdots A}_{k\text{ 个}}\quad(k\ge1).
\]
有
\[
A^mA^n=A^{m+n},\qquad (A^m)^n=A^{mn}.
\]
若 \(p(t)=\sum_{k=0}^{r}c_kt^k\)，则
\[
p(A)=\sum_{k=0}^{r}c_kA^k,
\]
其中常数项理解为 \(c_0I\)。

**非交换性边界。** 对一般矩阵 \(A,B\)，\((AB)^2=ABAB\)，不能改写成 \(A^2B^2\)。只有在 \(AB=BA\) 等保证可交换的条件下，才可使用依赖交换律的二项式公式。

## 5. 转置与迹

转置 \(A^T\) 交换行列指标。基本性质：
\[
(A^T)^T=A,\quad (A+B)^T=A^T+B^T,\quad
(AB)^T=B^TA^T.
\]
乘积转置会反转因子顺序。

方阵的迹定义为
\[
\operatorname{tr}(A)=\sum_{i=1}^{n}a_{ii}.
\]
有
\[
\operatorname{tr}(A+B)=\operatorname{tr}A+\operatorname{tr}B,\quad
\operatorname{tr}(cA)=c\operatorname{tr}A,
\]
\[
\boxed{\operatorname{tr}(AB)=\operatorname{tr}(BA)}
\]
其中 \(A\in K^{m\times n},B\in K^{n\times m}\) 时两边都可取迹，且
\[
\operatorname{tr}(A^T)=\operatorname{tr}(A).
\]
**整理推导。** 在乘积维数允许时，迹还具有循环不变性 \(\operatorname{tr}(ABC)=\operatorname{tr}(BCA)=\operatorname{tr}(CAB)\)，但一般不能任意交换因子。

对实矩阵 \(A\)，
\[
\operatorname{tr}(AA^T)=\sum_{i,j}a_{ij}^2\ge0,
\]
且等号成立当且仅当 \(A=O\)。

## 6. 复矩阵的共轭与共轭转置

对复数 \(z=a+bi\)，共轭为 \(\bar z=a-bi\)，满足
\[
\overline{z+w}=\bar z+\bar w,\quad
\overline{zw}=\bar z\,\bar w,\quad
\overline{z/w}=\bar z/\bar w\ (w\ne0).
\]
对复矩阵逐项取共轭记为 \(\bar A\)。为避免与课程中“伴随矩阵”记号 \(A^*\) 冲突，本知识库将共轭转置记为
\[
A^\dagger=\bar A^{\,T}.
\]
则
\[
(A+B)^\dagger=A^\dagger+B^\dagger,\quad
(AB)^\dagger=B^\dagger A^\dagger,\quad
(A^\dagger)^\dagger=A.
\]
复矩阵称为 Hermite 矩阵若 \(A^\dagger=A\)，称为斜 Hermite 矩阵若 \(A^\dagger=-A\)。实矩阵情形下，Hermite 矩阵退化为实对称矩阵。本文其余位置的 \(A^*\) 专指伴随矩阵（adjugate），不表示共轭转置。

## 7. 分块矩阵

把大矩阵按行列分组，得到分块矩阵
\[
A=(A_{ij})_{r\times s}.
\]
分块只是矩阵的另一种记法，不改变原矩阵的运算定义。分块加法要求对应块尺寸相同；分块乘法要求块的尺寸按行列匹配。若
\[
A=(A_{ik}),\quad B=(B_{kj}),
\]
则
\[
(AB)_{ij}=\sum_k A_{ik}B_{kj}.
\]

常用分块形式：

- 列分块：\(A(b_1,\ldots,b_n)=(Ab_1,\ldots,Ab_n)\)；
- 分块对角矩阵：\(\operatorname{diag}(A_1,\ldots,A_s)\)；
- 若每个 \(A_i\) 可逆，则
\[
\operatorname{diag}(A_1,\ldots,A_s)^{-1}
=\operatorname{diag}(A_1^{-1},\ldots,A_s^{-1}).
\]
- 分块矩阵转置时，块的位置也要转置：
\[
\begin{pmatrix}A&B\\C&D\end{pmatrix}^{T}
=\begin{pmatrix}A^T&C^T\\B^T&D^T\end{pmatrix}.
\]

## 8. 分块初等变换

分块初等行变换包括：交换块行；用可逆矩阵左乘某块行；将某块行左乘某矩阵后加到另一块行。列变换对应地在右侧作用。牢记“左行右列”：对块行作变换等于左乘相应分块初等矩阵，对块列作变换等于右乘。

第三类分块初等变换不改变行列式；块行交换、块行乘可逆矩阵则须按对应变换的行列式因子计算。

### 分块上三角矩阵的逆

若 \(A,D\) 均可逆，则
\[
\begin{pmatrix}A&B\\0&D\end{pmatrix}^{-1}
=
\begin{pmatrix}
A^{-1}&-A^{-1}BD^{-1}\\
0&D^{-1}
\end{pmatrix}.
\]
可通过分块 Gauss–Jordan 消元得到。由此也可看出：可逆上三角矩阵的逆仍为上三角矩阵。

## 来源

- **课程讲义正文**：`linearalgebra11-p.tex` frames 10–20；`linearalgebra21-p.tex` frames 1–33；`linearalgebra24-p.tex` frames 1–16；`linearalgebra26-p.tex` frames 1–4。
- **整理推导**：共轭转置统一记号；迹的循环不变性；\(AA^T\) 的平方和表达。
- **勘误规范化**：复 Hermite 条件统一写为 \(A^\dagger=\bar A^T=A\)，并与伴随矩阵记号区分。
