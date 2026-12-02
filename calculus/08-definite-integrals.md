# 微积分 08：定积分、黎曼可积性与微积分基本定理

整理日期：2026-12-02

来源：第五章《积分2-1》《积分2-2》《积分3》。本篇先从黎曼和建立定积分，再讨论可积性、变限积分、Newton–Leibniz 公式和定积分计算性质。

## 1. 定积分的构造

设 $f$ 在 $[a,b]$ 上有界。作分划
$$P:\quad a=x_0<x_1<\cdots<x_n=b,$$
记
$$\Delta x_i=x_i-x_{i-1},\qquad
\lambda=\max_i\Delta x_i.$$

在每个小区间 $[x_{i-1},x_i]$ 中任取标记点 $\xi_i$，构造黎曼和
$$S(P,\xi)=\sum_{i=1}^{n}f(\xi_i)\Delta x_i.$$

若当分划大小 $\lambda\to0$ 时，黎曼和的极限存在，且极限不依赖具体分划及标记点的选择，则称 $f$ 在 $[a,b]$ 上黎曼可积，记为 $f\in R[a,b]$，并定义
$$\int_a^b f(x)\,dx
=\lim_{\lambda\to0}\sum_{i=1}^{n}f(\xi_i)\Delta x_i.$$

这里：
- $[a,b]$ 是积分区间；
- $a,b$ 分别是积分下限、积分上限；
- $f$ 是被积函数；
- $x$ 是积分变量；
- $\lambda$ 是分划的最大子区间长度。

## 2. 定积分的几何与物理意义

### 2.1 几何意义

若 $f(x)\ge0$ 且连续，则
$$\int_a^b f(x)\,dx$$
表示曲线 $y=f(x)$ 与 $x$ 轴、直线 $x=a,x=b$ 围成的曲边梯形面积。

若 $f(x)\le0$，积分值为负。一般情况下，定积分表示带符号的面积：$x$ 轴上方部分取正，下方部分取负。

### 2.2 物理意义：线密度与质量

若一段质线在位置 $x$ 处的线密度为 $\rho(x)$，则将区间分割成小段，每段质量近似为
$$\rho(\xi_i)\Delta x_i.$$
求和并令分划大小趋于零，得到
$$m=\int_a^b\rho(x)\,dx.$$

这一构造体现定积分的一般思想：局部量近似、整体求和、细分取极限。

## 3. Darboux 大和、小和与可积判别

对给定分划，定义每个小区间上的上确界与下确界：
$$M_i=\sup_{x\in[x_{i-1},x_i]}f(x),\qquad
m_i=\inf_{x\in[x_{i-1},x_i]}f(x).$$

相应的上和与下和为
$$U(P,f)=\sum_{i=1}^nM_i\Delta x_i,\qquad
L(P,f)=\sum_{i=1}^nm_i\Delta x_i.$$

讲义给出的可积性刻画是：当分划大小趋于零时，上和与下和的极限均存在且相等，函数可积；其共同极限就是定积分。

## 4. 函数可积性的条件

**定理。** 在有界闭区间 $[a,b]$ 上：
$$f\text{ 连续}\Longrightarrow f\text{ 黎曼可积}
\Longrightarrow f\text{ 有界}.$$

因此：
- 连续是可积的充分条件；
- 有界是可积的必要条件；
- 连续不是可积的必要条件；
- 有界本身也不足以保证可积。

讲义还给出两个额外的充分条件：

1. $f$ 有界且只有有限个间断点，则 $f$ 可积；
2. $f$ 在区间上单调，则 $f$ 可积。

分段连续函数（除有限个第一类间断点外连续）因此可积。

**反例。**
- Dirichlet 函数在 $[0,1]$ 上处处间断且不可黎曼积。
- $1/x$ 在 $[0,1]$ 上无界，因而不属于该有界区间上的黎曼可积函数。

注意：无穷区间或无界被积函数的积分属于反常积分，需要另行定义；不能直接套用这里的黎曼积分定义。

## 5. 变上限积分

设 $f\in R[a,b]$，定义
$$\Phi(x)=\int_a^x f(t)\,dt,\qquad x\in[a,b].$$
称 $\Phi$ 为变上限积分函数。

