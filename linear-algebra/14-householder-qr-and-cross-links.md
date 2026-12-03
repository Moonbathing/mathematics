# 14 Householder、QR 与跨分支联系

本文件区分两类内容：Householder 与 QR 属于此前数学讨论中出现的主题，不是本次 19 份线性代数讲义的完整正文；跨分支连接则是为了把线性代数放回现有数学体系。

## 1. QR 分解

设 \(A\in\mathbb R^{m\times n}\)，\(m\ge n\)，且 \(A\) 列满秩。QR 分解写作
\[
\boxed{A=QR,}
\]
其中 \(Q\in\mathbb R^{m\times n}\) 的列向量标准正交，\(Q^TQ=I_n\)，而 \(R\in\mathbb R^{n\times n}\) 为可逆上三角矩阵。

若采用完整正交矩阵形式，可将 \(Q\) 扩充为 \(m\times m\) 正交矩阵，并相应地把 \(R\) 扩充为上梯形矩阵。

QR 分解的几何含义：\(Q\) 给出列空间的一组标准正交坐标方向，\(R\) 记录原矩阵列向量在这组方向下的系数。

## 2. Gram–Schmidt 构造 QR

将 \(A\) 的列向量 \(a_1,\ldots,a_n\) 作为输入，使用 Gram–Schmidt 得到标准正交列向量 \(q_1,\ldots,q_n\)，组成 \(Q\)。定义
\[
r_{ij}=q_i^Ta_j\quad(i\le j),\qquad r_{ij}=0\quad(i>j),
\]
即可得到 \(R\) 上三角，并满足 \(A=QR\)。

该方法直接体现了 QR 分解与正交化的联系，但数值计算中经典 Gram–Schmidt 可能因舍入误差损失正交性，通常会考虑改进 Gram–Schmidt 或 Householder 方法。

## 3. Householder 反射

对非零向量 \(v\in\mathbb R^m\)，定义
\[
H=I-2\frac{vv^T}{v^Tv}.
\]
则
\[
H^T=H,\qquad H^2=I,\qquad H^TH=I.
\]
因此 \(H\) 是对称正交矩阵，也称 Householder 反射。

其几何意义是关于超平面 \(v^\perp\) 的反射。适当选择 \(v\)，可以把一个向量 \(x\) 映射为与第一坐标轴同方向或反方向的向量，从而将其第 2 至第 \(m\) 个分量消为零。

常见选择：
\[
\alpha=-\operatorname{sign}(x_1)\|x\|,\qquad
v=x-\alpha e_1,
\]
其中 \(x_1=0\) 时需固定一个一致的符号约定。此时 \(Hx=\alpha e_1\)。

## 4. Householder QR 的基本思路

对矩阵 \(A\) 依次构造 Householder 反射：

1. 第一个反射将第一列主对角线下方元素消为零；
2. 在右下子矩阵上构造第二个反射，将第二列对角线下方元素消为零；
3. 继续递推，最终得到上三角矩阵 \(R\)。

若
\[
R=H_k\cdots H_2H_1A,
\]
由于每个 \(H_i\) 正交且对称，
\[
A=H_1H_2\cdots H_kR,
\]
故可取
\[
Q=H_1H_2\cdots H_k.
\]

Householder QR 通常比经典 Gram–Schmidt 更能保持数值正交性，是数值线性代数中的重要算法。

## 5. QR 分解的唯一性边界

若 \(A\) 列满秩，并要求 \(R\) 的对角元全部为正，则薄 QR 分解 \(A=QR\) 唯一。若不固定 \(R\) 对角元的符号，则可以同时改变 \(Q\) 的某些列符号和 \(R\) 对应行符号，分解不唯一。

若 \(A\) 不满列秩，则 \(R\) 不可逆，标准唯一性结论不直接适用；实际算法可能采用列主元 QR 等形式。

## 6. 与其他数学分支的联系

### 6.1 与微积分

多项式空间和连续函数空间是线性空间。求导算子 \(D(f)=f'\) 是线性变换：
\[
D(af+bg)=aD(f)+bD(g).
\]
积分算子在积分存在的函数空间上也具有线性。若在函数空间引入积分内积，则正交多项式、Fourier 系数和最小二乘逼近都能用内积与正交投影统一解释。

### 6.2 与复分析

\(\mathbb C\) 可以看作实二维向量空间，也可以看作复一维向量空间。一个复线性映射必须满足 \(T(iz)=iT(z)\)；一般实线性映射只要求对实数线性，二者不可混淆。

复分析中的 Cauchy–Riemann 条件可解释为复可导对实微分矩阵施加的特殊结构约束。若 \(a=\alpha+i\beta\)，复数乘法 \(z\mapsto az\) 在实坐标下对应
\[
\begin{pmatrix}\alpha&-\beta\\\beta&\alpha\end{pmatrix}.
\]
Cauchy–Riemann 条件使实微分矩阵具有这一形式，从而将复可导与特殊的实线性变换联系起来。

### 6.3 与概率论

随机向量 \(X\in\mathbb R^n\) 的协方差矩阵
\[
\Sigma=\mathbb E[(X-\mathbb EX)(X-\mathbb EX)^T]
\]
是对称半正定矩阵。对任意 \(u\)，
\[
u^T\Sigma u=\operatorname{Var}(u^TX)\ge0.
\]
因此协方差矩阵的谱分解、正交变换和二次型，是多元概率论与线性代数的重要接口。本轮线性代数讲义没有展开概率论内容，此处只建立连接。

## 来源与状态

- **既有对话补充**：此前讨论中出现的 Householder 变换、QR 分解、正交基唯一性与 \(A^TA\) 条件。
- **整理推导**：Householder 反射公式、QR 构造过程及跨分支联系。
- **待补**：Householder 变换消元过程的逐步误差分析、带列主元 QR、最小二乘与 QR 的完整证明。
