---
layout: post
title:  "Kreyszig《高级工程数学》1.4 节笔记：全微分方程与积分因子"
date:   2026-12-04 18:00:00 +0800
categories: ode
---

## 概述

1.4 节把一阶 ODE 与全微分联系起来：若方程可写成 $M(x,y)dx+N(x,y)dy=0$ 且左边恰好是某个函数 $u(x,y)$ 的全微分，则积分一步就得到隐式通解 $u(x,y)=c$。这类方程称为**全微分方程**（exact ODE）。若不是全微分方程，可尝试乘一个**积分因子** $F(x,y)$ 使其变为全微分方程再求解。

## 从全微分到全微分方程

若 $u(x,y)$ 有连续偏导数，则其全微分为

$$
du=\frac{\partial u}{\partial x}dx+\frac{\partial u}{\partial y}dy.
$$

若 $u(x,y)=c$，则 $du=0$。反过来，看到形如 $M\,dx+N\,dy=0$ 的方程时，若能找到 $u$ 使

$$
\frac{\partial u}{\partial x}=M,\qquad \frac{\partial u}{\partial y}=N, \tag{4}
$$

则方程就是

$$
du=0,\qquad \text{通解为 } u(x,y)=c. \tag{3}
$$

这样的 $M(x,y)dx+N(x,y)dy$ 称为**全微分形式**，对应方程称为全微分方程。解 $u(x,y)=c$ 是**隐式解**；若能解出 $y=h(x)$ 则为显式解。

## 全微分条件

在区域内 $M,N$ 连续且有连续一阶偏导（边界为无自交闭曲线）时，(1) 为全微分方程的充要条件是

$$
\frac{\partial M}{\partial y}=\frac{\partial N}{\partial x}. \tag{5}
$$

必要性来自混合偏导相等：$\frac{\partial M}{\partial y}=u_{yx}=u_{xy}=\frac{\partial N}{\partial x}$。充分性证明见第 10.2 节。

## 求解步骤

若 (5) 成立，可用两条等价路径求 $u$。

**路径 A（由 $M$ 积分）**：由 (4a)

$$
u=\int M\,dx + k(y), \tag{6}
$$

积分时把 $y$ 视为常数，$k(y)$ 相当于"积分常数"。再对 $y$ 求导并令其等于 $N$（4b），得到 $dk/dy$，积分求 $k(y)$。

**路径 B（由 $N$ 积分）**：

$$
u=\int N\,dy + l(x), \tag{6*}
$$

再用 (4a) 确定 $l(x)$。

### 例 1：全微分方程

解

$$
\cos(x+y)\,dx + \left(3y^2+2y+\cos(x+y)\right)dy=0.
$$

判定：$M_y=-\sin(x+y)=N_x$，满足全微分条件。由 (6)

$$
u=\int \cos(x+y)\,dx + k(y)=\sin(x+y)+k(y).
$$

对 $y$ 求导并匹配 $N$：$u_y=\cos(x+y)+k'(y)=3y^2+2y+\cos(x+y)$，故 $k'=3y^2+2y$，$k=y^3+y^2$。通解为

$$
\sin(x+y)+y^3+y^2=c.
$$

可对隐式解求全微分验证：$du=\cos(x+y)dx+(\cos(x+y)+3y^2+2y)dy=0$。

### 例 2：初值问题

$$
(\cos y\sinh x + 1)\,dx - \sin y\cosh x\,dy=0,\qquad y(1)=2.
$$

用 (6*)：$u=\int (-\sin y\cosh x)\,dy + l(x)=\cos y\cosh x + l(x)$。再由 $u_x=\cos y\sinh x + l'(x)=M$ 得 $l'=1$，$l=x$。通解

$$
\cos y\cosh x + x = c.
$$

代入 $y(1)=2$：$c=\cos 2\cosh 1+1\approx 0.358$，故特解为 $\cos y\cosh x + x=0.358$。

### 例 3：不满足全微分条件时方法失效

方程 $-y\,dx + x\,dy=0$ 中 $M_y=-1$，$N_x=1$，不满足全微分条件。按 (6) 会得到 $u=-xy+k(y)$，进而要求 $-x+k'(y)=N=x$，这是不可能的（$k$ 只能依赖 $y$）。说明全微分条件检验必须先做。