当 $f$ 非负连续时，$\Phi(x)$ 表示从 $a$ 到 $x$ 的曲边面积，且 $\Phi(a)=0$。

### 5.1 连续性定理

若 $f\in R[a,b]$，则 $\Phi$ 在 $[a,b]$ 上连续。

**证明。** 可积函数有界，故存在 $M>0$ 使 $|f(t)|\le M$。于是
$$
|\Phi(x+\Delta x)-\Phi(x)|
=\left|\int_x^{x+\Delta x}f(t)\,dt\right|
\le M|\Delta x|\to0.
$$

### 5.2 可导性定理

若 $f\in C[a,b]$，则 $\Phi$ 在区间内部可导，且
$$\Phi'(x)=f(x).$$

**证明。** 由积分中值定理，存在介于 $x$ 与 $x+\Delta x$ 之间的 $\xi$，使
$$
\frac{\Phi(x+\Delta x)-\Phi(x)}{\Delta x}
=\frac1{\Delta x}\int_x^{x+\Delta x}f(t)\,dt
=f(\xi).
$$
令 $\Delta x\to0$，则 $\xi\to x$，由 $f$ 连续得到极限为 $f(x)$。

## 6. 变上下限积分与 Leibniz 公式

若 $f$ 连续，$\varphi,\psi$ 可导，则
$$
\frac{d}{dx}\int_{\psi(x)}^{\varphi(x)}f(t)\,dt
=f(\varphi(x))\varphi'(x)-f(\psi(x))\psi'(x).
$$

两个端点都为常数时退化为 Newton–Leibniz 公式；下限为常数、上限为 $x$ 时退化为 $\Phi'(x)=f(x)$。

## 7. Newton–Leibniz 公式（微积分基本定理）

**定理。** 若 $f\in C[a,b]$，且 $F'(x)=f(x)$，则
$$\int_a^b f(x)\,dx=F(b)-F(a).$$

**证明。** 构造变上限积分
$$\Phi(x)=\int_a^x f(t)\,dt.$$
由变限积分可导性，$\Phi'(x)=f(x)$，所以 $\Phi$ 是 $f$ 的一个原函数。由于 $F$ 也是原函数，存在常数 $C$ 使
$$\Phi(x)=F(x)+C.$$
代入 $x=a$，由 $\Phi(a)=0$ 得 $C=-F(a)$；再令 $x=b$ 即得公式。

### 7.1 条件的减弱

讲义还给出更弱的版本：
- 若 $f\in R[a,b]$，$F\in C[a,b]$，且 $F'=f$ 在区间内部处处成立，则仍有 Newton–Leibniz 公式。
- 若 $F'=f$ 除有限个点外成立，在讲义所列条件下也可使用该公式。

理论上这些条件允许更广泛的使用情形；对分段连续函数，实际计算通常按区间可加性逐段积分。

## 8. 积分中的 Cauchy–Schwarz 不等式

若 $f,g\in C[a,b]$，则
$$
\left(\int_a^b f(x)g(x)\,dx\right)^2
\le
\left(\int_a^b f(x)^2\,dx\right)
\left(\int_a^b g(x)^2\,dx\right).
$$

它是有限维 Cauchy–Schwarz 不等式在积分情形下的对应形式。

### 8.1 变上限积分导出的平方恒等式

设 $f\in C[a,b]$，令
$\Phi(x)=\int_a^x f(t)\,dt.$
由 $\Phi'(x)=f(x)$，
$\frac{d}{dx}\Phi(x)^2=2f(x)\Phi(x).$
在 $[a,b]$ 上积分并使用 $\Phi(a)=0$，得到
$
2\int_a^b f(x)\left(\int_a^x f(t)\,dt\right)dx
=\left(\int_a^b f(x)\,dx\right)^2.
$

## 9. 定积分换元法

### 9.1 第一换元法

若 $F'=f$，且 $\varphi$ 满足讲义所列可导条件，则
$$
\int_a^b f(\varphi(x))\varphi'(x)\,dx
=F(\varphi(b))-F(\varphi(a)).
$$

