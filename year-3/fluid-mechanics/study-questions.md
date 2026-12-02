# 流体力学 · 问答记录

> 本文件用于记录学习「流体力学」过程中提出的问题与解答，按章节内容整理，方便后期复习查阅。
>
> **使用说明**：每次新增问答时，按所属章节插入对应小节，格式统一如下：
> ```markdown
> ### Q 编号｜问题标题（提问日期）
> **问题**：……
>
> **解答**：……
> ```
> 目录中的编号范围会随内容增加而更新。

---

## 目录

| 章节 | 内容 | 对应小节 |
|------|------|----------|
| 第 0 章 | 数学基础（梯度、散度、旋度与算子） | [0. 数学基础](#0-数学基础梯度散度旋度与算子) |
| 第 1 章 | 流体及其物理性质 | [1. 流体及其物理性质](#1-流体及其物理性质) |
| 第 2 章 | 流体静力学 | [2. 流体静力学](#2-流体静力学) |
| 第 3 章 | 流体运动学 | [3. 流体运动学](#3-流体运动学) |
| 第 4 章 | 理想流体动力学基础 | [4. 理想流体动力学基础](#4-理想流体动力学基础) |
| 第 4.5 章 | 无粘性流体的平面二维流动（平面势流） | [4.5 无粘性流体的平面二维流动（平面势流）](#45-无粘性流体的平面二维流动平面势流) |
| 第 5 章 | 粘性流体动力学 | [5. 粘性流体动力学](#5-粘性流体动力学) |
| 第 6 章 | 相似理论与量纲分析 | [6. 相似理论与量纲分析](#6-相似理论与量纲分析) |
| 第 7 章 | 管中流动 | [7. 管中流动](#7-管中流动) |
| 第 8 章 | 边界层理论 | [8. 边界层理论](#8-边界层理论) |
| 第 9 章 | 绕流与阻力 | [9. 绕流与阻力](#9-绕流与阻力) |

---

## 0. 数学基础（梯度、散度、旋度与算子）

### Q 1｜梯度、散度、旋度与各种算子怎么理解？（2026-10-08）

**问题**：流体力学书里有很多梯度、旋度、散度符号，以及各种算子之间的相乘、点乘、叉乘，非常难，希望系统讲解。

**解答**：

**核心思想：∇ 是一个「长得像向量的求导算子」**

$$
\nabla = \mathbf{i}\frac{\partial}{\partial x} + \mathbf{j}\frac{\partial}{\partial y} + \mathbf{k}\frac{\partial}{\partial z}
$$

它形式上是一个向量，但三个「分量」是偏导运算，本身必须作用到某个场上才有意义。因为像向量，所以参与三种乘法：

| 作用方式 | 符号 | 结果类型 | 名称 |
|---------|------|---------|------|
| 乘到标量上 | $\nabla \phi$ | 向量 | 梯度 gradient |
| 与向量点乘 | $\nabla \cdot \mathbf{A}$ | 标量 | 散度 divergence |
| 与向量叉乘 | $\nabla \times \mathbf{A}$ | 向量 | 旋度 curl |

**1. 梯度 $\nabla\phi$**：指向标量场增大最快的方向。
$$\nabla \phi = \left(\frac{\partial \phi}{\partial x},\frac{\partial \phi}{\partial y},\frac{\partial \phi}{\partial z}\right)$$
例：压力梯度力 $-\nabla p$（流体从高压流向低压）。

**2. 散度 $\nabla\cdot\mathbf{A}$**：衡量矢量场「发散/汇聚」程度，结果是标量。
$$\nabla \cdot \mathbf{A} = \frac{\partial A_x}{\partial x}+\frac{\partial A_y}{\partial y}+\frac{\partial A_z}{\partial z}$$
例：不可压缩流体连续性方程 $\nabla\cdot\mathbf{v}=0$（体积膨胀率为零）。

**3. 旋度 $\nabla\times\mathbf{A}$**：衡量矢量场「旋转」程度，用行列式展开。
$$\nabla \times \mathbf{A} = \begin{vmatrix}\mathbf{i}&\mathbf{j}&\mathbf{k}\\ \partial_x&\partial_y&\partial_z\\ A_x&A_y&A_z\end{vmatrix}$$
例：涡量 $\boldsymbol\omega=\nabla\times\mathbf{v}$，无旋流动时 $\nabla\times\mathbf{v}=0$。

**4. 拉普拉斯算子 $\nabla^2=\nabla\cdot\nabla$**：二阶导之和。
$$\nabla^2 = \frac{\partial^2}{\partial x^2}+\frac{\partial^2}{\partial y^2}+\frac{\partial^2}{\partial z^2}$$
作用在向量上时逐个分量作用；例：粘性项 $\mu\nabla^2\mathbf{v}$。

**物理意义对照总表**：

| 运算 | 物理含义 | 流体力学例子 |
|------|---------|-------------|
| 梯度 $\nabla p$ | 标量变化最快方向 | 压力梯度力 $-\nabla p$ |
| 散度 $\nabla\cdot\mathbf{v}$ | 体积膨胀/源汇 | 连续性方程 $\nabla\cdot\mathbf{v}=0$ |
| 旋度 $\nabla\times\mathbf{v}$ | 旋转/涡量 | $\boldsymbol\omega=\nabla\times\mathbf{v}$ |
| 拉普拉斯 $\nabla^2\mathbf{v}$ | 二阶扩散 | 粘性项 $\mu\nabla^2\mathbf{v}$ |

**必须掌握的恒等式**：
1. 梯度无旋：$\nabla\times(\nabla\phi)=0$
2. 旋度无散：$\nabla\cdot(\nabla\times\mathbf{A})=0$
3. 旋度的旋度：$\nabla\times(\nabla\times\mathbf{A})=\nabla(\nabla\cdot\mathbf{A})-\nabla^2\mathbf{A}$

**最容易晕的组合 $(\mathbf{v}\cdot\nabla)\mathbf{v}$**（物质导数的对流项）：
$$\mathbf{v}\cdot\nabla = u\frac{\partial}{\partial x}+v\frac{\partial}{\partial y}+w\frac{\partial}{\partial z}$$
先拼成一个**标量算子**，再逐个分量作用到 $\mathbf{v}$ 上。注意 $\mathbf{v}\cdot\nabla$（算子）与 $\nabla\cdot\mathbf{v}$（散度，标量）是两回事。恒等式：
$$(\mathbf{v}\cdot\nabla)\mathbf{v} = \nabla\left(\frac{|\mathbf{v}|^2}{2}\right) - \mathbf{v}\times(\nabla\times\mathbf{v})$$

**「乘法」种类总结**：

| 类型 | 符号 | 输入→输出 | 例子 |
|------|------|----------|------|
| 标量乘标量 | $ab$ | 数·数→数 | $\rho T$ |
| 标量乘向量 | $\phi\mathbf{A}$ | 数·向量→向量 | $\rho\mathbf{v}$ |
| 点乘 | $\mathbf{A}\cdot\mathbf{B}$ | 向量·向量→标量 | $\mathbf{v}\cdot\nabla p$ |
| 叉乘 | $\mathbf{A}\times\mathbf{B}$ | 向量·向量→向量 | $\boldsymbol\omega\times\mathbf{v}$ |
| 并矢（张量积） | $\mathbf{A}\mathbf{B}$ | 向量·向量→二阶张量 | $\rho\mathbf{v}\mathbf{v}$ |

---

### Q 14｜奥高公式与场论基本运算公式（2026-10-08）

**问题**：奥高公式是什么？场论里的基本运算公式有哪些？

**解答**：

**一、奥高公式（高斯公式/散度定理）**：
$$\iiint_V \nabla\cdot\mathbf{A}\,dV=\oiint_S \mathbf{A}\cdot\mathbf{n}\,dS=\oiint_S \mathbf{A}\cdot d\mathbf{S}$$
**物理意义**：体积内散度（源）的总和 = 穿过边界的净通量。

**三大积分定理**：

| 定理 | 公式 | 联系 |
|------|------|------|
| 奥高公式 | $\iiint_V \nabla\cdot\mathbf{A}\,dV=\oiint_S \mathbf{A}\cdot d\mathbf{S}$ | 体积分 ↔ 面积分 |
| 斯托克斯公式 | $\iint_S(\nabla\times\mathbf{A})\cdot d\mathbf{S}=\oint_C \mathbf{A}\cdot d\mathbf{r}$ | 面积分 ↔ 线积分 |
| 格林公式 | $\iint_D \nabla\cdot\mathbf{A}\,dA=\oint_C \mathbf{A}\cdot\mathbf{n}\,ds$ | 奥高的二维版 |

**二、场论基本运算公式**：

1. 梯度 $\nabla\phi=(\partial\phi/\partial x,\partial\phi/\partial y,\partial\phi/\partial z)$（向量）
2. 散度 $\nabla\cdot\mathbf{A}=\partial A_x/\partial x+\partial A_y/\partial y+\partial A_z/\partial z$（标量）
3. 旋度 $\nabla\times\mathbf{A}$（行列式展开，向量）
4. 拉普拉斯 $\nabla^2\phi=\nabla\cdot(\nabla\phi)$（二阶导之和）

**核心恒等式**：
- 梯度无旋 $\nabla\times(\nabla\phi)=0$；旋度无散 $\nabla\cdot(\nabla\times\mathbf{A})=0$
- 散度乘积法则 $\nabla\cdot(\phi\mathbf{A})=\phi\nabla\cdot\mathbf{A}+\mathbf{A}\cdot\nabla\phi$（= Q12 的恒等式）
- 旋度乘积法则 $\nabla\times(\phi\mathbf{A})=\phi(\nabla\times\mathbf{A})+(\nabla\phi)\times\mathbf{A}$
- 旋度的旋度 $\nabla\times(\nabla\times\mathbf{A})=\nabla(\nabla\cdot\mathbf{A})-\nabla^2\mathbf{A}$（推导 N-S 方程关键）

**三、在流体力学中的用途**：
- 奥高公式 → 把守恒定律积分形式变微分形式（连续性、动量、能量方程都靠它）
- $\nabla\cdot(\rho\mathbf{v})=\rho\nabla\cdot\mathbf{v}+\mathbf{v}\cdot\nabla\rho$ → 连续性方程
- 旋度的旋度 → N-S 方程粘性项（不可压缩 $\nabla\cdot\mathbf{v}=0$ 时 $\nabla\times(\nabla\times\mathbf{v})=-\nabla^2\mathbf{v}$）
- $\nabla\times(\nabla\phi)=0$ → 无旋流动判据

**示范（奥高公式推连续性方程）**：质量守恒积分形式 $\dfrac{d}{dt}\iiint_V\rho\,dV=-\oiint_S\rho\mathbf{v}\cdot d\mathbf{S}$，用奥高公式得 $\iiint_V[\partial\rho/\partial t+\nabla\cdot(\rho\mathbf{v})]dV=0$，对任意 $V$ 成立，故被积函数为零 → $\dfrac{\partial\rho}{\partial t}+\nabla\cdot(\rho\mathbf{v})=0$。

### Q 20｜核心恒等式的物理意义与推导（2026-10-09）

**问题**：必须掌握的恒等式，物理意义是什么？推导过程是什么？

**解答**：

**1. 梯度无旋 $\nabla\times(\nabla\phi)=0$**
- 物理：梯度场无旋（箭头从峰值发散，不绕圈）。
- 推导：$[\nabla\times(\nabla\phi)]_x=\dfrac{\partial^2\phi}{\partial y\partial z}-\dfrac{\partial^2\phi}{\partial z\partial y}=0$（混合偏导可交换）。
- 应用：无旋流动 ⟺ 有速度势 $\mathbf{v}=\nabla\phi$。

**2. 旋度无散 $\nabla\cdot(\nabla\times\mathbf{A})=0$**
- 物理：旋度场无散（旋转箭头绕圈走，无源无汇）。
- 推导：六项二阶导两两相消（混合偏导可交换）。
- 应用：涡量 $\nabla\cdot\boldsymbol{\omega}=0$，涡线不中断。

**3. 散度乘积法则 $\nabla\cdot(\phi\mathbf{A})=\phi\nabla\cdot\mathbf{A}+\mathbf{A}\cdot\nabla\phi$**
- 推导：$\dfrac{\partial(\phi A_x)}{\partial x}=\phi\dfrac{\partial A_x}{\partial x}+A_x\dfrac{\partial\phi}{\partial x}$，三项相加分组。
- 应用：$\nabla\cdot(\rho\mathbf{v})=\rho\nabla\cdot\mathbf{v}+\mathbf{v}\cdot\nabla\rho$（连续性方程）。

**4. 旋度的旋度 $\nabla\times(\nabla\times\mathbf{A})=\nabla(\nabla\cdot\mathbf{A})-\nabla^2\mathbf{A}$**
- 推导（$x$ 分量）：$[\nabla\times(\nabla\times\mathbf{A})]_x=\dfrac{\partial^2A_y}{\partial y\partial x}-\dfrac{\partial^2A_x}{\partial y^2}-\dfrac{\partial^2A_x}{\partial z^2}+\dfrac{\partial^2A_z}{\partial z\partial x}$，与 $[\nabla(\nabla\cdot\mathbf{A})-\nabla^2\mathbf{A}]_x$ 逐项相等。
- 应用：不可压缩 $\nabla\cdot\mathbf{v}=0$ 时 $\nabla\times(\nabla\times\mathbf{v})=-\nabla^2\mathbf{v}$，即 $\nabla^2\mathbf{v}=-\nabla\times\boldsymbol{\omega}$，是 N-S 粘性项与涡量方程的关键。

**共同技巧**：前两个靠「混合偏导可交换」；乘积法则靠普通乘积法则；旋度的旋度靠逐分量展开对比。

### Q 21｜梯度、旋度、散度的物理含义与梯度-势的关系（2026-10-09）

**问题**：讲解梯度、旋度、散度的物理含义；梯度和势有什么关系？

**解答**：

**一、三个算子的物理含义（直观类比）**：
- **梯度 $\nabla\phi$**：最陡方向 + 变化率（山坡坡度）。指向标量场增大最快的方向。
- **散度 $\nabla\cdot\mathbf{A}$**：源/汇强度（水龙头/下水口）。>0 有源，<0 有汇，=0 无源汇（不可压缩 $\nabla\cdot\mathbf{v}=0$）。
- **旋度 $\nabla\times\mathbf{A}$**：旋转强度和转轴方向（小桨叶转不转）。涡量 $\boldsymbol{\omega}=\nabla\times\mathbf{v}$，=0 无旋。

**二、梯度与势的关系（核心）**：
- 势是标量场，「存储」矢量场信息；梯度把它变成矢量场。
- 核心关系：$\boxed{\text{矢量场}=-\nabla(\text{势})}$（负号表示从高势到低势）。

**例子**：

| 势（标量） | 场（梯度） |
|-----------|-----------|
| 重力势能 $U=mgh$ | 重力 $-\nabla U=-mg\mathbf{k}$ |
| 电势 $V$ | 电场 $-\nabla V$ |
| 压力 $p$ | 压力梯度力 $-\nabla p$ |
| 温度 $T$ | 热流 $-\nabla T$ |

**流体速度势**：无旋流动 $\mathbf{v}=\nabla\phi$（不带负号）。

**关键定理**：$\mathbf{v}=\nabla\phi\Rightarrow\nabla\times\mathbf{v}=\nabla\times(\nabla\phi)=0$，故：
$$\text{有势（}\mathbf{v}=\nabla\phi\text{）}\Longleftrightarrow\text{无旋（}\nabla\times\mathbf{v}=0\text{）}$$

**三条铁律串起三者**：
- 势 → 梯度 → 场（$\nabla\phi$）；
- 梯度场无旋 $\nabla\times(\nabla\phi)=0$（有势必无旋）；
- 旋度场无散 $\nabla\cdot(\nabla\times\mathbf{A})=0$（旋转不生源）。

### Q 22｜纠正：是「梯度无旋」非「梯度无散」；重力的无旋与无散（2026-10-09）

**问题**：「梯度无散」是什么意思？重力的梯度无散如何理解？

**解答**：

**先纠正误解**：正确的是「**梯度无旋**」$\nabla\times(\nabla\phi)=0$，不存在「梯度无散」。梯度的散度是拉普拉斯 $\nabla\cdot(\nabla\phi)=\nabla^2\phi$，一般**不为零**。

**反例**：$\phi=x^2$，$\nabla\phi=2x$，其散度 $\nabla\cdot(\nabla\phi)=2\neq0$，故梯度不无散。

**重力的正确性质**：重力 $\mathbf{g}=-\nabla U$ 是梯度场，所以：

| 性质 | 符号 | 对重力 | 物理意义 |
|------|------|--------|---------|
| 无旋 | $\nabla\times\mathbf{g}=0$ | 恒成立 | 重力是保守力，不打转 |
| 无散 | $\nabla\cdot\mathbf{g}=0$ | 不恒成立 | 见下 |

- **均匀重力场**（流体力学常用 $\mathbf{g}=(0,0,-g)$）：常数矢量，$\nabla\cdot\mathbf{g}=0$（无散是因为「常数」，不是「梯度」）。
- **一般重力场**（点质量）：$\nabla\cdot\mathbf{g}=-4\pi G\rho$（泊松方程），质量是重力的「源」，有质量处散度不为零。

**核心**：梯度 ⇒ 无旋（永远成立）；梯度 ⇒ 无散（错误，梯度散度是 $\nabla^2\phi$）。重力必无旋，是否无散看具体情形。

---

## 1. 流体及其物理性质

### Q 2｜体积弹性模量 $K=-\dfrac{\Delta p}{\Delta V/V}$ 是什么？如何推导？（2026-10-08）

**问题**：公式 $K=-\dfrac{\Delta p}{\Delta V/V}$ 是什么？如何推导出来？

**解答**：

**是什么**：$K$ 是**体积弹性模量（bulk modulus）**，描述流体的可压缩性。
- $\Delta p$：压强变化量；$\Delta V/V$：体积相对变化量（体积应变）。
- $K$ 越大，流体越难压缩。

**这个式子是怎么来的（推导依据）**：

体积弹性模量本质上是固体胡克定律向「体积压缩」这一维度的推广，属于**定义式**。

1. **胡克定律的类比**。固体一维拉伸：$\sigma=E\varepsilon$（应力 = 弹性模量 × 应变）。把三个量对应到体积压缩上：
   - 应力 $\sigma$ → 压应力 $\Delta p$（压强就是单位面积受力，单位 Pa，与应力同量纲）
   - 应变 $\varepsilon$ → 体积应变 $\Delta V/V$（无量纲）
   - 弹性模量 $E$ → 体积弹性模量 $K$

   于是「模量 = 应力 ÷ 应变」就变成 $K=\dfrac{\Delta p}{\Delta V/V}$。

2. **线性关系的实验基础**。压强变化不大时，实验发现 $\Delta p$ 与 $-\Delta V/V$ 成正比（压得越多、缩得越多，且是线性）：
   $$\Delta p = K\left(-\frac{\Delta V}{V}\right)$$
   这个比例系数 $K$ 就是体积弹性模量，写成定义式即 $K=-\dfrac{\Delta p}{\Delta V/V}$。

**为什么有负号**：加压时 $\Delta p>0$ 而体积减小 $\Delta V<0$，所以 $\Delta V/V<0$。加负号使 $K$ 保持为正，符合「模量为正」的习惯。

**从定义式到微分（精确）形式**（严格用微分 $K=-V\dfrac{dp}{dV}$）：

由质量守恒 $m=\rho V=\text{常数}$，微分得：
$$\rho\,dV+V\,d\rho=0 \;\Rightarrow\; \frac{dV}{V}=-\frac{d\rho}{\rho}$$

代回：
$$K=-\frac{dp}{dV/V}=-\frac{dp}{-d\rho/\rho}=\rho\,\frac{dp}{d\rho}$$

所以两个等价写法：
$$\boxed{\,K=-V\frac{dp}{dV}=\rho\,\frac{dp}{d\rho}\,}$$

**与压缩系数的关系**：$\beta=\dfrac{1}{K}=-\dfrac{1}{V}\dfrac{dV}{dp}=\dfrac{1}{\rho}\dfrac{d\rho}{dp}$（$K$ 大则 $\beta$ 小，难压缩）。

**重要应用（声速）**：$a=\sqrt{\dfrac{dp}{d\rho}}=\sqrt{\dfrac{K}{\rho}}$
- 等温理想气体：$K=p$，$a=\sqrt{RT}$
- 等熵（绝热）理想气体：$K=\gamma p$，$a=\sqrt{\gamma RT}$（实际声速接近绝热）

---

---

## 2. 流体静力学

*（待记录问答）*

---

## 3. 流体运动学

### Q 3｜拉格朗日描述法与欧拉描述法的区别与互换（含例题）（2026-10-08）

**问题**：拉格朗日描述法和欧拉描述法的思想区别在哪？如何互换？请给例题并详细解答。

**解答**：

**一、思想区别**

- **拉格朗日法（质点法）**：追踪每个流体质点。用质点初始位置 $(a,b,c)$ 作标签，描述 $x=x(a,b,c,t)$。像「跟踪一片落叶漂到哪」。
- **欧拉法（空间点法/场法）**：固定在空间点观察。用空间坐标 $(x,y,z)$ 描述速度场 $\mathbf{v}=\mathbf{v}(x,y,z,t)$。像「站在桥上测某点流速」。
- 欧拉法更常用（工程上关心固定位置的流速压力）；拉格朗日法物理图像直观。

| | 拉格朗日 | 欧拉 |
|---|---|---|
| 像什么 | 跟踪落叶 | 桥上定点测速 |
| 自变量 | 标签 $(a,b,c)$+$t$ | 坐标 $(x,y,z)$+$t$ |
| 加速度 | $\partial^2 x/\partial t^2$ | 物质导数 $D\mathbf{v}/Dt$ |

**二、互换方法**

- **拉氏 → 欧氏**：① 求速度 $u=\partial x/\partial t$ 等（$a,b,c$ 当常数）；② 由位置函数反解 $a,b,c$ 用 $x,y,z,t$ 表示，代入消去。
- **欧氏 → 拉氏**：① 写 $\dfrac{dx}{dt}=u(x,y,z,t)$ 等；② 解常微分方程，用初条件 $x(t_0)=a$ 定常数。

**三、例题**

**例 1（拉→欧）**：已知 $x=a e^{2t},\ y=b e^{-t},\ z=c$。
求速度：$u=2a e^{2t}=2x$，$v=-b e^{-t}=-y$，$w=0$。
**答案**：$u=2x,\ v=-y,\ w=0$。

**例 2（拉→欧，刚体旋转）**：已知 $x=a\cos\omega t-b\sin\omega t,\ y=a\sin\omega t+b\cos\omega t,\ z=c$。
$u=\partial x/\partial t=-\omega y$，$v=\partial y/\partial t=\omega x$，$w=0$。
**答案**：$u=-\omega y,\ v=\omega x,\ w=0$（绕 $z$ 轴刚性旋转）。

**例 3（欧→拉）**：已知 $u=kx,\ v=ky,\ w=0$。
解 $\dfrac{dx}{dt}=kx\Rightarrow x=a e^{kt}$，同理 $y=b e^{kt}$，$z=c$。
**答案**：$x=a e^{kt},\ y=b e^{kt},\ z=c$（与例 1 互为逆运算）。

**例 4（欧氏求加速度）**：已知 $u=xt,\ v=y,\ w=0$。
用物质导数：
- $Du/Dt=\partial u/\partial t+u\partial u/\partial x+v\partial u/\partial y=x+(xt)t=x(1+t^2)$
- $Dv/Dt=y$

**答案**：$\mathbf{a}=(x(1+t^2),\ y,\ 0)$。其中 $x$ 是局部加速度（速度场随时间变），$xt^2$ 是迁移加速度（质点流到不同位置）。

### Q 4｜流线、迹线、脉线的定义与区别（含例题）（2026-10-08）

**问题**：重点复习流线和迹线（顺带脉线），三者如何区分？怎么求？

**解答**：

**一、定义**

1. **流线（streamline）**：某瞬时，线上各点切线方向与该点速度方向一致的曲线（欧拉视角，瞬时快照）。
   - 方程：$\dfrac{dx}{u}=\dfrac{dy}{v}=\dfrac{dz}{w}$（$t$ **固定**当参数）。
2. **迹线（pathline/轨迹线）**：一个流体质点在一段时间内的运动轨迹（拉格朗日视角，时间累积）。
   - 方程：$\dfrac{dx}{dt}=u,\ \dfrac{dy}{dt}=v,\ \dfrac{dz}{dt}=w$（$t$ 为**自变量**，积分）。
3. **脉线（streakline/染色线）**：同一时刻，先后经过某固定点的所有质点连成的线（如烟囱的烟）。

**二、核心结论（必考）**

| 流动类型 | 三者关系 |
|---|---|
| 定常流动 | 流线 = 迹线 = 脉线（重合） |
| 非定常流动 | 三者一般不重合 |

**三、例题**

**例 1（定常求流线）**：$u=x,\ v=-y$。
流线：$\dfrac{dx}{x}=\dfrac{dy}{-y}\Rightarrow \ln(xy)=C\Rightarrow \boxed{xy=C}$（双曲线族）。

**例 2（同场求迹线，验证重合）**：$u=x,\ v=-y$。
迹线：$x=Ae^t,\ y=Be^{-t}\Rightarrow xy=AB$（常数）。与流线重合（定常流）。

**例 3（非定常，流线≠迹线）**：$u=1,\ v=t$。
- 流线（$t$ 固定）：$\dfrac{dx}{1}=\dfrac{dy}{t}\Rightarrow \boxed{y=tx+C}$（直线族，斜率随时间变）。
- 迹线（$t$ 积分）：$x=t+a$，$y=t^2/2+b$，消 $t$ 得 $\boxed{y=b+\dfrac{(x-a)^2}{2}}$（抛物线）。
- 对比：流线是直线、迹线是抛物线，二者不同（非定常流）。

**四、直觉辨析：迹线切线也沿速度方向，为何与流线不同？**

两条线的切线**都沿速度方向**，但沿的是「**不同时刻**」的速度：

| | 迹线 | 流线 |
|---|---|---|
| 谁的轨迹 | 同一质点一路走过 | 某固定时刻全场速度方向线 |
| 切线 = 哪个速度 | 质点**经过该点那一刻**的速度 | 该点**此刻（同一 $t^*$）**的速度 |
| 各点对应时间 | 各不相同（递增） | 完全相同 |
| 本质 | 历史累积（拉格朗日） | 瞬时快照（欧拉） |

- 迹线 = 一个质点**过去**各时刻速度的累积；流线 = **现在**这一时刻速度的快照。速度场随时间变，过去与现在方向不同，故两线不重合。
- 比喻：迹线 = 一辆车实际开过的 GPS 轨迹；流线 = 某瞬间马路上所有车「车头朝向」连成的线。
- 定常时速度场不变，「过去累积 = 现在快照」，二者才重合。

### Q 5｜随体、随体坐标、随体导数的含义与计算（2026-10-08）

**问题**：「随体」是什么意思？随体坐标、随体导数如何理解、如何计算？

**解答**：

**一、随体**：= 跟随流体质点（material/substantial），拉格朗日思想的延伸。相对概念是「当地」（站在固定点不动）。

**二、随体坐标**：贴在质点上、随质点运动的坐标 $(a,b,c)$（= 拉格朗日坐标）。质点标签不变，但空间位置 $(x,y,z)$ 时刻在变。

**三、随体导数（物质导数）**：跟随质点的物理量变化率。
$$\frac{D}{Dt}=\frac{\partial}{\partial t}+(\mathbf{v}\cdot\nabla)$$
对温度场：
$$\frac{DT}{Dt}=\frac{\partial T}{\partial t}+u\frac{\partial T}{\partial x}+v\frac{\partial T}{\partial y}+w\frac{\partial T}{\partial z}$$

**两个部分（温度计类比）**：
- 局部导数 $\dfrac{\partial T}{\partial t}$：站在原地，温度场本身随时间变（太阳把河晒暖）。
- 迁移导数 $(\mathbf{v}\cdot\nabla)T$：漂到温度不同的位置（船漂到上下游水温不同处）。
- 随体导数 = 两者之和（随体运动的温度计感受到的总变化）。

**四、两种算法**：
1. **欧拉法**：直接代入链式公式（最常用）。
2. **拉格朗日法**：把 $x=x(a,b,c,t)$ 代入得 $T(a,b,c,t)$，固定 $a,b,c$ 对 $t$ 求偏导 $\left.\dfrac{\partial T}{\partial t}\right|_{a,b,c}$。结果与欧拉法一致。

**五、例题**：$u=x,\ v=-y$，$T=x^2+t y$。
- 欧拉法：$\dfrac{DT}{Dt}=y+2x^2-yt=2x^2+y(1-t)$。
- 拉格朗日法：轨迹 $x=ae^t,\ y=be^{-t}$，$T=a^2e^{2t}+tbe^{-t}$，求偏导得 $2a^2e^{2t}+be^{-t}(1-t)=2x^2+y(1-t)$。两法一致。

**六、与加速度的关系**：随体导数作用于速度即加速度
$$\mathbf{a}=\frac{D\mathbf{v}}{Dt}=\frac{\partial\mathbf{v}}{\partial t}+(\mathbf{v}\cdot\nabla)\mathbf{v}$$

**术语对照**：随体导数=物质导数=实质导数=全导数（$D/Dt$）；局部导数=当地导数=时变导数（$\partial/\partial t$）；迁移导数=位变导数=对流导数（$(\mathbf{v}\cdot\nabla)$）；随体坐标=物质坐标=拉格朗日坐标 $(a,b,c)$。

### Q 6｜欧拉描述中 $x,y,z$ 为何是时间的函数？对随体导数有何影响？（2026-10-08）

**问题**：直角坐标欧拉描述 $(x,y,z,t)$ 中，为什么 $x,y,z$ 是时间的函数？对求随体导数有什么影响？

**解答**：

**关键澄清**：欧拉描述本身，$(x,y,z,t)$ 是**四个独立变量**，$x,y,z$ **不是**时间的函数。

**那为何说「$x,y,z$ 是时间的函数」？** 只在求随体导数、切换成「跟着质点走」时才成立。沿质点轨迹 $x=x(t),\ y=y(t),\ z=z(t)$，位置才是时间的函数，且 $u=dx/dt$ 等。

**对随体导数的影响（根本原因）**：用链式法则，
$$\frac{D\phi}{Dt}=\frac{\partial\phi}{\partial t}+\frac{\partial\phi}{\partial x}\frac{dx}{dt}+\frac{\partial\phi}{\partial y}\frac{dy}{dt}+\frac{\partial\phi}{\partial z}\frac{dz}{dt}=\frac{\partial\phi}{\partial t}+(\mathbf{v}\cdot\nabla)\phi$$

**迁移项 $(\mathbf{v}\cdot\nabla)\phi$ 完全来自「$x,y,z$ 是时间的函数」**：

| 情况 | $x,y,z$ 是否随时间变 | 结果 |
|---|---|---|
| 站在原地（欧拉固定点） | 否（$dx/dt=0$） | 只有 $\partial\phi/\partial t$ |
| 跟着质点（随体） | 是（$dx/dt=u$） | 多出迁移项，得 $D\phi/Dt$ |

**例**：一维 $T=x+t$，$u=1$。
- 欧拉：$\dfrac{DT}{Dt}=1+1\cdot 1=2$。
- 拉格朗日：轨迹 $x(t)=x_0+t$（体现 $x$ 是时间的函数），$T=(x_0+t)+t=x_0+2t$，求导得 $2$。
- 拆解：局部 $=1$（温度场本身升温），迁移 $=1$（质点漂向高温区）。迁移项存在正因 $x(t)$ 随时间变。

### Q 7｜迁移导数 $(\mathbf{v}\cdot\nabla)\phi$ 的具体运算与物理意义（2026-10-08）

**问题**：$\dfrac{D}{Dt}$ 具体是怎么运算的？重点讲迁移导数 $(\mathbf{v}\cdot\nabla)\phi$ 如何计算、物理含义是什么。

**解答**：

**一、物质导数 = 当地导数 + 迁移导数**

$$\frac{D\phi}{Dt}=\underbrace{\frac{\partial\phi}{\partial t}}_{\text{当地导数}}+\underbrace{(\mathbf{v}\cdot\nabla)\phi}_{\text{迁移导数}}$$

三维展开（速度分量 $u,v,w$）：

$$\frac{D\phi}{Dt}=\frac{\partial\phi}{\partial t}+u\frac{\partial\phi}{\partial x}+v\frac{\partial\phi}{\partial y}+w\frac{\partial\phi}{\partial z}$$

**二、迁移导数的来历（链式法则）**

质点位置 $\mathbf{x}=\mathbf{x}(t)$，速度 $\mathbf{v}=\dfrac{d\mathbf{x}}{dt}$。对 $\phi(\mathbf{x}(t),t)$ 求全导：

$$\frac{D\phi}{Dt}=\frac{\partial\phi}{\partial t}+\frac{\partial\phi}{\partial x}\frac{dx}{dt}+\frac{\partial\phi}{\partial y}\frac{dy}{dt}+\frac{\partial\phi}{\partial z}\frac{dz}{dt}$$

因 $\dfrac{dx}{dt}=u,\ \dfrac{dy}{dt}=v,\ \dfrac{dz}{dt}=w$，迁移项 $=u\dfrac{\partial\phi}{\partial x}+v\dfrac{\partial\phi}{\partial y}+w\dfrac{\partial\phi}{\partial z}$。**迁移导数正是「质点速度 × 空间梯度」的链式法则结果。**

**三、迁移导数的具体运算（重点）**

$(\mathbf{v}\cdot\nabla)$ 是**标量算子**（速度点乘 ∇），先拼成：

$$\mathbf{v}\cdot\nabla=u\frac{\partial}{\partial x}+v\frac{\partial}{\partial y}+w\frac{\partial}{\partial z}$$

再作用到 $\phi$ 上。它等于**速度与梯度的点积**：

$$(\mathbf{v}\cdot\nabla)\phi=\mathbf{v}\cdot(\nabla\phi)$$

进一步可写成**速度大小 × 沿速度方向的方向导数**：

$$(\mathbf{v}\cdot\nabla)\phi=|\mathbf{v}|\cdot\frac{\partial\phi}{\partial s}$$

其中 $\dfrac{\partial\phi}{\partial s}$ 是沿速度方向的方向导数。**迁移导数 = 质点沿运动方向前进时，单位时间「扫过」的物理量变化。**

**四、物理含义**

> 质点一边运动，一边流进物理量分布不均匀的区域，导致感受到的 $\phi$ 在变。

- 当地导数：站在原地看（$\mathbf{v}=0$ 时只剩它）。
- 迁移导数：漂到不同位置（空间分布不均匀 $\nabla\phi\neq0$ 才有）。

**五、经典例子（定常场里迁移≠0）**

温度场 $T(x)=100-10x$（定常，$\dfrac{\partial T}{\partial t}=0$），$u=5$ m/s 沿 $+x$ 流。

- 当地导数：$\dfrac{\partial T}{\partial t}=0$
- 迁移导数：$u\dfrac{\partial T}{\partial x}=5\times(-10)=-50$ °C/s

$$\frac{DT}{Dt}=0+(-50)=-50\ \text{°C/s}$$

每个固定点温度不变，但质点每秒流到低 50°C 处，**感受到温度以 -50°C/s 下降**。

**六、对速度本身 = 加速度（迁移加速度）**

$$\mathbf{a}=\frac{D\mathbf{v}}{Dt}=\frac{\partial\mathbf{v}}{\partial t}+(\mathbf{v}\cdot\nabla)\mathbf{v}$$

$x$ 分量：$a_x=\dfrac{\partial u}{\partial t}+u\dfrac{\partial u}{\partial x}+v\dfrac{\partial u}{\partial y}+w\dfrac{\partial u}{\partial z}$。定常流 $\dfrac{\partial\mathbf{v}}{\partial t}=0$ 时，质点从低速区流到高速区（如收缩管）仍有迁移加速度。

**七、实用判断**

| 情形 | 当地导数 | 迁移导数 | 物质导数 |
|------|---------|---------|---------|
| 定常场 $\partial/\partial t=0$ | 0 | 可能 ≠0 | 可能 ≠0 |
| 均匀场 $\nabla\phi=0$ | 可能 ≠0 | 0 | =当地导数 |

> **定常 ≠ 无变化**：只要 $\nabla\phi\neq0$ 且质点流动，迁移导数就不为零。

**八、物理含义的精炼总结与「如何体现」**

**一句话**：质点一边随流运动，一边「撞进」物理量空间分布不均匀的区域，位置变了，感受到的 $\phi$ 也在变。它是「速度 × 梯度」：$(\mathbf{v}\cdot\nabla)\phi=\mathbf{v}\cdot(\nabla\phi)=|\mathbf{v}|\dfrac{\partial\phi}{\partial s}$。

**如何体现（两个必要条件，缺一不可）**：

| 条件 | 缺了会怎样 |
|---|---|
| ① 质点要动 $\mathbf{v}\neq0$ | 静止流体迁移项 = 0 |
| ② 场要不均匀 $\nabla\phi\neq0$ | 均匀场迁移项 = 0 |

**三个真实体现**：
1. 收缩管加速（定常流）：$\partial u/\partial t=0$ 但 $\partial u/\partial x\neq0$，$a_x=u\dfrac{\partial u}{\partial x}$ —— 管壁定点看速度不变，质点却经历加速。
2. 河水温差：船漂过「上游热、下游冷」的定常场，温度计读数变化 = 船速 × 温度梯度。
3. 污染物输运：定点浓度不变，但下游不断流来新污染物。

**最深刻的体现（非线性）**：$\phi=\mathbf{v}$ 时迁移项 $(\mathbf{v}\cdot\nabla)\mathbf{v}$ 是速度二次项 → N-S 方程非线性的根源（湍流、对流涡、难求解）。

---

### Q 8｜为什么「迹线不能包含时间」？（2026-10-08）

**问题**：老师说「迹线不能包含时间」，该如何理解？

**解答**：

**含义**：迹线方程最终要写成只含 $(x,y,z)$ 的曲线方程，必须**消去时间 $t$**。

**区分两个概念**：

| 名称 | 是否含 $t$ | 意义 |
|------|-----------|------|
| 运动方程（拉格朗日描述） | 含 $t$ | 质点 $(a,b,c)$ 在 $t$ 时刻到达哪一点 |
| 迹线（几何曲线） | 不含 $t$ | 质点走出的曲线长什么样 |

**为什么**：迹线是空间里一条固定的曲线，一旦选定质点就确定、不再随时间变。$t$ 只是描图参数（如同参数方程画圆的 $\theta$），画完应消去。

**做法（消去 $t$）**：例 $u=1,\ v=t$：
1. 运动方程：$x=t+a$，$y=t^2/2+b$（含 $t$）。
2. 消 $t$：$t=x-a$ 代入得 $\boxed{y=b+\dfrac{(x-a)^2}{2}}$（不含 $t$）。

**与流线对比**：

| | $t$ 的角色 | 最终方程能否含 $t$ |
|---|---|---|
| 迹线 | 曲线参数（走到哪） | 不能含（必须消去） |
| 流线 | 时刻参数（哪一刻） | 可以含（表示不同时刻的流线） |

**注意**：拉格朗日描述 $x=x(a,b,c,t)$ 含 $t$ 是对的（那是运动方程）；只有题目问「迹线」时才需再消去 $t$。

### Q 9｜亥姆霍兹速度分解定理：为何把速度梯度拆成对称+反对称？（2026-10-08）

**问题**：亥姆霍兹速度分解定理中，为什么要将九个偏导数组成的方程拆成一个对称方阵和一个反对称方阵？

**解答**：

**一、九个偏导数的来历**：相邻两点速度差（泰勒展开）$\delta\mathbf{v}=\nabla\mathbf{v}\cdot\delta\mathbf{r}$，其中 $\nabla\mathbf{v}=\dfrac{\partial u_i}{\partial x_j}$ 是速度梯度张量（9 个分量）。

**二、数学必然性**：任意二阶张量**唯一**分解为对称 + 反对称：
$$A_{ij}=\frac{A_{ij}+A_{ji}}{2}+\frac{A_{ij}-A_{ji}}{2}$$
所以：
$$\frac{\partial u_i}{\partial x_j}=\underbrace{\frac{1}{2}\left(\frac{\partial u_i}{\partial x_j}+\frac{\partial u_j}{\partial x_i}\right)}_{\varepsilon_{ij}\ \text{对称（应变率）}}+\underbrace{\frac{1}{2}\left(\frac{\partial u_i}{\partial x_j}-\frac{\partial u_j}{\partial x_i}\right)}_{\Omega_{ij}\ \text{反对称（旋转）}}$$

**三、为什么要拆（核心）**：两部分代表两种本质不同的运动：

1. **对称部分 $\varepsilon_{ij}$（应变率张量）= 变形**：
   - 对角线 $\varepsilon_{xx}=\partial u/\partial x$ 等 = 线变形率；
   - 迹 $\varepsilon_{xx}+\varepsilon_{yy}+\varepsilon_{zz}=\nabla\cdot\mathbf{v}$ = 体积膨胀率（散度）；
   - 非对角线 $\varepsilon_{xy}=\frac{1}{2}(\partial u/\partial y+\partial v/\partial x)$ 等 = 角变形率。

2. **反对称部分 $\Omega_{ij}$（旋转张量）= 旋转**：
   - 只有 3 个独立分量，组成涡量 $\boldsymbol{\omega}=\nabla\times\mathbf{v}$；
   - $\Omega_{ij}\delta x_j=\frac{1}{2}\boldsymbol{\omega}\times\delta\mathbf{r}$，即角速度 $\boldsymbol{\omega}/2$ 的刚体旋转；
   - **旋转不改变形状和体积，不变形、不产生粘性**。

**四、微团运动分解**：微团运动 = 平移 $\mathbf{v}$ + 线变形+角变形（对称 $\varepsilon$）+ 旋转（反对称 $\Omega$）。

**五、实用价值**：
1. $\Omega_{ij}=0 \Leftrightarrow \boldsymbol{\omega}=0$，即无旋流动（势流）判据。
2. 牛顿流体粘性应力只与对称部分有关：$\tau_{ij}=2\mu\varepsilon_{ij}+\lambda\delta_{ij}(\nabla\cdot\mathbf{v})$（旋转不产生粘性）。
3. 散度藏于对称部分的迹（体积膨胀），旋度藏于反对称部分（旋转），统一了这两个算子。

### Q 10｜这些定义量与线变形、角变形、旋转分析的关系（2026-10-08）

**问题**：定义的那些量（应变率张量、旋转张量等）和流体微团的线变形分析、角变形分析、旋转分析有什么关系？

**解答**：

**核心结论**：三种分析**就是**张量分解各分量的物理解读，一一对应。

| 物理分析 | 定义量 | 数学位置 | 公式 |
|---------|--------|---------|------|
| 平移 | 速度 $\mathbf{v}$ | 速度矢量本身 | $\mathbf{v}=(u,v,w)$ |
| 线变形 | 线变形率 | 对称张量**对角线** | $\varepsilon_{xx}=\partial u/\partial x$ 等 3 个 |
| 角变形 | 角变形率 | 对称张量**非对角线 ×2** | $\gamma_{xy}=\partial u/\partial y+\partial v/\partial x=2\varepsilon_{xy}$ |
| 旋转 | 旋转角速度 | 反对称张量 | $\omega_z/2=\frac{1}{2}(\partial v/\partial x-\partial u/\partial y)=-\Omega_{xy}$ |

**物理图景（矩形微团）**：

1. **线变形**：边 $dx$ 两端速度差 $\partial u/\partial x\,dx$，伸长率 $\varepsilon_{xx}=\partial u/\partial x$（只拉长，不变直角）。
2. **角变形 vs 旋转**（都来自非对角梯度 $\partial u/\partial y$、$\partial v/\partial x$）：
   - 水平边因 $\partial v/\partial x$ 翘、竖直边因 $\partial u/\partial y$ 歪。
   - **相加** $\partial u/\partial y+\partial v/\partial x=\gamma_{xy}$ → **角变形**（两边对称合拢，直角变歪，形状改变）。
   - **相减** $\frac{1}{2}(\partial v/\partial x-\partial u/\partial y)=\omega_z/2$ → **旋转**（两边同向转，刚体转动，不变形）。

**关键记忆**：同一对偏导数，相加=角变形（对称），相减=旋转（反对称）。

**总量核对**：线变形率 3 个 + 角变形率 3 个 + 旋转角速度 3 个 = 9 个，恰好等于速度梯度张量 9 个分量——三种分析是对 9 个偏导数的完整物理归类。

**结构图**：
```
∇v（9 分量）
├─ 对称 ε_ij（应变率）→ 变形
│   ├─ 对角线 → 线变形率 ε_xx,ε_yy,ε_zz（之和 = ∇·v 散度 = 体应变率）
│   └─ 非对角线 → 角变形率 γ_xy=2ε_xy 等
└─ 反对称 Ω_ij（旋转）→ 旋转分析（角速度 ω/2，对应涡量 ω=∇×v）
```

### Q 19｜$(\mathbf{v}\cdot\nabla)\mathbf{v}$ 再讲解：$\mathbf{v}$ 是矢量吗？结果是什么？（2026-10-09）

**问题**：$(\mathbf{v}\cdot\nabla)\mathbf{v}$（物质导数对流项）里 $\mathbf{v}$ 是矢量吗？计算得到什么？

**解答**：

**直接回答**：① $\mathbf{v}=(u,v,w)$ **是速度矢量**（3 个分量）；② $(\mathbf{v}\cdot\nabla)\mathbf{v}$ 的结果是**一个矢量**（3 个分量）。

**分两步算（关键）**：

1. **第一步**：$\mathbf{v}\cdot\nabla$ 是点乘，得**标量算子**（还没作用）：
$$\mathbf{v}\cdot\nabla=u\frac{\partial}{\partial x}+v\frac{\partial}{\partial y}+w\frac{\partial}{\partial z}$$

2. **第二步**：把算子作用到 $\mathbf{v}$ 的**每个分量**：
$$(\mathbf{v}\cdot\nabla)\mathbf{v}=\Big((\mathbf{v}\cdot\nabla)u,\ (\mathbf{v}\cdot\nabla)v,\ (\mathbf{v}\cdot\nabla)w\Big)$$

**三分量展开**：
- $(\mathbf{v}\cdot\nabla)u=u\dfrac{\partial u}{\partial x}+v\dfrac{\partial u}{\partial y}+w\dfrac{\partial u}{\partial z}$
- $(\mathbf{v}\cdot\nabla)v=u\dfrac{\partial v}{\partial x}+v\dfrac{\partial v}{\partial y}+w\dfrac{\partial v}{\partial z}$
- $(\mathbf{v}\cdot\nabla)w=u\dfrac{\partial w}{\partial x}+v\dfrac{\partial w}{\partial y}+w\dfrac{\partial w}{\partial z}$

**数值例**：$\mathbf{v}=(x^2y,\ xy^2)$（二维）。
算子 $=x^2y\partial_x+xy^2\partial_y$。
- $x$ 分量：$x^2y\cdot 2xy+xy^2\cdot x^2=3x^3y^2$
- $y$ 分量：$x^2y\cdot y^2+xy^2\cdot 2xy=3x^2y^3$

**结果**：$(\mathbf{v}\cdot\nabla)\mathbf{v}=(3x^3y^2,\ 3x^2y^3)$（矢量）。

**易混对比**：

| 符号 | 类型 |
|------|------|
| $\mathbf{v}\cdot\nabla$ | 标量算子（没作用） |
| $\nabla\cdot\mathbf{v}$ | 标量（散度，已算完） |
| $(\mathbf{v}\cdot\nabla)\mathbf{v}$ | 矢量（3 分量） |
| $(\nabla\cdot\mathbf{v})\mathbf{v}$ | 矢量（但与前一个**不同**） |

$(\mathbf{v}\cdot\nabla)\mathbf{v}\ne(\nabla\cdot\mathbf{v})\mathbf{v}$。上例 $\nabla\cdot\mathbf{v}=4xy$，故 $(\nabla\cdot\mathbf{v})\mathbf{v}=(4x^3y^2,4x^2y^3)\ne(3x^3y^2,3x^2y^3)$。

**物理意义**：迁移加速度（对流加速度），矢量。

### Q 11｜为什么要用随体导数？何时用？与纯时间求导的区别？（2026-10-08）

**问题**：为什么要用随体导数？什么时候要用？它和纯对时间求导有什么区别？

**解答**：

**一、根本原因**：物理定律（牛顿第二定律、质量/能量守恒）都是**对「质点/物质」成立**的，不是对「空间固定点」成立的；而欧拉描述把所有量写成空间点函数 $f(x,y,z,t)$。随体导数 $D/Dt$ 就是把「欧拉空间点视角」翻译回「质点视角」的桥。

**二、区别**：

| | $\partial/\partial t$ | $D/Dt$ |
|---|---|---|
| 视角 | 站在固定点 | 跟着质点走 |
| $x,y,z$ | 固定 | 沿轨迹变化 |
| 相当于 | 墙上的传感器 | 随流漂的浮标 |
| 公式 | $\partial/\partial t$ | $\partial/\partial t+(\mathbf{v}\cdot\nabla)$ |

**三、何时用**：
- 用 $\partial/\partial t$：固定点测量、问「某空间点场随时间怎么变」。
- 用 $D/Dt$：① 求质点加速度 $a=D\mathbf{v}/Dt$；② 列守恒方程（连续性、动量、能量方程左边全是 $D/Dt$）；③ 跟着质点走（温度/密度如何变）。

**四、最有力例子（定常流 ≠ 无加速度）**：收缩管定常流 $u=cx$。
- 只用 $\partial/\partial t$：$\partial u/\partial t=0$（定常），**错误地**得加速度=0。
- 正确（随体导数）：$a=Du/Dt=0+(cx)c=c^2x\neq0$。

**结论**：$\partial/\partial t=0$ 不代表无加速度；只要 $\nabla\mathbf{v}\neq0$ 且质点流动，就有迁移加速度。只有 $D/Dt$ 能正确算出——这就是它不可替代的原因。

### Q 12｜$\nabla\cdot(\rho\mathbf{V})$ 如何计算？（2026-10-08）

**问题**：$\nabla\cdot(\rho\mathbf{V})$ 如何计算？

**解答**：

$\rho$ 是标量（密度），$\mathbf{V}=(u,v,w)$ 是矢量（速度），所以 $\rho\mathbf{V}=(\rho u,\rho v,\rho w)$ 是矢量。对其求散度：

$$\nabla\cdot(\rho\mathbf{V})=\frac{\partial(\rho u)}{\partial x}+\frac{\partial(\rho v)}{\partial y}+\frac{\partial(\rho w)}{\partial z}$$

每项用乘积法则 $\dfrac{\partial(\rho u)}{\partial x}=\rho\dfrac{\partial u}{\partial x}+u\dfrac{\partial\rho}{\partial x}$，合并后得：

$$\boxed{\nabla\cdot(\rho\mathbf{V})=\rho\,\nabla\cdot\mathbf{V}+\mathbf{V}\cdot\nabla\rho}$$

**符号区分**（都不同，别混）：

| 符号 | 含义 | 类型 |
|------|------|------|
| $\nabla\cdot(\rho\mathbf{V})$ | 矢量 $\rho\mathbf{V}$ 的散度 | 标量 |
| $\rho\nabla\cdot\mathbf{V}$ | $\rho$ 乘（速度散度） | 标量 |
| $\mathbf{V}\cdot\nabla\rho$ | 速度点乘（密度梯度） | 标量 |
| $\nabla\rho$ | 密度梯度 | 矢量 |

注意 $\nabla\cdot(\rho\mathbf{V})\ne\mathbf{V}\cdot\nabla\rho$，还差 $\rho\nabla\cdot\mathbf{V}$ 项。

**数值例**：$\rho=x^2+y^2$，$\mathbf{V}=(x,y,0)$。
- 直接算：$\nabla\cdot(\rho\mathbf{V})=4x^2+4y^2$。
- 恒等式：$\rho\nabla\cdot\mathbf{V}=2(x^2+y^2)$，$\mathbf{V}\cdot\nabla\rho=2x^2+2y^2$，相加 $=4x^2+4y^2$。一致。

**用途（连续性方程）**：$\dfrac{\partial\rho}{\partial t}+\nabla\cdot(\rho\mathbf{V})=0$ 代入恒等式得：
$$\frac{D\rho}{Dt}+\rho\nabla\cdot\mathbf{V}=0$$
不可压缩（$\rho$ 常数，$D\rho/Dt=0$）退化为 $\nabla\cdot\mathbf{V}=0$。

### Q 13｜定常/非定常、可压缩/不可压缩的含义及对随体导数的影响（2026-10-08）

**问题**：定常/非定常、可压缩/不可压缩分别是什么意思？物理含义是什么？在随体导数计算中又是什么？

**解答**：

**一、定常 vs 非定常（欧拉视角的时间分类）**

- **定常**：固定点物理量不随时间变，$\partial/\partial t=0$，场只依赖位置 $\mathbf{v}=\mathbf{v}(x,y,z)$。流线=迹线=脉线。
- **非定常**：$\partial/\partial t\neq0$，场随时间变。

**对随体导数的影响**：定常时随体导数只剩迁移项
$$\frac{D\phi}{Dt}=(\mathbf{v}\cdot\nabla)\phi$$
⚠️ **定常 ≠ 无加速度**：迁移项仍可 ≠0（如收缩管定常流 $a=u\partial u/\partial x\neq0$）。

**相对性**：定常/非定常依赖参考系（随物体运动的参考系常为定常）。

**二、可压缩 vs 不可压缩（密度的分类）**

- **可压缩**：$\rho=\rho(p)$ 明显随压强变（高速气体、声波）。
- **不可压缩**：$\rho=$ 常数（液体、低速气体 $Ma<0.3$）。

**对随体导数/连续性方程的影响**：不可压缩时 $D\rho/Dt=0$，由连续性方程 $D\rho/Dt+\rho\nabla\cdot\mathbf{v}=0$ 得：
$$\nabla\cdot\mathbf{v}=0$$
可压缩则用完整方程 $\partial\rho/\partial t+\nabla\cdot(\rho\mathbf{v})=0$。

**三、总结表**

| | 定常 | 非定常 |
|---|---|---|
| 判据 | $\partial/\partial t=0$ | $\partial/\partial t\neq0$ |
| 随体导数 | 只剩 $(\mathbf{v}\cdot\nabla)\phi$ | 两项都有 |
| 流线/迹线 | 重合 | 不重合 |

| | 不可压缩 | 可压缩 |
|---|---|---|
| 密度 | 常数 | 随 $p$ 变 |
| $D\rho/Dt$ | 0 | ≠0 |
| 连续性方程 | $\nabla\cdot\mathbf{v}=0$ | 完整形式 |

**两个坑**：① 定常 ≠ 无加速度；② 不可压缩 ≠ 密度处处均匀（严格说是 $D\rho/Dt=0$，均匀流体才等价 $\rho$ 处处相同）。

---

### Q 35｜一维流动的详细解释（2026-10-11）

**问题**：什么是一维流动？请详细解释。

**解答**：

**定义**：流动参数（速度、压力、密度）只随**一个空间坐标**变化。两种理解：
1. 严格一维：只有一个速度分量（$u=u(x),v=w=0$），过于理想，极少用。
2. **工程（总流）一维**：沿主流方向取坐标 $s$，横截面参数用**平均值**代替，物理量只随 $s$ 变。工程流体力学说的「一维流动」几乎都是这一种。

**一维化核心 = 截面平均**：真实流动截面各点速度不同（中心快、壁慢），工程关心总体量，取平均速度
$$V=\frac{Q}{A}=\frac{1}{A}\iint_A v\,dA$$
用 $V$、$p$ 代替截面分布，三维降成一维：$V=V(s),p=p(s)$。

**一维化三条件**：截面参数均匀（取平均）、流动沿一个主轴、截面变化缓慢。

**意义：方程从偏微分变代数式**（「定常一维」公式的由来 = 定常去 $\partial/\partial t$ + 一维去 $\nabla$ 横向分量）：

| 方程 | 一维形式 |
|---|---|
| 连续性 | $\rho_1V_1A_1=\rho_2V_2A_2$ |
| 伯努利 | $\dfrac{V_1^2}{2}+\dfrac{p_1}{\rho}+gz_1=\dfrac{V_2^2}{2}+\dfrac{p_2}{\rho}+gz_2$ |
| 动量定理 | $\sum F=\dot m(V_2-V_1)$ |
| 动量矩定理 | $\sum M=\dot m(r_2V_2-r_1V_1)$ |

**维度对比**：一维（1 坐标，管流截面平均/射流）、二维（2 坐标，平面流/圆柱绕流）、三维（3 坐标，一般真实流）。

**澄清**：一维 ≠ 一条线。流体仍充满三维管道，只是参数在截面均匀/取平均，只需一个坐标描述——是「空间维度」的降维，不是「流动范围」的缩小。

---

## 4. 理想流体动力学基础

### Q 31｜方程体系：连续性、运动、能量、伯努利的关系与用法（2026-10-11）

**问题**：质量守恒、连续性方程、运动方程、能量方程、伯努利方程之间的关系？伯努利是独立方程吗？解题时怎么用？

**解答**：

**一、层级总图**：

```
三条守恒定律（物理根源，相互独立）
├── 质量守恒 ────────────→ 连续性方程
├── 动量守恒（牛顿第二定律）→ 运动方程（欧拉 / N-S）
└── 能量守恒（热一律）────→ 能量方程
                              │ 特定条件下沿流线积分
                        伯努利方程（导出，不独立）
```

**二、三大方程：相互独立、各管一守恒**

| 方程 | 来源 | 说什么 | 求解 |
|---|---|---|---|
| 连续性方程 | 质量守恒 | 质量不凭空生灭 | $\rho,v$ |
| 运动方程 | 动量守恒 | 力改变动量（$F=ma$ 流体版） | $v,p$ |
| 能量方程 | 能量守恒 | 能量不凭空生灭（热一律） | $T$ |

三者谁也不能从谁推出，是三条独立物理定律，合起来是**控制方程**；解题通常联立（加状态方程 $p=\rho RT$ 等）。

**三、伯努利：不独立，是导出的**。它有两重身份：数学上 = 运动方程（欧拉）**沿流线积分**；物理上 = **机械能守恒**。推导：欧拉方程 $\rho\dfrac{D\mathbf{v}}{Dt}=-\nabla p+\rho\mathbf{g}$，定常 + 沿流线 + 不可压时点乘 $\mathbf{v}$ 积分：
$$\mathbf{v}\cdot\nabla\left(\frac{v^2}{2}+\frac{p}{\rho}+gz\right)=0\;\Rightarrow\;\frac{v^2}{2}+\frac{p}{\rho}+gz=\text{常数（沿流线）}$$
故它是动量方程与能量方程在「无粘无热」下的交叉产物，**不是第四个独立方程**。

**四、伯努利使用条件（逐条查）**：无粘（否则加损失 $h_f$）、定常、不可压（或等熵可压）、沿同一流线/流管。

**五、解题：判条件 → 选方程 → 联立**（不是套公式）。典型组合：
1. 连续性 + 伯努利 → 求流量/速度/压力（文丘里、小孔、皮托管）；
2. 连续性 + 动量 → 求受力（射流冲击、弯管）；
3. 三大方程 + 状态方程 → 可压缩流（激波、喷管）。

**四步**：① 列已知未知 → ② 判条件决定能否用伯努利 → ③ 选方程 → ④ 选截面/控制体联立求解。

**一句话**：三大方程是独立基本方程（三守恒）；伯努利是动量方程沿流线的积分（=无粘定常不可压机械能守恒），不独立；解题靠「判条件、选方程、联立」，最常用「连续性+伯努利」「连续性+动量」两套。

---

### Q 34｜伯努利方程的推导、使用条件与应用例题（2026-10-11）

**问题**：伯努利方程如何推导？如何应用？给几个简单例子。

**解答**：

**是什么**：理想流体定常不可压流动中，沿流线的**机械能守恒**：
$$\frac{v^2}{2}+\frac{p}{\rho}+gz=\text{常数（沿流线）}$$
三项 = 单位质量动能 + 压力能 + 重力势能。水头形式：$\dfrac{v^2}{2g}+\dfrac{p}{\rho g}+z=H$。

**推导（欧拉方程沿流线积分）**：欧拉方程 $\rho\dfrac{D\mathbf{v}}{Dt}=-\nabla p+\rho\mathbf{g}$，定常 $\dfrac{D\mathbf{v}}{Dt}=(\mathbf{v}\cdot\nabla)\mathbf{v}$、重力 $\mathbf{g}=-\nabla(gz)$，沿流线点乘 $\mathbf{v}$，用恒等式 $\mathbf{v}\cdot[(\mathbf{v}\cdot\nabla)\mathbf{v}]=\mathbf{v}\cdot\nabla\left(\dfrac{v^2}{2}\right)$，不可压 $\dfrac{1}{\rho}\nabla p=\nabla\dfrac{p}{\rho}$，得 $\mathbf{v}\cdot\nabla\left(\dfrac{v^2}{2}+\dfrac{p}{\rho}+gz\right)=0$，即沿流线守恒。

**使用条件（逐条查）**：无粘（否则加 $h_f$）、定常、不可压、沿同一流线/流管。

**例1（小孔出流/托里拆利）**：水面（$v_1\approx0,p_1=p_a,z_1=h$）→小孔（$v_2=v,p_2=p_a,z_2=0$）。$\dfrac{p_a}{\rho}+gh=\dfrac{v^2}{2}+\dfrac{p_a}{\rho}\Rightarrow v=\sqrt{2gh}$。

**例2（皮托管）**：远处（$v,p$）→驻点（$0,p_0$）。$\dfrac{v^2}{2}+\dfrac{p}{\rho}=\dfrac{p_0}{\rho}\Rightarrow v=\sqrt{\dfrac{2(p_0-p)}{\rho}}$。

**例3（文丘里管）**：连续性 $A_1v_1=A_2v_2$ + 伯努利（水平）$\dfrac{v_1^2}{2}+\dfrac{p_1}{\rho}=\dfrac{v_2^2}{2}+\dfrac{p_2}{\rho}$，联立得
$$Q=A_2v_2=A_2\sqrt{\frac{2(p_1-p_2)}{\rho\left(1-(A_2/A_1)^2\right)}}$$

**最重要推论**：流速大处压力小（动能↑↔压力能↓）——机翼升力、喷雾器、两船相吸的共同根源。

**例4（弯管中伯努利与动量定理的配合）**：管道受力问题需两方程分工——连续性定速度关系、**伯努利定压力关系**、动量定理定反力。

- 等截面水平弯管：连续性 $v_1=v_2=v$；伯努利 $\dfrac{v^2}{2}+\dfrac{p_1}{\rho}=\dfrac{v^2}{2}+\dfrac{p_2}{\rho}\Rightarrow p_1=p_2=p$（之前 Q32 例3 的 $p_1=p_2$ 正是伯努利的结论，非假设）；动量定理用 $v,p$ 算反力。
- 变截面弯管：连续性 $v_2=\dfrac{A_1}{A_2}v_1$；伯努利 $p_2=p_1+\dfrac{\rho}{2}(v_1^2-v_2^2)$（喉部窄则 $v$ 大、$p$ 小）；动量定理算力。

**一句话**：伯努利回答「进出口压力关系」，动量定理回答「受力」，缺一不可。

---

### Q 36｜皮托管测速原理：为什么一边总压、一边静压？（2026-10-11）

**问题**：皮托管如何测速？为什么前端是总压、侧面是静压？

**解答**：

**结构**：皮托管两孔——前端中心小孔（正对来流）测**总压** $p_0$；侧面小孔（平行来流）测**静压** $p$；差压计测 $p_0-p$ 反推速度。

**为什么前端是总压**：前端孔正对来流，流体到孔口被挡停（速度 $v\to0$），此点即**驻点**。伯努利（远处 $v,p$ → 驻点 $0,p_0$）：
$$\frac{v^2}{2}+\frac{p}{\rho}=\frac{p_0}{\rho}\Rightarrow p_0=p+\frac{\rho v^2}{2}$$
驻点动能全部转化为压力能，故前端测「全部能量对应的压力」= 总压。

**为什么侧面是静压**：侧面孔平行来流、不挡流，流体以 $v$ 照常流过，故测流动本身的压力 = 静压 $p$。

**三压力概念**：静压 $p$（流体自身压力）；动压 $\dfrac{\rho v^2}{2}$（动能对应压力）；总压 $p_0=p+\dfrac{\rho v^2}{2}$（停下时压力）。关系 $\boxed{p_0=p+\frac{\rho v^2}{2}}$（总压 = 静压 + 动压）。

**测速**：$p_0-p=\dfrac{\rho v^2}{2}\Rightarrow v=\sqrt{\dfrac{2(p_0-p)}{\rho}}$。

**直觉**：前端孔让流体「撞停」（动能变压力）测总压；侧面孔让流体「照常过」（速度不变）测静压——一个停、一个不停，差值即速度。飞机空速管即此原理。

**澄清：伯努利方程里的 $p$ 就是静压，从未变过**。「总压」不是方程里那个 $p$，而是三项之和：
$$\frac{v^2}{2}+\frac{p}{\rho}=C\;\Rightarrow\;\frac{\rho v^2}{2}+p=\rho C=:p_0\;\Rightarrow\;p_0=p+\frac{\rho v^2}{2}$$
即总压 = 静压 + 动压 = 伯努利方程左边三项之和（沿流线不变）。

| 名称 | 是什么 | 对应方程 |
|---|---|---|
| 静压 $p$ | 流体流动时本身压力 | 那个 $p$ |
| 动压 $\frac{\rho v^2}{2}$ | 动能对应压力 | 动能项 $\rho$ 倍 |
| 总压 $p_0$ | 静压 + 动压 | 三项之和（不变） |

**本质**：总压沿流线不变，静压与动压互相转换（快则动压大静压小、慢则反之）。皮托管侧面测静压 $p$（流体照常流）、前端测总压 $p_0$（驻点动压=0），差 = 动压 $\frac{\rho v^2}{2}$。

**澄清两个易混点**：

1. **「等高处压强相等」只在静止流体成立**（$p+\rho gz=C$，$v=0$ 时伯努利的特例）。流动中 $\frac{v^2}{2}+\frac{p}{\rho}+gz=C$，压力还取决于速度，等高处压力可不同。

2. **「静压」的「静」不是「流体静止」**，而是「流体内部固有的分子压力」，流不流动都有。

3. **不是「静止测总压」，而是「流动的流体被强行停下后压力升高到总压」**：
   - 原本静止：$v=0$，总压=静压（无动能，$p_0=p$）。
   - 流动后被迫停下：$v\to0$，动能转压力，$p\to p_0=p+\frac{\rho v^2}{2}$。
   - 直觉：手顺水流放 → 感受静压 $p$；手正对水流挡 → 水撞停，感受总压 $p_0>p$。皮托管侧面=顺流测静压、前端=挡流测总压。

**「静压差 = $\rho gh$」何时成立**：

| 情况 | 成立否 |
|---|---|
| 静止流体（任意方向） | ✅ |
| 流动流体，同一截面内（垂直流动方向） | ✅ |
| 流动流体，沿流动方向 | ❌（加动压项） |

- 本质：$p=\rho gh$ = 重力与压力差的静力平衡。垂直流动方向无加速度 → 只平衡重力 → 成立；沿流动方向有加速度 → 压力差还要提供加速度 → 伯努利多出 $\frac{\rho}{2}(v_1^2-v_2^2)$。
- 沿流线：$p_2-p_1=\rho g(z_1-z_2)+\frac{\rho}{2}(v_1^2-v_2^2)$，仅 $v_1=v_2$ 时退化为 $\rho gh$。
- 测压管内是静止液体，$p=\rho gh$ 永远成立；但测点静压本身沿流向仍由伯努利决定。

**皮托管读数：哪个高度差对应哪个压强？**

- 区分总压/静压**看孔方向**（正对来流=总压、平行来流=静压），与高度无关，由构造写死。
- 差压计液柱高度差 $h$ 对应的是**差值** $\Delta p=p_0-p=\rho_{\text{液}}gh$（$\rho_{\text{液}}$ 为差压计液体密度），不是单独的「总压高度」或「静压高度」。
- 皮托管两孔在同一探头、高度差可忽略；若真有 $\Delta z$，伯努利补 $\rho g\Delta z$：$p_0=p+\frac{\rho v^2}{2}+\rho g\Delta z$。

**「正对」与「平行」的几何含义**：参照物是「孔口面」。

| 孔 | 开口面朝向 | 孔口法线 vs 来流 | 效果 |
|---|---|---|---|
| 前端孔 | 面朝来流（面 ⊥ 来流） | 法线 ∥ 来流 | 流体撞进、被挡停 → 总压 |
| 侧面孔 | 面顺来流（面 ∥ 来流） | 法线 ⊥ 来流 | 流体擦过、不被挡 → 静压 |

比喻：掌心正对风 = 前端孔（挡停）；手刀侧对风 = 侧面孔（擦过）。一个挡、一个不挡。

---

### Q 23｜三组分类（无粘/有粘、定常/非定常、可压/不可压）的物理含义与方程体现（2026-10-11）

---

### Q 23｜三组分类（无粘/有粘、定常/非定常、可压/不可压）的物理含义与方程体现（2026-10-11）

**问题**：无粘/有粘、定常/非定常、压缩/不可压缩，这些的物理含义是什么？作用到方程上的体现又是什么？

**解答**：

**总纲**：三组分类本质是「同一个守恒方程简化成什么形态」的开关。

| 概念 | 物理含义 | 落到方程上 = 保留/删掉哪个项 |
|---|---|---|
| 无粘/有粘 | 有无内摩擦 | 粘性项 $\mu\nabla^2\mathbf{v}$ 去 / 留 |
| 定常/非定常 | 固定点是否随时间变 | 时变项 $\partial/\partial t$ 去 / 留 |
| 可压/不可压 | 密度是否随压强变 | 连续性方程是否退化为 $\nabla\cdot\mathbf{v}=0$ |

**一、粘性：无粘 vs 有粘**

- 物理含义：粘性 = 内摩擦（分子动量交换）。无粘（理想流体）$\mu=0$ 层间无剪切应力；有粘 $\mu\neq0$，剪切应力 $\tau=\mu\dfrac{\partial u}{\partial y}$。
- 方程体现（动量方程）：
$$\rho\frac{D\mathbf{v}}{Dt}=\underbrace{-\nabla p}_{\text{压力}}+\underbrace{\mu\nabla^2\mathbf{v}}_{\text{粘性力}}+\underbrace{\rho\mathbf{g}}_{\text{重力}}$$
  - 有粘 → 保留 $\mu\nabla^2\mathbf{v}$ → **N-S 方程**；无粘 → 删掉 → **欧拉方程** $\rho\dfrac{D\mathbf{v}}{Dt}=-\nabla p+\rho\mathbf{g}$。
- 连带影响：壁面边界（无粘可滑 / 有粘无滑移）、能量方程（有粘多耗散 $\Phi$）、伯努利（无粘守恒 / 有粘加损失 $h_f$）。

**二、时间：定常 vs 非定常**

- 物理含义：定常 = 固定点物理量不随时间变（$\partial/\partial t=0$，欧拉视角），**不等于质点无加速度**。
- 方程体现：随体导数 $\dfrac{D}{Dt}=\dfrac{\partial}{\partial t}+\mathbf{v}\cdot\nabla$ → 定常只剩 $(\mathbf{v}\cdot\nabla)$；连续性方程 $\dfrac{\partial\rho}{\partial t}+\nabla\cdot(\rho\mathbf{v})=0$ → 定常变 $\nabla\cdot(\rho\mathbf{v})=0$；流线=迹线=脉线。

**三、压缩性：可压缩 vs 不可压缩**

- 物理含义：密度是否随压强变。可压缩 $\rho=\rho(p)$（高速气体、声波）；不可压缩 $\rho=$常数（液体、低速气体 $Ma<0.3$）。
- 方程体现（连续性方程）：
$$\frac{D\rho}{Dt}+\rho\nabla\cdot\mathbf{v}=0 \;\xrightarrow{\,D\rho/Dt=0\,}\; \nabla\cdot\mathbf{v}=0$$
  - 不可压缩 → 速度场无散、微团体积不变；可压缩要补状态方程 $p=\rho RT$；声速可压缩有限、不可压缩 $a\to\infty$。

**四、组合使用（决策链）**：① 无粘？→欧拉 / N-S；② 不可压缩？→$\nabla\cdot\mathbf{v}=0$；③ 定常？→删 $\partial/\partial t$；④ **无粘+定常+不可压缩 → 沿流线伯努利方程**。

---

### Q 17｜三大方程：连续方程、运动方程、能量方程及解题用法（2026-10-09）

**问题**：什么是连续方程、运动方程、能量方程？解题时如何配合使用？

**解答**：

**总览**：三大方程 = 三大守恒定律。

| 方程 | 守恒量 | 物理定律 | 求解目标 |
|------|--------|---------|---------|
| 连续性方程 | 质量 | 质量守恒 | $\rho$、$\mathbf{v}$ |
| 运动方程 | 动量 | 牛顿第二定律 | $\mathbf{v}$、$p$ |
| 能量方程 | 能量 | 热力学第一定律 | $T$ |

**一、连续性方程（质量守恒）**：
- 微分形式 $\dfrac{\partial\rho}{\partial t}+\nabla\cdot(\rho\mathbf{v})=0$
- 随体形式 $\dfrac{D\rho}{Dt}+\rho\nabla\cdot\mathbf{v}=0$
- 不可压缩（$\rho$ 常数）：$\boxed{\nabla\cdot\mathbf{v}=0}$（微团体积不变）

**二、运动方程（动量守恒）**：
- 一般形式 $\rho\dfrac{D\mathbf{v}}{Dt}=\nabla\cdot\boldsymbol{\sigma}+\rho\mathbf{g}$
- 展开 $\rho\dfrac{D\mathbf{v}}{Dt}=-\nabla p+\nabla\cdot\boldsymbol{\tau}+\rho\mathbf{g}$
- 牛顿流体不可压缩（N-S）：$\boxed{\rho\left(\dfrac{\partial\mathbf{v}}{\partial t}+(\mathbf{v}\cdot\nabla)\mathbf{v}\right)=-\nabla p+\mu\nabla^2\mathbf{v}+\rho\mathbf{g}}$
- 无粘（理想流体）= 欧拉方程：$\rho\dfrac{D\mathbf{v}}{Dt}=-\nabla p+\rho\mathbf{g}$

**三、能量方程（能量守恒）**：
- 一般形式 $\rho\dfrac{D}{Dt}\left(e+\dfrac{|\mathbf{v}|^2}{2}\right)=-\nabla\cdot\mathbf{q}-\nabla\cdot(p\mathbf{v})+\nabla\cdot(\boldsymbol{\tau}\cdot\mathbf{v})+\rho\mathbf{g}\cdot\mathbf{v}$
- 温度形式（不可压缩常物性）：$\boxed{\rho C_p\dfrac{DT}{Dt}=k\nabla^2T+\Phi}$（$\Phi=2\mu\varepsilon_{ij}\varepsilon_{ij}$ 粘性耗散，低速可忽略）

**四、解题时如何配合（方程封闭性）**：

不可压缩等温流动：未知量 $u,v,w,p$ 共 4 个；方程 = 连续性（1）+ N-S（3）= 4 个 → **封闭**，**不需能量方程**。
涉及传热：再加能量方程求 $T$（速度已解出，能量方程解耦单独求 $T$）。
可压缩：未知量 6 个（$u,v,w,p,\rho,T$），需连续性 + N-S（3）+ 能量 + 状态方程 $p=\rho RT$。

**典型流程**：① 连续性方程 $\nabla\cdot\mathbf{v}=0$ 确定速度分量关系 → ② N-S 解速度、压力 → ③（如需）能量方程解温度。

**例题（库埃特流，看配合）**：
- 连续性：$v=w=0$ 得 $\partial u/\partial x=0$，故 $u=u(y)$。
- N-S $x$ 分量化简为 $d^2u/dy^2=0$，边界 $u(0)=0,\ u(h)=U$ 得 $u=\dfrac{U}{h}y$。
- 等温故不需能量方程。若加温度边界，能量方程 $k\dfrac{d^2T}{dy^2}+\mu\left(\dfrac{U}{h}\right)^2=0$ 解出 $T(y)$。

### Q 18｜流体动量定理、动量矩定理与刚体的区别及运用（2026-10-09）

**问题**：流体的动量定理、动量矩定理和刚体有什么区别？如何运用到流体、如何分析？

**解答**：

**一、本质区别**：刚体追「固定质量」$m$（拉格朗日）；流体对「控制体」（欧拉），流体可流入流出，动量随流体进出，故多出「动量流出项」。

**二、流体动量定理（控制体形式）**：
- 一般：$\sum\mathbf{F}=\dfrac{\partial}{\partial t}\iiint_{CV}\rho\mathbf{v}\,dV+\oiint_{CS}\rho\mathbf{v}(\mathbf{v}\cdot\mathbf{n})\,dA$
- **定常一维**：$\boxed{\sum\mathbf{F}=\dot{m}(\mathbf{v}_2-\mathbf{v}_1)=\rho Q(\mathbf{v}_2-\mathbf{v}_1)}$

**三、流体动量矩定理**：
- **定常一维**：$\boxed{\sum\mathbf{M}=\dot{m}(\mathbf{r}_2\times\mathbf{v}_2-\mathbf{r}_1\times\mathbf{v}_1)}$

**记忆锚点**：刚体 $m$ → 流体 $\dot{m}$（质量流量）；刚体「对时间变化率」→ 流体「进出口差」。

**四、解题五步**：① 选控制体 → ② 定进出口 $v_1,v_2$、流量 $\dot{m}$ → ③ 列所有外力（压力、壁面反力、重力）→ ④ 选坐标写分量方程 → ⑤ 解未知力（注意：问「流体对结构的力」= 反力 $-\sum\mathbf{F}$）。

**五、例题**：

**例 1（射流冲击平板）**：速度 $v$、面积 $A$ 射流垂直冲击平板。进口 $v_1=v$，出口 $v_{2x}=0$。
$x$ 方向：$\sum F_x=\rho vA(0-v)=-\rho v^2A$（作用在流体）。平板受力（反力）：
$$\boxed{F_{\text{平板}}=\rho v^2A}$$

**例 2（90°弯管）**：等截面弯管，进口 $+x$、出口 $+y$，速度 $v$、压力 $p$。
$x$：$pA+R_x=-\rho v^2A\Rightarrow R_x=-\rho v^2A-pA$；$y$：$pA+R_y=\rho v^2A\Rightarrow R_y=\rho v^2A-pA$。流体对弯管力 $=-\mathbf{R}$。**压力项不能漏**。

**例 3（洒水器，动量矩）**：臂长 $R$、切向喷速 $v_e$、流量 $Q$。
静止时 $\sum M=\rho QRv_e$（$r_1=0$）；自由旋转时出口绝对速度 $v_e-\omega R$，$T=\rho QR(v_e-\omega R)=0\Rightarrow\boxed{\omega=v_e/R}$。

---

### Q 32｜动量定理与动量矩定理的细致讲解（推导、解题步骤、例题）（2026-10-11）

**问题**：动量定理、动量矩定理是什么？如何应用到解题？

**解答**：

## 一、动量定理

**是什么**：牛顿第二定律对「控制体」的形式。刚体 $F=ma$ 对固定质量；流体可流进流出，动量变化多一个「对流」来源。

**推导（雷诺输运定理）**：
$$\sum\mathbf{F}=\underbrace{\frac{\partial}{\partial t}\iiint_{CV}\rho\mathbf{v}\,dV}_{\text{非定常项}}+\underbrace{\oiint_{CS}\rho\mathbf{v}(\mathbf{v}\cdot\mathbf{n})\,dA}_{\text{对流项（净流出动量）}}$$

**定常一维**：$\sum\mathbf{F}=\dot{m}(\mathbf{v}_2-\mathbf{v}_1)=\rho Q(\mathbf{v}_2-\mathbf{v}_1)$；分量：$\sum F_x=\dot m(v_{2x}-v_{1x})$ 等。

**合外力组成（易漏）**：$\sum\mathbf{F}=\mathbf{F}_{压力}(p_1A_1,p_2A_2)+\mathbf{F}_{重力}(\rho gV)+\mathbf{R}_{壁面反力}$。压力方向规则：**沿 $-n$**（$n$ 为控制面外法线）。

**解题六步**：①选控制体 → ②画受力图（$pA,G,\mathbf{R}$）→ ③定进出口速度矢量 → ④列分量方程 → ⑤解 $\mathbf{R}$ → ⑥「流体对结构的力」$=-\mathbf{R}$（差负号）。

**例1（射流垂直冲击平板）**：进口 $v_{1x}=v$、出口 $v_{2x}=0$。$\sum F_x=\rho vA(0-v)=-\rho v^2A$（平板对流体）。流体对平板 $F=\rho v^2A$。

**例2（倾斜平板）**：平板法线与射流夹角 $\theta$，法向力 $F=\rho v^2A\cos\theta$（$\theta=0$ 退回例1）。

**例3（90°弯管，压力项）**：进口压力 $+pA$（沿 $+x$）、出口压力 $-pA$（沿 $-y$）。$x$：$pA+R_x=-\rho v^2A\Rightarrow R_x=-\rho v^2A-pA$；$y$：$-pA+R_y=\rho v^2A\Rightarrow R_y=\rho v^2A+pA$。流体对弯管 $=-\mathbf{R}$。**压力项不能漏、方向按 $-pnA$**。

> **为何分 $x,y$ 列方程**：动量方程是矢量方程 $\sum\mathbf{F}=\dot m(\mathbf{v}_2-\mathbf{v}_1)$，本身含 $x,y$ 两个方向信息；未知力 $\mathbf{R}$ 有两个分量，必须投影到两轴得两个标量方程才解得 $R_x,R_y$。一个矢量方程 = 两个标量方程，并非额外步骤。

## 二、动量矩定理

**是什么**：角动量守恒（转动版牛顿第二定律）。刚体 $\sum\mathbf{M}=d\mathbf{L}/dt$；流体多「角动量净流出」。

**定常一维**：$\sum\mathbf{M}=\dot{m}(\mathbf{r}_2\times\mathbf{v}_2-\mathbf{r}_1\times\mathbf{v}_1)$；$\mathbf{r}_1,\mathbf{r}_2$ 为进出口对矩心的位矢。

**解题关键**：选矩心（转轴/固定点）→ 算叉乘 $\mathbf{r}\times\mathbf{v}$（大小 $rv\sin\theta$，右手定则）→ 列方程。

**例4（洒水器）**：进口 $r_1=0$。静止所需外力矩 $\rho QRv_e$；自由旋转 $T=\rho QR(v_e-\omega R)=0\Rightarrow\omega=v_e/R$。

**例5（涡轮机）**：转矩 $T=\dot m(r_2v_{2t}-r_1v_{1t})$，功率 $P=T\omega$。

**易错点**：漏压力项 $pA$；「流体受力」vs「对结构力」差负号；速度不投影；动量矩不选矩心；多进出口分别算 $\dot m$。

---

### Q 33｜射流冲击平板为什么不考虑压力 $p$？（2026-10-11）

**问题**：射流冲击平板时，动量方程 $\sum F_x=\rho vA(0-v)=-\rho v^2A$ 里为什么不写压力项？

**解答**：不是忽略，而是射流的压力项**自动为零**。

1. **自由射流表压为 0**：射流裸露在环境中，表面是自由面，射流内任一点压力 = 环境压力 $p_a$（大气压）。控制面上所有压力（进口、出口、侧面）都等于 $p_a$。

2. **均匀压力在闭合控制面上合力为零**：
$$\oint_{CS}p_a\,\mathbf{n}\,dA=p_a\underbrace{\oint_{CS}\mathbf{n}\,dA}_{=0}=0$$
闭合曲面外法线矢量积分 $\oint\mathbf{n}\,dA=0$，故均匀压力 $p_a$ 的合力恒为零，压力项消失。

3. **对比弯管**：管内流体被壁约束，进出口有表压 $p\neq0$ 且方向不同、不抵消，故必须计入。

**判断标准**：

| 情况 | 压力 | 是否计入 |
|---|---|---|
| 自由射流（裸露环境） | 表压 0 | 否（合力自动为 0） |
| 管内流动（被壁约束） | 表压 ≠0 | 是 |

**补充**：平板受力 $F=\rho v^2A$ 来自平板表面（含驻点）压力分布，与动量方程求出的反力 $\mathbf{R}=-\rho v^2A$ 是同一力的两种表述；控制面上 $p_a$ 合力为零，真正改变动量的是平板反力 $\mathbf{R}$。

**取一段射流的直观图像**：两端截面都受 $p_a$（进口压向 $+x$、出口压向 $-x$，大小各 $p_aA$）→ 轴向抵消；侧面也受 $p_a$，但径向轴对称 → 径向抵消、对轴向无分量。故整段射流压力合力 = 0。**前提**：所取段整段裸露在大气压中（自由射流）；若有一段在管内（表压 $p\neq0$），该段压力不能抵消，控制体应选在自由射流段或单独计入管内表压。

---

### Q 24｜正激波与斜激波是什么？（2026-10-11）

**问题**：什么是正激波？什么是斜激波？

**解答**：

**一、激波（shock wave）是什么**：超音速气流中出现的极薄强压缩层，速度、压力、密度、温度在该薄层内**不连续突变**。

- 物理根源：$Ma>1$ 时流体速度超过扰动传播速度（声速 $a=\sqrt{\gamma RT}$），下游「消息」传不到上游，流体无法平滑调整，只能在障碍前被迫突然减速、增压、压缩。
- 厚度约几个分子平均自由程（$10^{-5}$ mm 量级），工程上当作数学**不连续面**。

**二、正激波（normal shock）**：
- 定义：激波面与来流方向**垂直**（夹角 90°）。
- 特点：穿过后面速度**必变亚音速**（$M_1>1\to M_2<1$）；流动方向不变、速度骤降；压力密度温度骤升；同一 $M_1$ 下**最强**（总压损失最大）。
- 例子：钝头体（返回舱、钝头导弹）前方的脱体激波，驻点附近局部是正激波。

**三、斜激波（oblique shock）**：
- 定义：激波面与来流方向**倾斜**，夹角 $\beta$。
- 特点：穿过后面速度**方向偏转**（向激波面靠拢）、大小下降；可仍超音速或变亚音速；只有**法向分量**减速增压、切向分量不变。
- 例子：超音速机翼前缘、楔形体、尖锥前缘的附着激波。

**四、对比**：

| | 正激波 | 斜激波 |
|---|---|---|
| 与来流夹角 | 90° | 倾斜角 $\beta$ |
| 穿过后速度 | 必变亚音速 $M_2<1$ | 可仍超音速或变亚音速 |
| 流动方向 | 不变 | 偏转（向激波面靠） |
| 强度 | 最强 | 较弱 |
| 场景 | 钝头体、壅塞 | 尖楔、尖锥、机翼前缘 |

**五、两者关系（关键）**：斜激波 = 正激波 + 切向速度分量。切向分量不变，法向分量遵循正激波规律；只需把正激波公式里 $M_1$ 换成**法向马赫数** $M_{1n}=M_1\sin\beta$ 即可。$\beta\to90°$ 时斜激波退化为正激波。

**六、守恒关系（兰金-雨果尼奥）**：跨激波满足质量、动量、能量守恒。
$$\frac{p_2}{p_1}=1+\frac{2\gamma}{\gamma+1}(M_1^2-1),\qquad M_2^2=\frac{1+\frac{\gamma-1}{2}M_1^2}{\gamma M_1^2-\frac{\gamma-1}{2}}$$

**七、物理直觉**：正激波 = 正面硬扛（必须减速到亚音速绕过，损失最大）；斜激波 = 斜着擦过（只用法向分量压缩，损失小）。故超音速飞机是尖的（弱斜激波省阻力）、返回舱是钝的（强正激波耐热）。

---

### Q 25｜马赫波与马赫角是什么？（2026-10-11）

**问题**：马赫波是什么？它与来流夹角为什么是马赫角？物理含义是什么？正激波里有它吗？

**解答**：

**一、马赫波的来源（运动点源 + 声波圈）**：点源以速度 $V$ 运动，边走边发出以声速 $a$ 传播的扰动。

| $V$ 与 $a$ | 图像 | 结果 |
|---|---|---|
| $V<a$ 亚音速 | 声波圈套着点源，点源在圈内 | 扰动提前传到前方 |
| $V=a$ 音速 | 点源追上声波，圈在点源处相切 | 前方信息挤在一点 |
| $V>a$ 超音速 | 点源甩开声波，圈落在后面被公共圆锥包住 | 圆锥 = **马赫锥** |

马赫锥的母线 = **马赫波**；半顶角 = **马赫角 $\mu$**。

**二、马赫角推导（纯几何）**：$t$ 时刻点源走 $OA=Vt$，$t=0$ 发出的扰动扩成半径 $OB=at$ 的圆。从 $A$ 作切线 $AB$（马赫波），切线 ⊥ 半径，$\triangle OBA$ 为直角三角形：
$$\sin\mu=\frac{OB}{OA}=\frac{at}{Vt}=\frac{a}{V}=\frac{1}{Ma}\;\Rightarrow\;\boxed{\mu=\arcsin\frac{1}{Ma}}$$
即「声速 ÷ 流速」的反正弦，纯几何关系。

**三、物理含义**：马赫锥是扰动影响范围的边界——**锥内 = 影响区（受扰区），锥外 = 寂静区（未扰区）**。$Ma$ 越大 $\mu$ 越小、锥越尖，飞得越快别人越「晚」听到。

**四、为什么教材直接给**：马赫波是**弱扰动的极限**，是后面概念的地基：微弱压缩波 → 强度趋 0 退化为压缩马赫波；膨胀波（普朗特-迈耶膨胀扇）= 一族发散的膨胀马赫波。学「膨胀波 + 微弱压缩波」前必须先懂那个图。

**五、正激波里有马赫角吗？没有。** 分清三个角度：

| 角度 | 符号 | 公式 | 属于 |
|---|---|---|---|
| 马赫角 | $\mu$ | $\mu=\arcsin(1/Ma)$ | 马赫波 |
| 激波角 | $\beta$ | 由 $Ma$、$\theta$ 定 | 斜激波 |
| 偏转角 | $\theta$ | 气流穿过后的偏转 | 斜激波、膨胀波 |

关键：斜激波角 $\beta>\mu$，激波强度 →0 时 $\beta\to\mu$ 退化为马赫波；正激波是**强**波且垂直来流（$\beta=90°$），不涉及 $\mu$。

---

### Q 26｜激波背后的原理：为什么切向不变、必变亚音速、$p,\rho,T$ 骤升（2026-10-11）

**问题**：不要科普，要原理。正激波为什么穿过必变亚音速、$p,\rho,T$ 骤升？斜激波为什么法向减速增压、切向不变、方向偏转？

**解答**：

**总原理**：激波是三大守恒定律的**间断解**（兰金-雨果尼奥关系），加熵增原理，一切结论由此推出。设法向 $n$、切向 $t$：

$$\rho_1V_{1n}=\rho_2V_{2n},\qquad p_1+\rho_1V_{1n}^2=p_2+\rho_2V_{2n}^2$$
$$\rho_1V_{1n}V_{1t}=\rho_2V_{2n}V_{2t},\qquad h_1+\frac{V_1^2}{2}=h_2+\frac{V_2^2}{2}$$

**① 切向不变（动量守恒）**：压力是法向力、切向无分量，切向动量方程无压力项；代入 $\rho_1V_{1n}=\rho_2V_{2n}\neq0$ 约去，得 $\boxed{V_{1t}=V_{2t}}$。根本原因是**切向没有力**。

**② 法向 = 正激波**：$V_{1t}=V_{2t}$ 使能量方程切向项抵消，剩 $h_1+V_{1n}^2/2=h_2+V_{2n}^2/2$；质量、法向动量、能量只含 $V_n$，与正激波逐字相同。故斜激波 = 正激波（法向）+ 切向平移，正激波是 $\beta=90°$ 特例。

**③ 必变亚音速（熵增/第二定律）**：由守恒推出普朗特关系 $V_{1n}V_{2n}=a_*^2$，故 $V_{1n}>a_*$ 必 $V_{2n}<a_*$。两个分支中，熵变 $\Delta s=c_p\ln(T_2/T_1)-R\ln(p_2/p_1)$ 只允许熵增分支：$M_{1n}>1\Rightarrow\Delta s>0$（允许），$M_{1n}<1\Rightarrow\Delta s<0$（违反第二定律）。故只存在压缩激波 $M_{1n}>1\to M_{2n}<1$。后马赫数公式也印证：
$$M_{2n}^2=\frac{1+\frac{\gamma-1}{2}M_{1n}^2}{\gamma M_{1n}^2-\frac{\gamma-1}{2}},\quad M_{1n}>1\Rightarrow \text{分母}-\text{分子}=\tfrac{\gamma+1}{2}(M_{1n}^2-1)>0\Rightarrow M_{2n}^2<1$$

**④ $p,\rho,T$ 骤升（压缩激波）**：
$$\frac{p_2}{p_1}=1+\frac{2\gamma}{\gamma+1}(M_{1n}^2-1)>1,\quad\frac{\rho_2}{\rho_1}=\frac{(\gamma+1)M_{1n}^2}{(\gamma-1)M_{1n}^2+2}>1,\quad\frac{T_2}{T_1}>1$$
「骤」来自激波厚度 $10^{-5}$ mm 量级。密度有上限 $\rho_2/\rho_1\to(\gamma+1)/(\gamma-1)\approx6$，$p,T$ 无上限。

**⑤ 方向偏转（几何）**：切向不变、法向减小 → 合速度向切向（激波面）靠拢：
$$\frac{\tan(\beta-\theta)}{\tan\beta}=\frac{V_{2n}}{V_{1n}}=\frac{\rho_1}{\rho_2}<1\Rightarrow\theta>0$$
此即 $\theta$–$\beta$–$Ma$ 关系的来源。

---

### Q 27｜激波面是什么？方向与位置如何确定？（2026-10-11）

**问题**：激波面是什么？如何确定它的方向和位置？

**解答**：

**一、激波面是什么**：超音速流场中参数（$V,p,\rho,T$）发生**有限跳跃**的**不连续分界面**。是几何面（非实体），三维为曲面、二维为曲线；厚度约几个分子自由程，工程上当作数学间断面（跨过满足兰金-雨果尼奥关系）。

**二、方向如何确定（$\theta$–$\beta$–$Ma$ 关系）**：激波方向由「来流马赫数 $M_1$」+「气流必须偏转的角 $\theta$（由物体几何定）」唯一锁定，解激波角 $\beta$：
$$\tan\theta=\frac{2\cot\beta\,(M_1^2\sin^2\beta-1)}{M_1^2(\gamma+\cos 2\beta)+2}$$
正激波是特例：$\theta=0$、$\beta=90°$（垂直来流）。

**三、位置如何确定**：
- **附着斜激波**：从尖点/前缘发出（$\theta$ 不超上限）。
- **脱体激波**：$\theta$ 超过该 $M_1$ 下**最大偏转角 $\theta_{max}$** 时，激波离开物体成弓形；脱体距离由 $M_1$ 和形状决定（无简单解析式）；驻点处垂直来流（正激波），两侧渐斜。
- **管道正激波**：位置由**背压 $p_b$** 决定（$p_b$ 越高越往上游），方向垂直管轴。

**四、与来流夹角**：$90°$=正激波；倾斜 $\beta$（$\mu<\beta\le90°$）=斜激波；$\beta=\mu$=马赫波（弱极限）。

**五、一句话**：激波面 = 超音速流「必须有限偏转/压缩、又无法平滑完成」的点连成的面；方向由 $\theta$+$M_1$ 定，位置由物体几何或背压定。

---

### Q 28｜激波、马赫波、微弱压缩波、膨胀波的区别与关系（2026-10-11）

**问题**：激波和马赫波（以及微弱压缩波、膨胀波）之间的区别是什么？

**解答**：

**总纲**：这些「波」本质都是超音速流中的扰动，按强度排成谱：马赫波 → 微弱压缩波 → 斜激波 → 正激波；膨胀波是反方向（膨胀）的谱。

| 波 | 强度 | 熵变 | 对方向 | $p,\rho,T$ | $V$ | 形态 |
|---|---|---|---|---|---|---|
| 马赫波 | 无限弱 | 等熵 | 偏 $\mu$ | 微变 | 微变 | 单条直线 |
| 微弱压缩波 | 有限小 | 近似等熵 | 向波面偏 | 略升 | 略降 | 一族收缩马赫波 |
| 膨胀波 | 有限 | **严格等熵** | 背离波面偏 | 降 | 升 | 一族发散马赫波（扇形） |
| 斜激波 | 有限强 | **非等熵** | 向波面偏 | 升 | 降 | 一道间断 |
| 正激波 | 最强 | **非等熵**（最大） | 不偏 | 升 | 降 | 一道间断（垂直） |

**本质区别 1：等熵 vs 非等熵**（分水岭）
- 马赫波等熵（$\Delta s=0$）、膨胀波**严格等熵**、微弱压缩波近似等熵；激波**非等熵**（$\Delta s>0$，正激波最大）。
- 原因：激波 = 无数压缩波汇聚，汇聚处不可逆（粘性耗散、热传导集中）→ 熵增；膨胀波发散、无可逆汇聚 → 等熵。

**本质区别 2：压缩波汇聚成激波，膨胀波只发散**
- 压缩波：后面波在更热密介质中传播更快 → 追上前面 → 汇聚成强间断（激波）。
- 膨胀波：后面波在更稀薄介质中传播更慢 → 越来越发散 → 永不汇聚、永不非等熵。

**激波 vs 马赫波**：马赫波 = 无限弱极限（等熵、参数连续无限小变化）；激波 = 有限强间断（非等熵、参数有限跳跃）。激波强度 →0 时 $\beta\to\mu$ 退化为马赫波；压缩马赫波叠加汇聚成长激波。

**一句话**：压缩方向「马赫波 → 微弱压缩波 → 斜/正激波」越强越非等熵；膨胀方向「膨胀波」永远等熵、永远发散；马赫波是一切波的无限弱极限与基本单元。

**它们的关系（不是并列，而是同一条强度谱上的状态）**：

一张谱：唯一参数是「强度」。膨胀波（负强度）— 马赫波（0）— 微弱压缩波（弱）— 斜激波（强）— 正激波（最强）。

1. **马赫波是基本单元**：微弱压缩波=一族压缩马赫波叠加；膨胀波=一族膨胀马赫波叠加；激波=压缩马赫波汇聚成的强间断。别的波都是马赫波「叠」出来的。

2. **极限/退化（强→弱）**：激波强度 →0 时 $\beta\to\mu$，退化为马赫波；正激波是斜激波 $\beta=90°$ 的特例；斜激波 = 正激波（法向）+ 切向平移。

3. **汇聚/演化（弱→强）**：微弱压缩波传播中后面的波追上叠加，越来越强越陡，最终汇聚成激波——「微弱压缩波」与「激波」是同一压缩过程的弱/强两个阶段。膨胀波只发散，永不汇聚成激波（唯一不对称）。

4. **压缩 vs 膨胀的镜像（但不完全对称）**：都从马赫波出发、方向相反（一个收缩汇聚减速增压、一个发散射开加速减压）；但压缩会汇聚成非等熵激波，膨胀永远等熵扇形。

5. **主线**：从马赫波到正激波 = 同一压缩过程沿强度轴的连续演化；膨胀波是负强度一支。

---

### Q 29｜激波是如何产生的？（2026-10-11）

**问题**：激波是如何产生的？斜激波与马赫波到底怎么联系？

**解答**：

**斜激波与马赫波的直接联系**：超音速绕楔形体（半顶角 $\theta$）时，气流偏转 $\theta$ 由无数无限小偏转叠加，每个小偏转产生一条**压缩马赫波**；这些马赫波在楔尖汇聚，叠成一道**斜激波**（$\beta>\mu$）。故马赫波是斜激波的「原材料」，斜激波是压缩马赫波汇聚成的强间断；强度 →0 时 $\beta\to\mu$ 退化回马赫波。

**根本机制：压缩波汇聚（steepening）**，三步：
1. 压缩使 $T\uparrow$、$a=\sqrt{\gamma RT}\uparrow$、$u\uparrow$ → 扰动传播速度 $c=u+a$ 变大。
2. 后面的压缩波处在已被前面波压缩、更热密的介质中，$c$ 更大 → **追上前面的波**。
3. 汇聚、前沿变陡 → 叠成极薄强间断 = 激波。

**对比（膨胀波不成激波）**：膨胀使 $T\downarrow,a\downarrow,u\downarrow$，后面波更慢 → 只发散、永不汇聚。

**为什么是「间断」而非无限陡**：纯非线性会让前沿无限陡（多值解，不物理）；实际中前沿陡到一定程度，粘性耗散与热传导（只在极陡梯度显著）把它锁在几个分子自由程厚度。故：
> 激波 = 非线性陡化（变陡）× 耗散（停止变陡）的平衡。

**三场景对应**：绕楔形体（偏转 $\theta$）→斜激波；活塞突然加速→正激波（垂直运动方向）；超音速管流背压升高→管内正激波。

**链条**：超音速来流 + 有限扰动源 → 一系列压缩马赫波 → 后面追前面 → 汇聚变陡 → 非线性陡化 vs 粘性/热传导平衡 → 激波。

---

### Q 30｜正激波、斜激波各自如何产生？与「声速干扰」有关吗？（2026-10-11）

**问题**：正激波和斜激波分别如何产生？和「超音速物体发出以声速传播的扰动」那个图像有关吗？

**解答**：

**有关，而且是根本关系**。「声速干扰」图像（马赫锥）说的是：超音速 $V>a$ 时扰动以声速传播、追不上来流，**信息传不到上游**。这是激波产生的**前提**：

| 来流 | 扰动能否传上游 | 气流应对障碍 | 有无激波 |
|---|---|---|---|
| 亚音速 $V<a$ | 能（提前知道） | 平滑绕过 | 无 |
| 超音速 $V>a$ | 不能（不知道） | 撞上才突然调整 | 有 |

- 「声速干扰」解释**为什么**有激波（信息传不上去，只能突然调整）；「压缩波汇聚」解释**怎么**形成（突然调整=压缩波堆积汇聚）。

**斜激波（绕尖楔，半顶角 $\theta$）**：楔尖扰动以声速传播但 $V>a$，全被扫进马赫锥内、传不到前方 → 前方气流不知道障碍、到楔尖才被迫偏转 $\theta$ → 产生一连串压缩马赫波、传不出去而堆积 → 汇聚成从楔尖发出的**附着斜激波**，$\beta>\mu$（有限强度压缩比无限弱马赫波更陡）。

**正激波**：
- 钝头体：偏转角超 $\theta_{max}$，附着斜激波承担不了 → 激波脱离成弓形，驻点处垂直来流（$\theta=0$）即**正激波**（超音速突降亚音速，驻点 $V=0$）。
- 活塞突然加速 / 管流背压升高：高压信号以声速传不上游，压缩波在管内堆积汇聚成**正激波**（垂直来流）。

**通用链条**：$V>a$ → 扰动传不到上游 → 前方气流不知道障碍、无法平滑调整 → 撞上时被迫突然调整 → 压缩马赫波堆积 → 汇聚成激波。

**正/斜区别只在扰动源几何**：尖楔（小 $\theta$）→附着斜激波；钝头（超 $\theta_{max}$）→脱体激波（驻点正激波）；活塞/背压（零偏转）→正激波。

**一句话**：马赫锥是「扰动能传到的边界」，激波就是这条边界上「扰动堆积」的结果。

---

## 4.5 无粘性流体的平面二维流动（平面势流）

### Q 38｜为什么不可压缩流动的散度为零？（2026-10-26）

**问题**：为什么不可压缩流动的散度为零？

**解答**：

**总纲**：散度这个算子在物理上就是「体积膨胀率」，而不可压缩就是「体积不变」，两者一结合，散度必然为零。有两条等价的路。

**路一（几何/物理）**：取随流体运动的微团，边长 $\delta x,\delta y,\delta z$，体积 $\delta V$。$x$ 方向边长变化率：

$$\frac{D(\delta x)}{Dt}=u(x+\delta x)-u(x)=\frac{\partial u}{\partial x}\delta x$$

$y,z$ 同理，体积变化率：

$$\frac{D(\delta V)}{Dt}=\left(\frac{\partial u}{\partial x}+\frac{\partial v}{\partial y}+\frac{\partial w}{\partial z}\right)\delta V=(\nabla\cdot\mathbf{v})\delta V$$

所以

$$\boxed{\ \nabla\cdot\mathbf{v}=\frac{1}{\delta V}\frac{D(\delta V)}{Dt}\ }$$

**散度 = 单位体积微团的体积变化率（相对体积膨胀率）**。不可压缩 = 微团体积不变 = 体积变化率为零 = 散度为零。

**路二（质量守恒/连续性方程）**：连续性方程 $\dfrac{\partial\rho}{\partial t}+\nabla\cdot(\rho\mathbf{v})=0$，展开并合成随体导数：

$$\frac{D\rho}{Dt}+\rho\nabla\cdot\mathbf{v}=0\quad\Longrightarrow\quad\nabla\cdot\mathbf{v}=-\frac{1}{\rho}\frac{D\rho}{Dt}$$

「不可压缩流动」定义为 $D\rho/Dt=0$，代回得 $\nabla\cdot\mathbf{v}=0$。两条路等价：微团质量 $\delta m=\rho\,\delta V$ 守恒，所以「密度不变」和「体积不变」是同一句话。

**两个易混点**：

1. **不可压缩流体 $\ne$ 不可压缩流动**。前者是材料性质（$\rho$ 为常数，如水近似）；后者是流动状态（$D\rho/Dt=0$）。流体力学里「不可压缩」的严格判据是后者。

2. **$\nabla\cdot\mathbf{v}=0$ 不等于「$\rho$ 处处相同」**。它只约束速度场（无散场），不要求密度均匀（如分层海洋 $\rho=\rho(z)$ 仍可不可压缩）。

**关键等价**：因为 $\rho>0$，$\nabla\cdot\mathbf{v}=0\ \Longleftrightarrow\ D\rho/Dt=0$，「散度为零」和「不可压缩流动」是同一件事的两种说法。流函数 $\psi$ 正是建立在这个前提上。

---

### Q 39｜涡量的物理含义是什么？（2026-10-26）

**问题**：涡量的物理含义是什么？

**解答**：

**一句话**：涡量 $\boldsymbol{\omega}=\nabla\times\mathbf{v}$ 是流体微团局部角速度的 2 倍。二维平面流动只有垂直分量：

$$\omega_z=\frac{\partial v}{\partial x}-\frac{\partial u}{\partial y}$$

**推导（十字架法）**：在流场某点放两条互相垂直的物质线元——水平段沿 $x$、竖直段沿 $y$。
- 水平段两端 $v$ 不同，右端大 $(\partial v/\partial x)\delta x$，逆时针倾斜，角速率 $=\partial v/\partial x$；
- 竖直段两端 $u$ 不同，上端大 $(\partial u/\partial y)\delta y$，顺时针倾斜，角速率 $=-\partial u/\partial y$。

微团整体角速度取平均：

$$\Omega_z=\frac{1}{2}\left[\frac{\partial v}{\partial x}+\left(-\frac{\partial u}{\partial y}\right)\right]=\frac{1}{2}\left(\frac{\partial v}{\partial x}-\frac{\partial u}{\partial y}\right)$$

所以 $\omega_z=2\Omega_z$：**涡量 = 2 倍局部角速度**。

**关键洞察（旋转 vs 剪切）**：速度梯度张量拆成对称 + 反对称（对应 Q9 亥姆霍兹分解）：

$$\nabla\mathbf{v}=\underbrace{\tfrac12\left(\nabla\mathbf{v}+\nabla\mathbf{v}^T\right)}_{\text{应变率（变形）}}+\underbrace{\tfrac12\left(\nabla\mathbf{v}-\nabla\mathbf{v}^T\right)}_{\text{旋转（反对称）}}$$

反对称部分就是 $\Omega=\omega/2$。**涡量只对应「旋转」，剪切变形不产生涡量**——一个微团可以被剪得变形，却一点涡量都没有。

**两个例子**：
- 简单剪切流 $u=ky,\ v=0$：$\omega_z=0-k=-k\neq0$，**有旋**（微团其实在翻滚）。
- 自由涡（势涡）$v_\theta=C/r$：$\omega_z=\dfrac{1}{r}\dfrac{\partial(rv_\theta)}{\partial r}=0$（$r>0$），**无旋**——「整体绕圈」$\ne$「局部旋转」（摩天轮车厢不翻转）。

**另一个等价含义（环量密度）**：由斯托克斯公式 $\Gamma=\oint_C\mathbf{v}\cdot d\mathbf{l}=\iint_S\boldsymbol{\omega}\cdot d\mathbf{S}$，对小面元 $\omega_z=\Gamma/\delta S$，即**涡量 = 单位面积的环量**。

**对本章的意义**：势流的核心前提是「无旋」$\boldsymbol{\omega}=0$，二维即 $\dfrac{\partial v}{\partial x}=\dfrac{\partial u}{\partial y}$。正是这个条件保证了速度势 $\varphi$ 存在（$\mathbf{v}=\nabla\varphi$）。

---

### Q 40｜涡线微分方程中的「参变量」是什么？（2026-10-26）

**问题**：在涡线的微分方程中 $t$ 是参变量，请问参变量是什么？

**解答**：

**一句话**：参变量是给曲线「编号」的虚拟自变量（哑变量），本身不是物理量，只是沿曲线跑的「里程桩」。

**数学背景**：一条空间曲线（一维对象）用参数方程表示：

$$x=x(t),\qquad y=y(t),\qquad z=z(t)$$

$t$ 从 $-\infty$ 到 $+\infty$，点沿曲线扫过去画出整条线。这个 $t$ 就是参变量。

**涡线方程里的作用**：涡线定义是「每点切线 = 该点涡量方向」，微分方程（比例形式）：

$$\frac{dx}{\omega_x}=\frac{dy}{\omega_y}=\frac{dz}{\omega_z}$$

等价参数形式：

$$\frac{dx}{dt}=\omega_x,\qquad \frac{dy}{dt}=\omega_y,\qquad \frac{dz}{dt}=\omega_z$$

这里 $t$ 是参变量：$t$ 增加 $dt$，点沿涡量方向移动 $d\mathbf{r}=\boldsymbol{\omega}\,dt$，扫出的曲线切线正好是 $\boldsymbol{\omega}$。

**最容易混的点（两个 $t$ 是两码事）**：涡量场本身依赖物理时间 $\boldsymbol{\omega}=\boldsymbol{\omega}(x,y,z,t)$，而涡线是「冻结」在某时刻 $t_0$ 的瞬时快照。

| 记号 | 含义 |
|---|---|
| $\boldsymbol{\omega}(x,y,z,t)$ 里的 $t$ | 物理时间，画线时冻结成 $t_0$ |
| $\dfrac{dx}{dt}=\omega_x$ 里的 $t$ | 参变量（哑变量），沿曲线跑，**不是时间** |

教材图省事用了同一个字母，才造成混淆。严格写应换成 $\lambda$：

$$\frac{dx}{d\lambda}=\omega_x(x,y,z,t_0),\qquad \frac{dy}{d\lambda}=\omega_y,\qquad \frac{dz}{d\lambda}=\omega_z$$

**与流线完全同理**：流线方程 $\dfrac{dx}{u}=\dfrac{dy}{v}=\dfrac{dz}{w}$ 里的 $s$ 也是参变量。涡线就是把流线里的速度 $\mathbf{v}$ 换成涡量 $\boldsymbol{\omega}$。

---

### Q 41｜涡通量的物理含义是什么？（2026-10-26）

**问题**：涡通量的物理含义是什么？

**解答**：

**一句话**：涡通量 = 通过某曲面的涡量总和 = 沿该曲面边界的速度环量。

**定义**：

$$I=\iint_S \boldsymbol{\omega}\cdot d\mathbf{S}=\iint_S \boldsymbol{\omega}\cdot\mathbf{n}\,dS$$

单位 $(\text{1/s})\cdot\text{m}^2=\text{m}^2/\text{s}$，与环量同量纲。

**核心（斯托克斯公式）**：

$$\iint_S \boldsymbol{\omega}\cdot d\mathbf{S}=\iint_S(\nabla\times\mathbf{v})\cdot d\mathbf{S}=\oint_C\mathbf{v}\cdot d\mathbf{l}=\Gamma$$

**涡通量 = 环量**：同一个量，两种写法——把 $\mathbf{v}$ 沿边线积分，或把 $\boldsymbol{\omega}$ 沿曲面面积分，结果相等。

**「通量」是数学概念**：对任意矢量场 $\mathbf{F}$，通量就是 $\iint_S\mathbf{F}\cdot d\mathbf{S}$，不同场的含义不同：

| 矢量场 | 通量 $\iint\mathbf{F}\cdot d\mathbf{S}$ | 等于 |
|---|---|---|
| 速度 $\mathbf{v}$ | 体积通量 | 体积流率 |
| 涡量 $\boldsymbol{\omega}$ | 涡通量 | 环量 $\Gamma$ |

**与「涡量 = 环量密度」一体两面**：由 $\omega_z=\dfrac{d\Gamma}{dS}$，积回去 $I=\iint\boldsymbol{\omega}\cdot d\mathbf{S}=\Gamma$。涡量是点上的量，涡通量是面上的总量 = 环量。

**开曲面 vs 闭曲面**：

| 曲面 | 涡通量 | 原因 |
|---|---|---|
| 开曲面（有边界 $C$） | $I=\Gamma=\oint_C\mathbf{v}\cdot d\mathbf{l}$ | 斯托克斯公式 |
| 闭曲面（无边界） | $I=0$ | $\nabla\cdot\boldsymbol{\omega}=\nabla\cdot(\nabla\times\mathbf{v})\equiv0$ |

旋度的散度恒为零，故 $\boldsymbol{\omega}$ 是无散场，涡线在流体中不起头不断尾。这是「涡管、涡通量守恒」（亥姆霍兹涡定理）的根基：一根涡管任意截面上涡通量都相等、沿管守恒。

---

### Q 42｜无源和连续之间的关系是什么？（2026-10-26）

**问题**：无源和连续之间的关系是什么？

**解答**：

**一句话**：无源是「连续方程」在不可压缩条件下的化简结果——两者是「特例」与「一般」的关系，不是两个并列的独立概念。

**分别定义**：
- **连续方程（质量守恒，普遍成立）**：$\dfrac{\partial\rho}{\partial t}+\nabla\cdot(\rho\mathbf{v})=0$，展开合成随体导数得 $\dfrac{D\rho}{Dt}+\rho\nabla\cdot\mathbf{v}=0$。
- **无源（无散、solenoidal）**：$\nabla\cdot\mathbf{v}=0$。「无源」名字来自散度的物理含义——$\nabla\cdot\mathbf{v}>0$ 为源、$<0$ 为汇、$=0$ 无源无汇。

**关系推导**：把不可压缩定义 $D\rho/Dt=0$ 代入连续方程：

$$\frac{D\rho}{Dt}+\rho\nabla\cdot\mathbf{v}=0\quad\xrightarrow{D\rho/Dt=0}\quad\nabla\cdot\mathbf{v}=0$$

即

$$\text{连续方程（恒成立）}\ \xrightarrow{\text{不可压缩}}\ \text{无源}\ \nabla\cdot\mathbf{v}=0$$

连续方程是普遍真理（质量守恒），无源是它在不可压缩假设下的结论。所以「无源」$\nabla\cdot\mathbf{v}=0$ 与 Q38「不可压缩流动散度为零」是同一件事。

**放进势流框架**：两个「无」分别来自两个前提，作用于速度场的不同导数：

| 条件 | 数学 | 来自 | 导出函数 |
|---|---|---|---|
| 无源 | $\nabla\cdot\mathbf{v}=0$ | 连续方程 + 不可压缩 | 流函数 $\psi$ |
| 无旋 | $\nabla\times\mathbf{v}=0$ | 无旋条件 | 速度势 $\varphi$ |

既无源又无旋时，$\psi$ 与 $\varphi$ 同时存在，满足柯西-黎曼关系、都满足拉普拉斯方程——这就是平面势流理论的骨架。

---

### Q 43｜类比流量与涡量（2026-10-26）

**问题**：类比一下流量和涡量。

**解答**：

**一句话**：流量和涡量是描述速度场的两个独立「性格」——流量（散度）管源汇，涡量（旋度）管旋转，各有一条平行的定理链。

**两条平行的定理链**：

| | 流量体系（源汇） | 涡量体系（旋转） |
|---|---|---|
| 微分量（点） | 散度 $\nabla\cdot\mathbf{v}$ | 涡量 $\boldsymbol{\omega}=\nabla\times\mathbf{v}$ |
| 积分量（面/线） | 流量 $\oiint_S\mathbf{v}\cdot d\mathbf{S}$ | 环量 $\oint_C\mathbf{v}\cdot d\mathbf{l}$ |
| 联系定理 | 高斯定理 | 斯托克斯定理 |
| 物理含义 | 源/汇 | 旋转 |

$$\iiint_V(\nabla\cdot\mathbf{v})\,dV=\oiint_S\mathbf{v}\cdot d\mathbf{S},\qquad \iint_S(\nabla\times\mathbf{v})\cdot d\mathbf{S}=\oint_C\mathbf{v}\cdot d\mathbf{l}$$

**最关键的类比（密度）**：微分量是积分量的密度。

- 散度 $\nabla\cdot\mathbf{v}$ = 流量的体密度（源强密度）；
- 涡量 $\boldsymbol{\omega}$ = 环量的面密度（旋转强度）。

即 $\text{流量}=\int(\text{散度})\,dV$，$\text{环量}=\int(\text{涡量})\,dS$。

**两个独立维度**：源/无源 与 旋/无旋 彼此独立，可自由组合（无源无旋=势流；无源有旋=纯涡；有源无旋=纯势；有源有旋）。流量回答「流体从哪来到哪去」，涡量回答「流体怎么转」。这正是亥姆霍兹分解（任何场 = 无旋部分 + 无源部分）的伏笔。

---

### Q 44｜微分形式到积分形式，是否还需要对积分路径进行界定？（2026-10-26）

**问题**：方程的微分形式到积分形式，是否还需要对积分的路径进行界定？

**解答**：

**一句话**：需要界定，但「界定」是「选定一个任意区域」，不是「锁定某条特殊路径」。

**局部 vs 整体**：
- 微分形式逐点成立，不涉及任何区域/路径；
- 积分形式必须在一个区域（控制体 $V$、闭合曲面 $S$、闭合曲线 $C$）上才能写出。

以连续方程为例：

$$\underbrace{\frac{\partial\rho}{\partial t}+\nabla\cdot(\rho\mathbf{v})=0}_{\text{微分形式，逐点}}\ \longleftrightarrow\ \underbrace{\frac{d}{dt}\iiint_V\rho\,dV+\oiint_S\rho\mathbf{v}\cdot d\mathbf{S}=0}_{\text{积分形式，对控制体 }V}$$

**关键：区域是「任意」的**。积分形式不锁定某个 $V/S/C$，随便选哪个都成立。正是这个「任意性」保证了两者等价：
- 微分 → 积分：每点成立，故对任意 $V$ 积分都对；
- 积分 → 微分：靠「任意性」让 $V$ 收缩到一点，才能从整体回到局部。

若积分形式只对某条特定路径成立，就回不到微分形式，两者不等价。

**「界定」的两层含义**：

| 对象 | 要不要定 | 怎么定 |
|---|---|---|
| 区域范围 | 要，但任意 | 按方便选（如动量定理选进出口已知断面的控制体） |
| 方向取向 | 必须定 | 外法线、绕行方向（右手系），决定符号正负 |

**重要副产品（积分形式更「强」）**：微分形式要求场光滑可微；积分形式不要求，能处理间断（激波）。激波处 $\rho,\mathbf{v}$ 跳变、导数不存在，微分形式失效，积分形式仍成立——所以激波关系式（Rankine–Hugoniot）从积分形式推出，而非微分形式。

---

### Q 45｜「沿流线积分」是什么意思？（2026-10-26）

**问题**：你说的「沿流线积分」是什么意思？

**解答**：

**一句话**：沿流线积分 = 把运动方程点乘流线切向 $d\mathbf{r}$（投影）再沿线积分（累加），物理上就是「功能原理」，结果得到伯努利方程。

**具体推导（欧拉方程 → 伯努利）**：定常无粘欧拉方程（$F=ma$ 微分形式）：

$$(\mathbf{v}\cdot\nabla)\mathbf{v}=-\frac{1}{\rho}\nabla p+\mathbf{g}$$

**第 1 步**：两边点乘流线切向微元 $d\mathbf{r}$（$d\mathbf{r}\parallel\mathbf{v}$），把矢量方程投影到流线方向。

**第 2 步**：用恒等式 $(\mathbf{v}\cdot\nabla)\mathbf{v}=\nabla(v^2/2)-\mathbf{v}\times(\nabla\times\mathbf{v})$。因 $\mathbf{v}\times(\nabla\times\mathbf{v})\perp\mathbf{v}$ 且 $d\mathbf{r}\parallel\mathbf{v}$，故 $[\mathbf{v}\times(\nabla\times\mathbf{v})]\cdot d\mathbf{r}=0$，左边只剩 $d(v^2/2)$。

**第 3 步**：整理成全微分（$\rho$ 常数、$\mathbf{g}=-g\hat{\mathbf{k}}$）：

$$d\!\left(\frac{v^2}{2}\right)=-\frac{1}{\rho}dp-g\,dz\ \Longrightarrow\ d\!\left(\frac{v^2}{2}+\frac{p}{\rho}+gz\right)=0$$

**第 4 步**：沿线从 1 到 2 积分得伯努利方程：

$$\frac{v_2^2}{2}+\frac{p_2}{\rho}+gz_2=\frac{v_1^2}{2}+\frac{p_1}{\rho}+gz_1$$

原三个分量的偏微分方程被「沿流线积分」变成一条代数式。

**为什么必须沿流线**：推导依赖 $d\mathbf{r}\parallel\mathbf{v}$ 才能消掉旋转项 $\mathbf{v}\times(\nabla\times\mathbf{v})$。沿任意不平行于 $\mathbf{v}$ 的路径积分，该项消不掉、左边不是全微分，得不到干净的伯努利式。所以「沿流线」是化简成立的必要条件（与 Q44「任意区域」不同——那里是守恒律积分，区域任意；这里是运动方程沿流线投影，路径特定）。

**物理本质（功能原理）**：点乘 $d\mathbf{r}$ 再积分 = 力 × 位移 = 功，把 $F=ma$ 变成功能原理：

$$\int\rho[(\mathbf{v}\cdot\nabla)\mathbf{v}]\cdot d\mathbf{r}=\int(-\nabla p)\cdot d\mathbf{r}+\int\rho\mathbf{g}\cdot d\mathbf{r}$$

即 动能增量 $\frac{\rho}{2}(v_2^2-v_1^2)$ = 压力做功 $-(p_2-p_1)$ + 重力做功 $-\rho g(z_2-z_1)$。伯努利方程 = 沿一条流线的机械能守恒。

---

### Q 46｜涡管强度是什么？与速度环量、涡通量的关系（2026-10-26）

**问题**：涡管强度是什么？它和速度环量、涡通量之间有什么关系？

**解答**：

**一句话**：涡管强度 = 涡通量 = 速度环量（对涡管的横截面而言），三者是同一个量的三个名字。

**涡管定义**：取一条小闭合曲线，过每点作涡线，围成的管状曲面即涡管。

**涡管强度 = 涡通量（定义）**：

$$I=\iint_S\boldsymbol{\omega}\cdot d\mathbf{S}$$

**= 速度环量（斯托克斯公式）**：

$$I=\iint_S\boldsymbol{\omega}\cdot d\mathbf{S}=\oint_C\mathbf{v}\cdot d\mathbf{l}=\Gamma$$

| 名称 | 写法 | 视角 |
|---|---|---|
| 涡通量 | $\iint_S\boldsymbol{\omega}\cdot d\mathbf{S}$ | 面积分（涡量总和） |
| 速度环量 | $\oint_C\mathbf{v}\cdot d\mathbf{l}$ | 线积分（速度沿线累积） |
| 涡管强度 | $I$ | 物理名字（涡管多强） |

**沿管不变（亥姆霍兹第一涡定理）**：同一涡管任意两截面涡通量相等。用高斯定理 + $\nabla\cdot\boldsymbol{\omega}\equiv0$ 证：闭合面 $S_1+S_2+S_{\text{壁}}$ 上 $\oiint\boldsymbol{\omega}\cdot d\mathbf{S}=0$，管壁法向分量为零，故 $\iint_{S_1}=\iint_{S_2}$。根源是旋度的散度恒为零，涡管不能在流体中消失。

**点涡（自由涡）例子**：$v_\theta=\dfrac{\Gamma}{2\pi r}$，$v_r=0$。绕半径 $r$ 圆周的环量 $\Gamma=\oint v_\theta r\,d\theta=\Gamma$，与 $r$ 无关。点涡是涡管的浓缩极限：涡量处处为零（除 $r=0$ 奇点），全部涡通量集中在一条涡线上。故点涡强度 $\Gamma$ = 环量 = 涡通量 = 涡管强度。

---

### Q 47｜涡管与涡束的含义、物理意义及与流线的关系（2026-10-26）

**问题**：讲一下涡管和涡束的含义、物理意义，以及和流线的关系与区别。

**解答**：

**含义（涡线 → 涡管 → 涡束，与流线族完全平行）**：

| 层次 | 流线族（切于 $\mathbf{v}$） | 涡线族（切于 $\boldsymbol{\omega}$） |
|---|---|---|
| 线 | 流线 | 涡线 |
| 面（管） | 流管 | 涡管 |
| 体（束） | 流束 | 涡束 |

- **涡线**：切线沿涡量 $\boldsymbol{\omega}$ 的曲线（类比流线切线沿 $\mathbf{v}$）。
- **涡管**：取一条不与涡线重合的闭合曲线，过每点作涡线围成的管状面（类比流管）。
- **涡束**：涡管内充满的旋转流体（类比流束）。有时也指横截面很小的涡管（涡丝），是涡管的极限情形，二维下即点涡。

涡管偏重「面」（几何），涡束偏重「体」（里面的流体）。

**物理意义**：涡管/涡束是旋转流体的「芯」（龙卷风柱、水漩涡、烟圈）。由 $\nabla\cdot\boldsymbol{\omega}\equiv0$ 推出两个硬性质：
1. **涡束不能中断**：要么自身闭合成环（涡环），要么两端终止于边界/自由面。
2. **强度沿管守恒**（亥姆霍兹第一涡定理）：$I=\Gamma\approx\omega\cdot A$ 沿管不变，故截面越细角速度越快（滑冰收臂）。

**与流线的关系和区别**：流线切于 $\mathbf{v}$，涡线切于 $\boldsymbol{\omega}$，一般不是同一条曲线。

| | 流线（族） | 涡线（族） |
|---|---|---|
| 切线方向 | 速度 $\mathbf{v}$ | 涡量 $\boldsymbol{\omega}$ |
| 描述 | 流体往哪流 | 流体怎么转 |
| 构成面/体 | 流管/流束 | 涡管/涡束 |

点涡/刚体旋转中，流线是同心圆、涡线是过中心的直线，两者垂直。只有 $\mathbf{v}\parallel\boldsymbol{\omega}$（Beltrami 流）时流线才与涡线重合；一般流动两者不重合、可交叉，是两套独立曲线。

---

### Q 48｜涡束外圆周流线的环量为常数、涡束外无旋的推导（2026-10-26）

**问题**：教材说「涡束外沿任一半径为 $r$ 的圆周流线的速度环量等于涡束的涡通量，表明涡束以外区域涡量为 0」。这是什么意思？如何推导？

**解答**：

（先厘清：最后那句应是「涡束以外区域**涡量**为 0」，不是「速度环量为 0」——外面环量是常数 $\Gamma$，并非零。）

**含义**：取半径 $R$ 的涡束，在外面（$r>R$）任取半径 $r$ 的圆周流线：(1) 其速度环量 $\Gamma$ 是常数，不随 $r$ 变；(2) 该常数等于涡束的涡通量（强度）；(3) 故涡束外无涡量、无旋。

**推导（斯托克斯定理）**：
1. $\Gamma(r)=\oint_C\mathbf{v}\cdot d\mathbf{l}=\iint_S\boldsymbol{\omega}\cdot d\mathbf{S}$（环量 = 圆盘内涡通量）。
2. $r>R$ 时圆盘包住整个涡束，故 $\Gamma(r)=\Gamma_0=$ 常数。
3. 取 $r_1<r_2$（均 $>R$），$\Gamma(r_2)-\Gamma(r_1)=\iint_{\text{圆环}}\boldsymbol{\omega}\cdot d\mathbf{S}=0$。
4. 圆环任意，故圆环内处处 $\boldsymbol{\omega}=0$，即涡束外无旋。

**核心**：环量不变 ⟺ 涡量为零。因为涡量 = 环量密度 $\omega_z=\dfrac{d\Gamma}{dS}$；环量不随半径增，说明外面没攒出新环量，即无涡量。

**兰金涡模型**：

$$v_\theta=\begin{cases}\Omega r, & r<R\ \text{（刚体旋转，涡量 }2\Omega\neq0\text{）}\\ \dfrac{\Gamma}{2\pi r}, & r>R\ \text{（自由涡，涡量 }0\text{）}\end{cases}$$

环量：里面 $\Gamma(r)=2\Omega\pi r^2$ 随 $r^2$ 增（有涡量）；外面 $\Gamma(r)=\Gamma_0$ 常数（无涡量）。点涡是 $R\to0$ 的极限：涡量全集中在中心涡线上，外面无旋但环量仍为 $\Gamma$、速度 $v_\theta=\Gamma/2\pi r$ 不为零。

---

### Q 49｜涡线是「自转轴方向」不是「公转轴」（2026-10-26）

**问题**：流体都绕着自身的涡线旋转吗？直涡束不是绕中心轴转、而不是绕自己涡线转吗？

**解答**：

**核心误区**：涡线不是「公转轴」，是「自转轴方向」。先分两种「转」：

| | 公转 | 自转 |
|---|---|---|
| 绕什么 | 绕中心轴 | 绕自己中心 |
| 是什么 | 轨道运动（整体绕圈） | 局部旋转（微团翻转） |
| 涡量管不管 | 不管 | 管（$\boldsymbol{\omega}=2\times$自转角速度） |

涡量只描述自转，与公转无关。所以涡线是自转轴方向的轨迹，不是流体绕转的轴。「流体绕涡线转」是错的；正确的是：**流体微团绕自己中心自转，自转轴方向 = 涡线方向**。

**直涡束（刚体旋转芯 $v_\theta=\Omega r$）**：两件事同时发生、方向都在 $z$，故易混：
- 公转：微团绕中心轴转圈；
- 自转：微团绕自己中心翻转。

两者角速度都是 $\Omega$、方向都沿 $z$，故 $\boldsymbol{\omega}=2\Omega\hat{\mathbf{k}}$ 处处沿 $z$，涡线是过每点的 $z$ 向直线。「绕中心轴公转」与「涡线沿 $z$」不矛盾：公转轴是一根轴，涡线是每点的方向场。

**最有说服力的例子（自由涡）**：$v_\theta=\Gamma/2\pi r$，流体明明绕中心转圈，但

$$\omega_z=\frac{1}{r}\frac{\partial(rv_\theta)}{\partial r}=0\quad(r>0)$$

涡量处处为零、没有涡线。这直接证明「涡线 ≠ 公转轴」：若涡线是公转轴，自由涡绕圈就该有涡线；正因它「只绕圈、不自转」，涡量才为零。

| | 公转 | 自转 | 涡量 | 涡线 |
|---|---|---|---|---|
| 摩天轮（自由涡） | 有 | 无 | $\omega=0$ | 无 |
| 旋转木马（刚体旋转） | 有 | 有 | $\omega=2\Omega$ | 沿 $z$ 直线 |

---

### Q 50｜涡量自转如何激发别处流体公转：诱导速度与 Biot–Savart（2026-10-26）

**问题**：是不是只有自转的微团才有涡量、公转不算涡量，且自转激发别处流体公转（就是模型算出的速度）？

**解答**：

**确认三点（均正确）**：
1. 有涡量 = 微团自转（$\boldsymbol{\omega}=2\times$自转角速度）；
2. 公转不是涡量；
3. 自转激发别处流体公转——这叫**诱导速度**，由**毕奥-萨伐尔定律（Biot–Savart）**给出。

**诱导速度机制**：

$$\mathbf{v}(\mathbf{r})=\frac{1}{4\pi}\int\frac{\boldsymbol{\omega}(\mathbf{r}')\times(\mathbf{r}-\mathbf{r}')}{|\mathbf{r}-\mathbf{r}'|^3}\,dV'$$

只要有涡量分布，就在全空间（含无涡量处）诱导出速度场。对强度 $\Gamma$ 的直涡线，积分得 $\mathbf{v}=\dfrac{\Gamma}{2\pi r}\hat{\mathbf{e}}_\theta$——正是点涡模型的速度。

**关键精确性**：诱导出的公转场本身**无旋**（涡外 $\boldsymbol{\omega}=0$）。涡的自转传出去的是纯公转（无旋环流），不是新自转；涡量待在涡里不扩散。

**电磁类比**：

| 电磁学 | 流体力学 |
|---|---|
| 电流 $I$ | 涡量 $\boldsymbol{\omega}$ |
| 诱导磁场 $\mathbf{B}$ | 诱导速度 $\mathbf{v}$ |
| Biot–Savart 定律 | Biot–Savart 定律 |
| 磁场无散 $\nabla\cdot\mathbf{B}=0$ | 诱导速度无旋（涡外） |

**延伸**：诱导速度还决定涡自己会动——每根涡线都在其他涡线诱导的速度场里被拖着走，是涡相互作用（涡动力学、点涡绕转）的根源。

---

### Q 51｜如何判断该用哪个方程：适用条件与选择框架（2026-10-26）

**问题**：伯努利方程什么时候能用、欧拉运动方程什么时候能用？面对连续性方程、运动方程等一堆方程，教材有时用这个有时用那个，该怎么判断？

**解答**：

**总纲**：所有方程是「两个守恒律」的不同形态。质量守恒→连续性方程；动量守恒→运动方程（欧拉无粘/N-S 有粘）、动量定理/动量矩定理（积分形式）、伯努利（沿流线积分）、静力学（$v=0$）。所以「选哪个」=「取动量守恒的哪个形态最方便」。

**第一问：求什么（目标决定方程）**：

| 求解目标 | 用什么 |
|---|---|
| 静止流体压力 | 静力学 $p+\rho gz=\text{const}$ |
| 沿流线两点 $v,p,z$ 关系 | 伯努利 + 连续性 |
| 流体对物体的力 | 动量定理 $\sum\mathbf{F}=\dot m(\mathbf{v}_2-\mathbf{v}_1)$ |
| 力矩 | 动量矩定理 |
| 详细速度场 | 连续性 + 运动方程（欧拉/N-S） |

**第二问：什么性质（决定方程形式）**：有粘/无粘→N-S/欧拉；定常/非定常→伯努利能否用；可压/不可压→连续性形式；沿流线/无旋→伯努利常数是否全场统一。

**伯努利 vs 欧拉（特例 vs 一般）**：欧拉 $\xrightarrow{\text{定常+不可压+沿流线积分}}$ 伯努利。伯努利四条件（缺一不可）：无粘、定常、不可压缩、沿流线。

| 条件 | 不满足会怎样 |
|---|---|
| 无粘 $\mu=0$ | 粘性耗散，机械能不守恒 |
| 定常 $\partial\mathbf{v}/\partial t=0$ | 出现非定常项 $\partial\varphi/\partial t$ |
| 不可压 $\rho=\text{const}$ | 需换可压形式 |
| 沿流线 | 不同流线常数不同（无旋时全场统一） |

**判断流程**：① 动还是静？静→静力学。② 求什么？力→动量定理；力矩→动量矩定理；两点关系→③；速度场→④。③ 伯努利四条件满足？是→伯努利+连续性；否→④。④ 有粘？→N-S 化简；无粘→欧拉。

**常见题型搭配**：皮托管→伯努利（驻点）；文丘里/孔口→连续性+伯努利；弯管/喷管/平板受力→连续性+伯努利+动量定理；旋转喷头→动量矩定理；静止压力→静力学；粘性管流→N-S 化简；无粘绕流→欧拉/势流。

**一句话**：先问「求什么」，再问「什么性质」；伯努利、动量定理都是动量方程的衍生形态，选它们是因为特定条件下更快，不是必须用。

---

---

## 5. 粘性流体动力学

### Q 15｜粘性流体运动方程（N-S 方程）的推导与详细例题（2026-10-09）

**问题**：完全看不懂粘性流体的运动方程，请详细讲述，并在推导中给出非常详细的例子。

**解答**：

**总纲**：N-S 方程 = 牛顿第二定律 $F=ma$ 的流体版。链条：一维粘性直觉 → 应力张量 → 本构关系 → 代入 $F=ma$。

**第 0 步（一维粘性直觉，库埃特流）**：两平板，下板静止、上板以 $U$ 滑动，中间流体线性分布 $u(y)=\dfrac{U}{h}y$。牛顿粘性定律 $\tau=\mu\dfrac{du}{dy}$（粘性应力 = 粘度 × 速度梯度）。

**第 1 步（应力张量，9 分量）**：流体微团每个面受法向应力 $\sigma_{xx},\sigma_{yy},\sigma_{zz}$ 和切向应力 $\sigma_{xy}$ 等。记号 $\sigma_{ij}$：$i$=作用面法向，$j$=力的方向。对称 $\sigma_{ij}=\sigma_{ji}$。

**第 2 步（本构关系）**：牛顿流体应力 = 压力 + 粘性应力（正比应变率）：
$$\sigma_{ij}=-p\delta_{ij}+2\mu\varepsilon_{ij}+\lambda\delta_{ij}(\nabla\cdot\mathbf{v})$$
不可压缩时：切应力 $\sigma_{xy}=\mu\left(\dfrac{\partial u}{\partial y}+\dfrac{\partial v}{\partial x}\right)$，法向应力 $\sigma_{xx}=-p+2\mu\dfrac{\partial u}{\partial x}$。

**第 3 步（代入 $F=ma$）**：微团 $x$ 方向受力 = 重力 $\rho g_x dV$ + 表面力 $\left(\dfrac{\partial\sigma_{xx}}{\partial x}+\dfrac{\partial\sigma_{yx}}{\partial y}+\dfrac{\partial\sigma_{zx}}{\partial z}\right)dV$。约掉 $dV$ 得动量方程一般形式：
$$\rho\frac{Du}{Dt}=\rho g_x+\frac{\partial\sigma_{xx}}{\partial x}+\frac{\partial\sigma_{yx}}{\partial y}+\frac{\partial\sigma_{zx}}{\partial z}$$

**第 4 步（代入本构关系得 N-S 方程）**：不可压缩 $\nabla\cdot\mathbf{v}=0$ 时，粘性项合并为 $\mu\nabla^2u$，得：
$$\rho\left(\frac{\partial\mathbf{v}}{\partial t}+(\mathbf{v}\cdot\nabla)\mathbf{v}\right)=-\nabla p+\mu\nabla^2\mathbf{v}+\rho\mathbf{g}$$
$x$ 分量：
$$\rho\left(\frac{\partial u}{\partial t}+u\frac{\partial u}{\partial x}+v\frac{\partial u}{\partial y}+w\frac{\partial u}{\partial z}\right)=-\frac{\partial p}{\partial x}+\mu\nabla^2u+\rho g_x$$

**第 5 步（逐项物理意义）**：

| 项 | 含义 |
|----|------|
| $\rho\partial\mathbf{v}/\partial t$ | 局部加速度 |
| $\rho(\mathbf{v}\cdot\nabla)\mathbf{v}$ | 迁移加速度 |
| $-\nabla p$ | 压力梯度力 |
| $\mu\nabla^2\mathbf{v}$ | 粘性力 |
| $\rho\mathbf{g}$ | 重力 |

**第 6 步（例 1 库埃特流）**：假设 $u=u(y)$，$v=w=0$，定常、无压力梯度，N-S 方程 $x$ 分量退化为 $d^2u/dy^2=0$，积分 $u=C_1y+C_2$，边界 $u(0)=0,\ u(h)=U$ 得 $\boxed{u=\frac{U}{h}y}$（线性剖面，与直觉一致）。

**第 7 步（例 2 泊肃叶流）**：两静止平板 $y=\pm h$，恒压力梯度。N-S 退化为 $\dfrac{d^2u}{dy^2}=\dfrac{1}{\mu}\dfrac{\partial p}{\partial x}$，积分两次 + 边界 $u(\pm h)=0$ 得 $\boxed{u=-\dfrac{h^2}{2\mu}\dfrac{\partial p}{\partial x}\left(1-\dfrac{y^2}{h^2}\right)}$（抛物线剖面）。

### Q 16｜N-S 方程的解题方法与简单例题（2026-10-09）

**问题**：对题目如何分析、如何解题？给出一些简单例子。

**解答**：

**五步法**：

| 步骤 | 内容 | 关键点 |
|------|------|--------|
| ① 定假设 | 定常/非定常、几维、速度依赖、压力梯度、重力方向 | 假设定错全错 |
| ② 连续性方程 | 用 $\nabla\cdot\mathbf{v}=0$ 判断速度分量关系 | 辅助 |
| ③ 代入化简 | 判零消项，得常微分方程 | 核心技能「判零」 |
| ④ 积分 | 解常微分方程（常两次积分） | 含待定常数 |
| ⑤ 边界条件 | 无滑移、自由面、对称面 | 定常数 |

**判零依据**：定常→$\partial/\partial t=0$；$u=u(y)$→$\partial u/\partial x=0$；$v=w=0$→对流项为零；无压力梯度→$\partial p/\partial x=0$；重力不在 $x$ 向→$g_x=0$。

**例 1（斜板重力薄膜流）**：液体沿倾角 $\theta$ 斜板流下，板 $y=0$、自由面 $y=h$。
假设 $u=u(y)$，$v=w=0$，定常，$\partial p/\partial x=0$，$g_x=g\sin\theta$。
N-S 化简：$\mu\dfrac{d^2u}{dy^2}=-\rho g\sin\theta$。
积分 + 边界（$u(0)=0$，自由面 $\dfrac{du}{dy}\big|_{y=h}=0$）：
$$\boxed{u(y)=\frac{\rho g\sin\theta}{2\mu}y(2h-y)}$$
（抛物线，自由面最快）。

**例 2（库埃特+压力梯度叠加）**：下板静止、上板 $U$ 移动 + 恒压力梯度。
化简：$\dfrac{d^2u}{dy^2}=\dfrac{1}{\mu}\dfrac{\partial p}{\partial x}$。
积分 + 边界 $u(0)=0,\ u(h)=U$：
$$\boxed{u=U\frac{y}{h}+\frac{1}{2\mu}\frac{\partial p}{\partial x}y(y-h)}$$
= 库埃特（线性）+ 泊肃叶（抛物线），**线性叠加**。

**例 3（圆管泊肃叶，柱坐标）**：半径 $R$ 圆管，恒压力梯度。柱坐标粘性项不同：
$$\frac{1}{r}\frac{d}{dr}\left(r\frac{du}{dr}\right)=\frac{1}{\mu}\frac{\partial p}{\partial x}$$
边界 $u(R)=0$、中心 $\dfrac{du}{dr}\big|_{r=0}=0$：
$$\boxed{u(r)=-\frac{R^2}{4\mu}\frac{\partial p}{\partial x}\left(1-\frac{r^2}{R^2}\right)}$$

**边界条件对应物理**：壁面→无滑移（$u=$壁面速度）；自由液面→剪应力零（$\partial u/\partial y=0$）；对称轴→梯度零（$\partial u/\partial r=0$）。

---

### Q 37｜N-S 方程的本质、推导，及其与连续性、运动、伯努利方程的关系（2026-10-11）

**问题**：给我讲一下 NS 方程，以及这个方程是如何得到的，它和连续性方程、运动方程、伯努利方程都有什么区别、有什么关系？

**解答**：

**一句话定位**：N-S 方程**就是**运动方程——它是「动量守恒」在**粘性牛顿流体**上的具体形式。它和连续性方程、能量方程是**并列的三大守恒方程**；而伯努利方程不是独立的守恒方程，它是运动方程（无粘版）沿流线积分出来的**结果**。

**一、N-S 方程长什么样**

$$\rho\frac{D\mathbf{v}}{Dt}=-\nabla p+\mu\nabla^2\mathbf{v}+\rho\mathbf{g}$$

即展开形式：

$$\rho\left(\frac{\partial\mathbf{v}}{\partial t}+(\mathbf{v}\cdot\nabla)\mathbf{v}\right)=-\nabla p+\mu\nabla^2\mathbf{v}+\rho\mathbf{g}$$

各项物理意义：

| 项 | 名称 | 含义 |
|---|---|---|
| $\rho\dfrac{D\mathbf{v}}{Dt}$ | 惯性项（密度 × 随体加速度） | 微团动量变化率，即 $F=ma$ 里的 $ma$ |
| $-\nabla p$ | 压力梯度力 | 两侧压力差驱动流体 |
| $\mu\nabla^2\mathbf{v}$ | 粘性力 | 内摩擦，速度分布不均匀时的「扩散」 |
| $\rho\mathbf{g}$ | 体积力（重力） | 单位体积所受重力 |

**二、它是怎么推出来的（4 步）**

**第 1 步：牛顿第二定律 $F=ma$**。取一流体微团，$ma$ 写成单位体积形式即 $\rho\dfrac{D\mathbf{v}}{Dt}$。外力分两类：
- 体积力 $\rho\mathbf{g}$（重力）；
- 表面力：相邻流体通过微团表面传递的力，用**应力张量** $\boldsymbol{\sigma}$ 描述。

动量守恒的一般形式（尚未用到粘性假设）：

$$\rho\frac{D\mathbf{v}}{Dt}=\nabla\cdot\boldsymbol{\sigma}+\rho\mathbf{g}$$

**第 2 步：把应力拆成「压力 + 粘性应力」**：

$$\boldsymbol{\sigma}=-p\mathbf{I}+\boldsymbol{\tau}$$

其中 $-p\mathbf{I}$ 是各向同性的压力（静水压那种），$\boldsymbol{\tau}$ 是粘性切应力张量（压力之外的剩余部分）。

**第 3 步：牛顿流体的本构关系（关键一步）**。由实验/定义：粘性应力正比于**应变率**（速度梯度的对称组合）：

$$\tau_{ij}=\mu\left(\frac{\partial u_i}{\partial x_j}+\frac{\partial u_j}{\partial x_i}\right)$$

（不可压缩情形；$u_1=u,\ u_2=v,\ u_3=w$。）

**第 4 步：代回去**。把第 3 步代入第 2 步、再代入第 1 步，利用不可压缩 $\nabla\cdot\mathbf{v}=0$ 把粘性项合并成 $\mu\nabla^2\mathbf{v}$，即得 N-S 方程。

**三、它和几个方程的关系（重点）**

| 方程 | 守恒什么 | 与 N-S 的关系 |
|---|---|---|
| 连续性方程 | 质量 | **并列独立**，一个管质量、一个管动量，要联立求解 |
| 运动方程 | 动量 | **就是同一个东西**，N-S 是它在粘性牛顿流体下的具体形式 |
| 欧拉方程 | 动量（无粘） | N-S 取 $\mu=0$ 的**特例** |
| 伯努利方程 | 能量（沿流线） | 欧拉方程沿流线积分出来的，**非独立** |

从一般到特殊的链条：

$$\text{动量守恒}\ F=ma\ \xrightarrow{\text{牛顿流体本构}}\ \text{N-S 方程}\ \xrightarrow{\mu=0}\ \text{欧拉方程}\ \xrightarrow{\text{沿流线积分}}\ \text{伯努利方程}$$

三大守恒的并列关系：

$$\text{连续性方程（质量）}\ \parallel\ \text{动量方程（N-S / 欧拉）}\ \parallel\ \text{能量方程}$$

**四、一句话总结区别与联系**

- **连续性**与**N-S（运动）**是两条**独立**的守恒定律，解流动必须**联立**；
- **欧拉方程**是 N-S 丢掉粘性项的特例，本质仍是运动方程；
- **伯努利**不是独立方程，是欧拉方程在定常、无粘、沿流线条件下的**能量积分**——它是「结果」，不是「起点」。

---

---

### Q 52｜本构方程是什么意思？为什么守恒方程之外还需要它？（2026-11-18）

**我的问题**：老师说本构方程是流体力学里面最难的部分，请你给我好好讲一下本构方程是什么意思

**解答（聊天原文，标题层级已适配本节）**：

可以。你可以先把本构方程理解成：**描述材料受到某种作用时，会如何响应的关系式。**

同样受到外力，橡皮筋会明显伸长，钢丝伸长很小；同样以一定速度搅动，水比较容易流动，蜂蜜则更“黏”。它们都遵守牛顿第二定律，但表现不同，是因为**材料自身的性质不同**。本构方程就是把这种材料特性写成数学关系。

#### 一、为什么有了守恒方程，还需要本构方程？

先把两类方程区分开：

- **守恒方程**说的是自然规律：质量、动量、能量如何守恒。无论是水、空气，还是蜂蜜，都要遵守。
- **本构方程**说的是材料如何响应：比如某种流体在给定运动和变形情况下，会产生多大的应力。不同材料的本构方程或其中的参数可以不同。

就像研究物体运动时，牛顿第二定律告诉我们“合力 = 质量 × 加速度”，但它本身不会告诉我们弹簧力有多大。我们还需要弹簧的关系式 $F=kx$。流体中的本构方程，作用与这个“弹簧关系式”有相似之处。

不过要注意：$F=kx$ 是固体弹簧中力与**变形量**的关系；普通牛顿流体的黏性应力主要与**变形速率**有关，不能把二者完全等同。

#### 二、流体中，本构方程联系了什么？

我们先看最简单的情形：两块平行板之间有一层流体，下板不动，上板向右移动。

```text
上板  →→→→→  速度 U
──────────────────
流体     →→→
         →→
         →
──────────────────
下板  静止
          间距 h
```

设板沿 $x$ 方向运动，$y$ 方向垂直于板。流体各层速度不同，上层较快、下层较慢，因此有**速度梯度** $\partial u/\partial y$。相邻流体层之间会产生切向作用，对应剪应力 $\tau_{xy}$。

对于简单剪切的牛顿流体：

$$\tau_{xy}=\mu\frac{\partial u}{\partial y}$$

其中：

- $\tau_{xy}$：这次剪切运动对应的黏性剪应力；
- $\mu$：动力黏度，反映流体抵抗剪切变形速率的能力；
- $\partial u/\partial y$：速度随垂直方向的变化率，此处也就是剪切速率。

如果在稳态、充分发展、无沿程压力梯度、两板无滑移等条件下，速度沿间隙线性变化，那么 $\partial u/\partial y=U/h$，于是：

$$\tau_{xy}=\mu\frac{U}{h}$$

例如 $U=1\,\mathrm{m/s}$、$h=0.01\,\mathrm m$、$\mu=0.001\,\mathrm{Pa\cdot s}$，则剪切速率为 $100\,\mathrm{s^{-1}}$，剪应力的**大小**为 $0.1\,\mathrm{Pa}$。具体受力方向要看你取的是哪一层、哪个面，不能只由大小判断。

这就是一个最直观的流体本构方程：**运动造成的剪切速率 → 黏性应力**，中间由黏度连接。

#### 三、推广到三维：为什么会出现张量？

上面的例子只有一个主要的剪切方向。但一般流动中，一个流体微团可能同时被拉伸、压缩、剪切，也可能旋转；各方向上都有对应的应力分量。一个数无法描述全部情况，所以要用**应力张量**和**变形速率张量**。

在直角坐标系中，变形速率张量定义为：

$$D_{ij}=\frac12\left(\frac{\partial u_i}{\partial x_j}+\frac{\partial u_j}{\partial x_i}\right)$$

这里 $u_i$ 是速度分量，$x_j$ 是坐标。$D_{ij}$ 取速度梯度的对称部分，描述流体微团的局部变形速率。速度梯度的反对称部分对应局部刚体式旋转；单纯刚体旋转不会使微团变形，因此普通牛顿流体的黏性本构关系不把它当作黏性变形来产生应力。

对于各向同性牛顿流体，一个常用写法是：

$$\sigma_{ij}=-p\delta_{ij}+2\mu D_{ij}+\lambda(\nabla\!\cdot\mathbf u)\delta_{ij}$$

你先不用急着背，把它拆成三部分看：

1. $\sigma_{ij}$：总应力张量的分量。
2. $-p\delta_{ij}$：压力产生的各向同性正应力。这里以**拉应力为正**，所以压力项带负号；$\delta_{ij}$ 是单位张量的分量。
3. 后面两项是黏性应力：$\mu$ 和 $\lambda$ 是黏性系数，描述应力对变形速率的响应。

若流动满足 $\nabla\!\cdot\mathbf u=0$，则上式简化为：

$$\sigma_{ij}=-p\delta_{ij}+2\mu D_{ij}$$

在前面的简单剪切中，$D_{xy}=\tfrac12\partial u/\partial y$，所以 $2\mu D_{xy}=\mu\partial u/\partial y$，正好回到我们熟悉的公式。**一维公式不是另一个独立规律，而是三维本构关系在特定运动下的结果。**

> 不同教材对应力张量下标顺序、压力和体积黏度系数的定义可能不同。看老师课件时，应先核对符号定义，不能只比较公式长得像不像。

#### 四、它怎么进入流体力学基本方程组？

动量守恒的结构可以写成：

$$\rho\frac{D\mathbf u}{Dt}=\nabla\!\cdot\boldsymbol\sigma+\rho\mathbf f$$

意思是：**单位体积流体的质量 × 加速度 = 应力产生的表面力密度 + 体力密度**。其中 $\mathbf f$ 是单位质量体力，如重力加速度。

但此时右边还有未知的应力 $\boldsymbol\sigma$。如果不知道应力与流动之间的关系，就无法只通过速度、压力等求解流动。所以我们把牛顿流体本构方程代入动量方程。

在**不可压缩、黏度为常数**等条件下，就得到常见的 Navier–Stokes 动量方程：

$$\rho\left(\frac{\partial\mathbf u}{\partial t}+\mathbf u\cdot\nabla\mathbf u\right)=-\nabla p+\mu\nabla^2\mathbf u+\rho\mathbf f$$

因此你可以这样记：

**动量守恒 + 牛顿流体本构关系 + 相应假设 → 常见形式的 N–S 方程。**

本构关系不止上面这个应力关系：完整问题中还可能需要热传导关系、状态方程等，具体取决于研究对象和方程组。再结合连续性方程、初始条件和边界条件，才能构成可求解的问题。

#### 五、最后用一句话抓住本质

**守恒方程告诉你“必须满足什么规律”，本构方程告诉你“这种材料会怎样响应”。**

对普通牛顿流体来说，关键响应是：**黏性应力与局部变形速率线性相关**。老师说它难，通常是因为这里同时涉及应力、速度梯度、张量分解和材料假设；先把两平板剪切这个例子弄懂，再看三维张量式，会容易很多。

> **本条符号约定补充**：本条采用 $t_i=\sigma_{ij}n_j$，即 $\sigma_{ij}$ 的第一个下标 $i$ 表示力的方向、第二个下标 $j$ 表示作用面法向；因此 $\tau_{xy}$ 表示法向为 $y$ 的面上沿 $x$ 的黏性剪应力。张量散度在本条取 $(\nabla\cdot\boldsymbol\sigma)_i=\partial\sigma_{ij}/\partial x_j$。本文件早先条目可能采用相反的下标约定，阅读时应对应转置，不要混用。这里的 $D_{ij}$ 与前文的变形速率 $\varepsilon_{ij}$ 表示同一物理量；黏性应力也可包含法向分量，并不只指剪应力。

---


## 6. 相似理论与量纲分析

*（待记录问答）*

---

## 7. 管中流动

*（待记录问答）*

---

## 8. 边界层理论

*（待记录问答）*

---

## 9. 绕流与阻力

*（待记录问答）*，
