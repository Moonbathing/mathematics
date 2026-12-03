# 03 行列式

## 1. 排列、逆序数与符号

\(S_n\) 表示集合 \(\{1,\ldots,n\}\) 上所有排列的集合，元素可写成
\[
\sigma=(\sigma(1),\ldots,\sigma(n)).
\]
若 \(i<j\) 而 \(\sigma(i)>\sigma(j)\)，称 \((i,j)\) 为一个逆序。逆序总数记为 \(\tau(\sigma)\)。定义排列符号
\[
\operatorname{sgn}(\sigma)=(-1)^{\tau(\sigma)}.
\]
逆序数为偶数时是偶排列，为奇数时是奇排列。交换排列中的两个位置会改变奇偶性；\(n\ge2\) 时偶排列与奇排列数量相等。

**既有知识连接。** \(S_n\) 在复合运算下构成对称群，排列符号是从 \(S_n\) 到 \(\{1,-1\}\) 的群同态。行列式正是利用排列符号对所有“选取每行每列各一个元素”的乘积进行带符号求和。

## 2. 行列式定义

对 \(n\) 阶方阵 \(A=(a_{ij})\)，定义
\[
\boxed{\det A=\sum_{\sigma\in S_n}
\operatorname{sgn}(\sigma)\prod_{i=1}^{n}a_{i,\sigma(i)}.}
\]
记作 \(|A|\)。二阶情形：
\[
\begin{vmatrix}a&b\\c&d\end{vmatrix}=ad-bc.
\]
三阶情形可按六个排列展开。

行列式是方阵的标量，不是矩阵。只有方阵才有行列式。

## 3. 行列式的基本性质

对 \(n\) 阶方阵 \(A,B\)：

1. \(\det I_n=1\)。
2. \(\det(A^T)=\det A\)。
3. 交换两行（列），行列式变号。
4. 某一行（列）乘 \(c\)，行列式乘 \(c\)。
5. 将某一行（列）的倍数加到另一行（列），行列式不变。
6. 若两行（列）相同或成比例，行列式为零。
7. 若某行（列）全零，行列式为零。
8. 上三角、下三角或对角矩阵的行列式等于对角元乘积。

这些性质也可视为行列式对行（列）的交替多重线性性质。若把一行写成两个行向量之和，行列式对该行可分配；若两行相同，交换两行既不改变矩阵又使行列式变号，因此行列式为零。注意这种线性只针对某一行（或某一列），一般并没有
\[
\det(A+B)=\det A+\det B.
\]

### 代数余子式的正交关系

若 \(C_{ij}=(-1)^{i+j}M_{ij}\)，则
\[
\boxed{\sum_{k=1}^{n}a_{ik}C_{jk}=\delta_{ij}\det A.}
\]
当 \(i=j\) 时，这是沿第 \(i\) 行展开；当 \(i\ne j\) 时，可把第 \(j\) 行替换为第 \(i\) 行，所得行列式有两行相同，故为零。该恒等式正是
\[
AA^*=(\det A)I
\]
的逐元素表达。

## 4. 按行或列展开（Laplace 展开）

令 \(M_{ij}\) 为删去第 \(i\) 行、第 \(j\) 列得到的 \((n-1)\) 阶子式，代数余子式
\[
C_{ij}=(-1)^{i+j}M_{ij}.
\]
则沿第 \(i\) 行展开：
\[
\det A=\sum_{j=1}^{n}a_{ij}C_{ij},
\]
沿第 \(j\) 列展开：
\[
\det A=\sum_{i=1}^{n}a_{ij}C_{ij}.
\]
可以选择零元素较多的行或列以减少计算。

## 4.1 Laplace 定理（多行展开）

取行指标集合 \(I=\{i_1<\cdots<i_k\}\)。对任意 \(k\) 个列指标
\(J=\{j_1<\cdots<j_k\}\)，记 \(A[I,J]\) 为相应 \(k\) 阶子式，\(A[I^c,J^c]\) 为删去这些行列后的余子式。定义对应代数余子式
\[
\widehat A[I,J]
=(-1)^{\sum_{i\in I}i+\sum_{j\in J}j}
\det A[I^c,J^c].
\]
则
\[
\boxed{\det A=\sum_{|J|=k}\det A[I,J]\,\widehat A[I,J].}
\]
即：固定任意 \(k\) 行，把所有包含于这些行的 \(k\) 阶子式乘以对应代数余子式后求和，结果等于原行列式。固定 \(k\) 列也有对称结论。按一行展开是 \(k=1\) 的特殊情况。