令 $u=\varphi(x)$，得到
$$
\int_a^b f(\varphi(x))\varphi'(x)\,dx
=\int_{\varphi(a)}^{\varphi(b)}f(u)\,du.
$$

三项同时变化：
1. 被积函数由 $f(x)$ 变为 $f(u)$；
2. 微分由 $dx$ 变为 $du$；
3. 积分限由 $a,b$ 变为 $\varphi(a),\varphi(b)$。

### 9.2 第二换元法

若 $x=\varphi(t)$，且 $\varphi(\alpha)=a,\varphi(\beta)=b$，则
$$
\int_a^b f(x)\,dx
=\int_\alpha^\beta f(\varphi(t))\varphi'(t)\,dt.
$$

与不定积分第二换元法相比，定积分换元后直接改变积分上下限，不需要再求逆变换来恢复原变量。

## 10. 定积分的计算性质与对称性

### 10.1 奇偶性

若 $f\in R[-a,a]$，则
$$
\int_{-a}^{a}f(x)\,dx=
\begin{cases}
0,&f\text{ 为奇函数},\\
2\int_0^a f(x)\,dx,&f\text{ 为偶函数}.
\end{cases}
$$

### 10.2 周期性

若 $f$ 是周期为 $T$ 的连续函数，则
$
\int_a^{a+T}f(x)\,dx=\int_0^T f(x)\,dx.
$
即任意一个完整周期上的积分值相同。

**周期函数的平均积分极限。** 若
$A=\int_0^T f(x)\,dx,$
则
$\lim_{x\to+\infty}\frac1x\int_0^x f(t)\,dt=\frac AT.$
证明思路：写 $x=nT+r$，其中 $0\le r<T$。周期性给出
$\int_0^x f(t)\,dt=nA+\int_0^r f(t)\,dt.$
由于 $f$ 在一个周期上有界，余下积分有界；除以 $x=nT+r$ 后令 $n\to\infty$ 即得。

### 10.3 区间反射对称

若 $f\in C[a,b]$，则
$$
\int_a^b f(x)\,dx
=\int_a^b f(a+b-x)\,dx,
$$
从而
$$
\int_a^b f(x)\,dx
=\frac12\int_a^b
\bigl[f(x)+f(a+b-x)\bigr]\,dx.
$$

这是将区间关于中点 $(a+b)/2$ 反射后得到的积分恒等式。

### 10.4 三角代换对称积分

讲义给出以下常用关系（$f$ 在相应区间连续）：
$$
\int_0^{\pi/2}f(\sin x)\,dx
=\int_0^{\pi/2}f(\cos x)\,dx,
$$
$$
\int_0^\pi f(\sin x)\,dx
=2\int_0^{\pi/2}f(\sin x)\,dx,
$$
$$
\int_0^\pi x f(\sin x)\,dx
=\frac{\pi}{2}\int_0^\pi f(\sin x)\,dx.
$$

## 11. 易错点与待补范围

- 定积分是黎曼和极限；不定积分是原函数全体，二者概念不同。
- 定积分的几何意义是带符号面积，不是无条件的普通面积。
- 连续函数一定黎曼可积，但可积函数不一定连续。
- 变上限积分连续只需被积函数黎曼可积；要推出导数等于被积函数，需被积函数在该点连续。
- Newton–Leibniz 公式的关键是存在原函数，并核对适用条件。
- 定积分换元必须同步修改积分限。
- 本次上传资料没有完整呈现一般定积分线性性、区间可加性、比较性质等全部基础性质；这些内容登记为待核对，不在此处冒充已由课件覆盖。
- 第五章目录列有定积分应用与反常积分，但本次上传文件没有相应完整讲义；详见覆盖缺口清单。

## 来源索引

- 《第5章-积分2-1（12）.pdf》：第 3–15 页，黎曼和、定积分定义、几何与物理意义、Darboux 和、可积性。
- 《第5章-积分2-2（12）.pdf》：第 2–18 页，变限积分、连续性、可导性、Leibniz 公式、Newton–Leibniz 公式与 Cauchy–Schwarz 不等式。
- 《第5章-积分3（12）.pdf》：第 3–21 页，定积分换元法、奇偶性、周期性及对称积分公式。