## 化为全微分形式：积分因子

例 3 的方程不满足全微分条件，但乘以 $1/x^2$ 后得到

$$
\frac{-y\,dx + x\,dy}{x^2}=-\frac{y}{x^2}dx+\frac{1}{x}dy=d\!\left(\frac{y}{x}\right)=0,
$$

于是通解为 $y/x=c$。对一般非全微分方程

$$
P(x,y)dx+Q(x,y)dy=0, \tag{12}
$$

若能找到函数 $F(x,y)$ 使

$$
FP\,dx + FQ\,dy=0 \tag{13}
$$

满足全微分条件，则称 $F$ 为 (12) 的**积分因子**（integrating factor）。

同一方程可有多个积分因子。例如 $-y\,dx+x\,dy=0$ 的积分因子还有 $1/y^2$、$1/(xy)$、$1/(x^2+y^2)$，分别对应

$$
d\!\left(\frac{x}{y}\right),\qquad -d\!\left(\ln\frac{x}{y}\right),\qquad d\!\left(\arctan\frac{y}{x}\right).
$$

## 如何寻找积分因子

简单情形可观察凑微分。一般地，对 (13) 写全微分条件

$$
(FP)_y=(FQ)_x \quad\Rightarrow\quad F_yP + F P_y = F_xQ + F Q_x. \tag{15}
$$

这通常很复杂。实用策略是只找**单变量**积分因子。

### 定理 1（只依赖 $x$ 的积分因子）

若

$$
R(x)=\frac{1}{Q}\!\left(\frac{\partial P}{\partial y}-\frac{\partial Q}{\partial x}\right) \tag{16}
$$

只与 $x$ 有关，则 (12) 有积分因子

$$
F(x)=\exp\!\left(\int R(x)\,dx\right). \tag{17}
$$

### 定理 2（只依赖 $y$ 的积分因子）

若

$$
R^*(y)=\frac{1}{P}\!\left(\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y}\right) \tag{18}
$$

只与 $y$ 有关，则 (12) 有积分因子

$$
F^*(y)=\exp\!\left(\int R^*(y)\,dy\right). \tag{19}
$$

### 例 5：用定理 2 求解 IVP

$$
(e^{x+y}+ye^y)\,dx + (xe^y-1)\,dy=0,\qquad y(0)=-1.
$$

先检验是否为全微分方程：$P_y=e^{x+y}+e^y+ye^y$，$Q_x=e^y$，不等。定理 1 的 $R$ 同时依赖 $x,y$，失败；定理 2 给出

$$
R^*=\frac{1}{P}(Q_x-P_y)=\frac{e^y-e^{x+y}-e^y-ye^y}{e^{x+y}+ye^y}=-1,
$$

故 $F^*(y)=e^{-y}$。乘后得全微分方程

$$
(e^x+y)\,dx + (x-e^{-y})\,dy=0.
$$

积分：$u=\int (e^x+y)dx=e^x+xy+k(y)$，再由 $u_y=x+k'(y)=x-e^{-y}$ 得 $k=e^{-y}$。通解

$$
e^x+xy+e^{-y}=c.
$$

初值 $y(0)=-1$ 给 $c=1+e\approx 3.72$，特解为 $e^x+xy+e^{-y}=1+e$。

## 习题要点（Problem Set 1.4）

- **1–14**：判定是否满足全微分条件；满足则求解，否则按提示或定理找积分因子；含初值问题。
- **15**：讨论 $(ax+by)dx+(kx+ly)dy=0$ 满足全微分条件的系数条件并求解。
- **16**：同一 ODE 用多种方法求解并比较工作量（全微分/分离/积分因子/换元 $v=y/x$）。
- **17**：从自选 $u(x,y)$ 出发反向构造可用积分因子求解的 ODE。
- **18（CAS）**：对 $dy-y^2\sin x\,dx=0$ 比较积分因子法与分离变量法，并画特解曲线。

## 小结

1.4 节的判断-求解链条是：写成 $Mdx+Ndy=0$ → 检验 $M_y=N_x$ → 满足全微分条件则由 (6)/(6*) 积分得 $u(x,y)=c$；不满足则尝试找 $F(x)$ 或 $F^*(y)$ 使之变为全微分方程。积分因子把"不可直接积分"的方程转回"全微分=0"的标准形式。