## 5. 行列式乘积公式

\[
\boxed{\det(AB)=\det A\,\det B.}
\]
**证明思路（乘积公式）。** 固定 \(A\)，把 \(B\) 的列向量记为 \(b_1,\ldots,b_n\)。函数
\[
(b_1,\ldots,b_n)\longmapsto\det(Ab_1,\ldots,Ab_n)
\]
是交替多重线性函数，因此必为某个常数乘以 \(\det(b_1,\ldots,b_n)\)。令 \(B=I\)，该常数为 \(\det A\)，故 \(\det(AB)=\det A\det B\)。

由此立即得到：若 \(A\) 可逆，
\[
\det(A^{-1})=(\det A)^{-1}.
\]
相似矩阵具有相同的行列式，因为
\[
\det(P^{-1}AP)=\det(P^{-1})\det(A)\det(P)=\det A.
\]

## 6. 可逆性与行列式

\[
\boxed{A\text{ 可逆}\iff \det A\ne0.}
\]
若 \(\det A=0\)，行列式的行（列）向量线性相关，矩阵不满秩；若 \(\det A\ne0\)，矩阵满秩，存在逆矩阵。与逆矩阵的完整关系见 [04](./04-invertibility-and-elementary-matrices.md)。

## 7. Cramer 法则

若 \(A\in K^{n\times n}\)、\(\det A\ne0\)，则 \(Ax=b\) 有唯一解。令 \(A_i(b)\) 表示把 \(A\) 的第 \(i\) 列替换为 \(b\)，则
\[
\boxed{x_i=\frac{\det A_i(b)}{\det A}.}
\]
Cramer 法则理论上给出显式解，但高阶计算通常不如 Gauss 消元有效。

## 7.1 行列式作为参数多项式

若矩阵元素依赖参数 \(t\)，则 \(\det A(t)\) 是关于 \(t\) 的多项式（其次数不超过矩阵阶数乘以元素中 \(t\) 的最高次数）。可结合：

- 对某些特殊参数取值时行列式为零；
- 交换参数符号后的奇偶性；
- 已知的最高次项系数；
- 由行列式结构提出的线性因子；

来确定整个多项式。该方法常比直接展开更简洁。讲义中的例子通过 \(D(x,y)=D(-x,y)\)、\(D(x,y)=D(x,-y)\) 及特殊值，得到 \(D(x,y)=x^2y^2\)。

另一个常见因式分解例子：
\[
\begin{vmatrix}
x&y&z&w\\
y&x&w&z\\
z&w&x&y\\
w&z&y&x
\end{vmatrix}
=(x+y+z+w)(x+y-z-w)(x-y+z-w)(x-y-z+w).
\]

## 8. 分块行列式与 Schur 补

若分块矩阵为块上三角或块下三角，则
\[
\boxed{
\det\begin{pmatrix}A&B\\0&D\end{pmatrix}
=\det A\,\det D,\qquad
\det\begin{pmatrix}A&0\\C&D\end{pmatrix}
=\det A\,\det D.
}
\]
这里 \(A,D\) 必须是方阵，块尺寸须匹配；不要求 \(A,D\) 可逆。

设 \(A\) 可逆，则
\[
\det\begin{pmatrix}A&B\\C&D\end{pmatrix}
=\det(A)\det(D-CA^{-1}B).
\]
若 \(D\) 可逆，则也有
\[
\det\begin{pmatrix}A&B\\C&D\end{pmatrix}
=\det(D)\det(A-BD^{-1}C).
\]
矩阵 \(D-CA^{-1}B\) 或 \(A-BD^{-1}C\) 称为相应的 Schur 补。两个主块均可逆时，
\[
\det(A)\det(D-CA^{-1}B)
=\det(D)\det(A-BD^{-1}C).
\]

**证明思路。** 对分块矩阵作第三类分块行变换，将左下块 \(C\) 消成零，再利用分块上三角矩阵的行列式等于对角块行列式之积。

另一个常用恒等式：若 \(A\) 为 \(m\times n\)，\(B\) 为 \(n\times m\)，则
\[
\boxed{t^n\det(tI_m-AB)=t^m\det(tI_n-BA).}
\]
它可由对分块矩阵 \(\begin{pmatrix}tI_m&A\\B&tI_n\end{pmatrix}\) 作两种消元得到。

## 9. 特征多项式系数与主子式

