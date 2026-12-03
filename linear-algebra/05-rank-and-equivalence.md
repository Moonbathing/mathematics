# 05 矩阵的秩、相抵与秩不等式

## 1. 矩阵的秩

对 \(A\in K^{m\times n}\)，若存在一个 \(r\) 阶子式非零，但所有 \(r+1\) 阶子式均为零，则称
\[
\operatorname{rank}(A)=r.
\]
零矩阵的秩规定为 0。矩阵的秩满足
\[
0\le r(A)\le\min\{m,n\}.
\]
秩等于非零子式的最高阶数。

矩阵的行秩是行向量组的秩，列秩是列向量组的秩。核心定理：
\[
\boxed{\text{行秩}=\text{列秩}=\operatorname{rank}(A).}
\]
证明思路：对 \(A\) 作初等行、列变换化为相抵标准形
\(\begin{pmatrix}I_r&0\\0&0\end{pmatrix}\)。标准形的行秩与列秩都等于 \(r\)，而可逆行、列变换分别保持行空间维数和列空间维数，故原矩阵的行秩与列秩相等。

## 2. 通过标准形计算秩

任意矩阵可通过初等行变换化为阶梯形矩阵。其秩等于非零行数，也等于主元个数。进一步通过初等列变换，可化为相抵标准形
\[
\begin{pmatrix}I_r&0\\0&0\end{pmatrix}.
\]
初等行、列变换均不改变秩。

若 \(P,Q\) 可逆，则
\[
\boxed{r(PAQ)=r(A).}
\]
因此相抵矩阵有相同的秩。相抵标准形的单位阵阶数正是矩阵的秩。

## 3. 子矩阵与子式的秩关系

若 \(A_1\) 是 \(A\) 的任意子矩阵，则
\[
r(A_1)\le r(A).
\]
若 \(A\) 有一个 \(r\) 阶非零子式，则 \(r(A)\ge r\)；若所有 \(r\) 阶子式都为零，则 \(r(A)<r\)。

对 \(A^T\)，
\[
r(A^T)=r(A).
\]

## 4. 乘积的秩不等式

若 \(A\in K^{m\times n}\)、\(B\in K^{n\times p}\)，则
\[
\boxed{r(AB)\le\min\{r(A),r(B)\}.}
\]
理由：\(AB\) 的列向量属于 \(A\) 的列空间，所以 \(r(AB)\le r(A)\)；转置后应用同一结论，得到 \(r(AB)\le r(B)\)。

另有 Sylvester 秩不等式：
\[
\boxed{r(AB)\ge r(A)+r(B)-n.}
\]
证明：令 \(U=\operatorname{im}B\subseteq K^n\)，则 \(\dim U=r(B)\)。把 \(A\) 限制在 \(U\) 上，其像正是 \(\operatorname{im}(AB)\)，其核为 \(U\cap\ker A\)。于是
\[
r(AB)=r(B)-\dim(U\cap\ker A)
\ge r(B)-(n-r(A)).
\]
故得结论。
\[
r(A)+r(B)-n\le r(AB)\le\min\{r(A),r(B)\}.
\]

## 5. 和与分块矩阵的秩

将 \(A,B\) 按列拼接记为 \((A,B)\)。在尺寸匹配时：
\[
r(A+B)\le r(A,B)\le
r\begin{pmatrix}A&0\\0&B\end{pmatrix}.
\]
而分块对角矩阵满足
\[
r\begin{pmatrix}A&0\\0&B\end{pmatrix}=r(A)+r(B).
\]
因此
\[
r(A+B)\le r(A)+r(B).
\]

对分块下三角矩阵，在尺寸匹配时有
\[
r\begin{pmatrix}A&0\\C&B\end{pmatrix}\ge r(A)+r(B).
\]
这是因为通过可逆分块行列变换，可以在适当位置保留由 \(A\)、\(B\) 的主元形成的独立部分。

## 6. 满秩分解

若 \(r(A)=r\)，则存在
\[
B\in K^{m\times r},\qquad C\in K^{r\times n}
\]
使
\[
A=BC,\qquad r(B)=r(C)=r.
\]
称为满秩分解。其思想是把 \(A\) 的列空间用 \(r\) 个独立向量表示，再把所有列的系数组织成 \(C\)。

## 7. 伴随矩阵的秩

对 \(n\) 阶矩阵 \(A\)，伴随矩阵 \(A^*\) 满足
\[
r(A^*)=
\begin{cases}
n,&r(A)=n,\\
1,&r(A)=n-1,\\
0,&r(A)<n-1.
\end{cases}
\]
证明分三种情况：

- \(r(A)=n\)：\(A\) 可逆，\(A^*=(\det A)A^{-1}\) 也可逆。
- \(r(A)<n-1\)：所有 \(n-1\) 阶子式均为零，所以 \(A^*=0\)。
- \(r(A)=n-1\)：至少一个 \(n-1\) 阶子式非零，故 \(A^*\ne0\)；另一方面 \(AA^*=0\)，由乘积秩下界得 \(r(A^*)\le1\)，所以秩为 1。

## 8. 幂等矩阵的秩分解

若 \(A^2=A\)，则
\[
\boxed{r(A)+r(I-A)=n.}
\]
一方面
\[
r(A)+r(I-A)\ge r(I)=n.
\]
另一方面 \(A(I-A)=0\)，由乘积秩下界
\[
0\ge r(A)+r(I-A)-n.
\]
合并即得等式。

## 来源

- **课程讲义正文**：`linearalgebra25-p.tex` frames 3–17；`linearalgebra26-p.tex` frames 10–15；`linearalgebra33-p.tex` frames 7–9。
- **整理推导**：乘积秩上界、Sylvester 下界、分块秩关系与满秩分解的统一解释。