对 \(n\) 阶矩阵 \(A\)，
\[
\chi_A(\lambda)=\det(\lambda I-A)
=\lambda^n-e_1(A)\lambda^{n-1}+\cdots+(-1)^n e_n(A),
\]
其中 \(e_k(A)\) 是所有 \(k\) 阶主子式之和，\(e_1(A)=\operatorname{tr}A\)，\(e_n(A)=\det A\)。若特征值按代数重数计为 \(\lambda_1,\ldots,\lambda_n\)，则 \(e_k(A)\) 也等于所有 \(k\) 个特征值乘积之和。

因此
\[
\sum_{i=1}^{n}\lambda_i=\operatorname{tr}A,\qquad
\prod_{i=1}^{n}\lambda_i=\det A.
\]
该结论将在 [12 特征值与对角化](./12-eigenvalues-and-diagonalization.md) 中再次使用。

## 10. 常见特殊行列式

### 10.1 对角元相同、非对角元相同

对
\[
A=\begin{pmatrix}
x&a&\cdots&a\\
a&x&\cdots&a\\
\vdots&\vdots&\ddots&\vdots\\
a&a&\cdots&x
\end{pmatrix}
=(x-a)I+a\mathbf1\mathbf1^T,
\]
有
\[
\boxed{\det A=(x-a)^{n-1}(x+(n-1)a).}
\]
证明可通过行变换把每一行加到第一行，或利用 \(\mathbf1\) 方向与其正交补上的作用分别为 \(x+(n-1)a\) 和 \(x-a\)。

### 10.2 爪形行列式

对
\[
D=\begin{vmatrix}
a_0&a_1&a_2&\cdots&a_n\\
b_1&d_1&0&\cdots&0\\
b_2&0&d_2&\cdots&0\\
\vdots&\vdots&\vdots&\ddots&\vdots\\
b_n&0&0&\cdots&d_n
\end{vmatrix},
\]
若所有 \(d_i\ne0\)，可把第 \(i+1\) 列的 \(-a_i/d_i\) 倍加到第一列，得到
\[
D=\left(a_0-\sum_{i=1}^{n}\frac{a_ib_i}{d_i}\right)\prod_{i=1}^{n}d_i.
\]
等价的多项式形式为
\[
\boxed{D=a_0\prod_{i=1}^{n}d_i
-\sum_{i=1}^{n}a_ib_i\prod_{j\ne i}d_j,}
\]
因此即使部分 \(d_i=0\)，右端仍然有意义；若恰有一个 \(d_i=0\)，则退化为相应的单项余子式。

### 10.3 三对角行列式递推

对三对角矩阵
\[
T_n=
\begin{pmatrix}
\alpha_1&\beta_1&&&0\\
\gamma_1&\alpha_2&\beta_2&&\\
&\gamma_2&\alpha_3&\ddots&\\
&&\ddots&\ddots&\beta_{n-1}\\
0&&&\gamma_{n-1}&\alpha_n
\end{pmatrix},
\qquad D_n=\det T_n,
\]
沿最后一列展开可得
\[
\boxed{D_n=\alpha_nD_{n-1}
-\beta_{n-1}\gamma_{n-1}D_{n-2},}
\]
其中 \(D_0=1,\ D_1=\alpha_1\)。该递推常用于计算带参数的三对角行列式。

### 10.4 Vandermonde 行列式

\[
V_n=
\begin{vmatrix}
1&1&\cdots&1\\
x_1&x_2&\cdots&x_n\\
x_1^2&x_2^2&\cdots&x_n^2\\
\vdots&\vdots&&\vdots\\
x_1^{n-1}&x_2^{n-1}&\cdots&x_n^{n-1}
\end{vmatrix}
\]
满足
\[
\boxed{V_n=\prod_{1\le i<j\le n}(x_j-x_i).}
\]
证明可对每一行作适当的倍加，提出因子 \(x_j-x_n\)，再对 \(n\) 作归纳。由此，若 \(x_1,\ldots,x_n\) 两两不同，则 Vandermonde 矩阵可逆。

**应用：** 已知 \(n\) 个不同点处的多项式取值，可以唯一确定次数不超过 \(n-1\) 的插值多项式。系数方程组的系数矩阵正是 Vandermonde 矩阵。

## 来源

- **课程讲义正文**：`linearalgebra0-p.tex` frames 10–15；`linearalgebra11-p.tex` frames 11–14；`linearalgebra22-p.tex` frames 1–116；`linearalgebra26-p.tex` frames 5–9；`linearalgebra51-p.tex` frames 13–15、42–44。
- **整理推导**：排列符号与 \(S_n\) 的群结构连接；Schur 补统一记号；特征多项式主子式系数的统一表达。
