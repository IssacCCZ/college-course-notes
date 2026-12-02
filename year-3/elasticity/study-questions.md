# 弹性力学 · 学习问答记录

> 本文件用于记录我在学习《弹性力学》过程中提出的问题，以及对应的解答。
> 每个问题按「问题 → 解答 → 例子」的结构整理，方便复习和检索。

---

## 目录

- [使用说明](#使用说明)
- [常用符号约定](#常用符号约定)
- [问答记录](#问答记录)
- [常用公式速查](#常用公式速查)

---

## 使用说明

1. 每次有问题时，在「问答记录」区域按时间顺序新增一节。
2. 每节统一用下面的模板：

```markdown
### [日期] 问题标题

**问题：**
（描述你的疑问）

**解答：**
（解答内容，含公式推导、物理意义）

**例子：**
（用一个具体例子帮助理解）
```

3. 公式用 LaTeX 语法书写（`$...$` 行内、`$$...$$` 独立成行），在 Typora、VS Code（装 Markdown Math 插件）、GitHub 等地方都能渲染。
4. 反复用到的结论，随手补到文末「常用公式速查」里。

---

## 常用符号约定

| 符号 | 含义 |
|------|------|
| $\sigma_x, \sigma_y, \sigma_z$ | 正应力（下标为作用面方向） |
| $\tau_{xy}, \tau_{yz}, \tau_{zx}$ | 剪应力（第一个下标=作用面，第二个下标=方向） |
| $\varepsilon_x, \varepsilon_y, \varepsilon_z$ | 正应变（线应变） |
| $\gamma_{xy}, \gamma_{yz}, \gamma_{zx}$ | 剪应变（工程剪应变） |
| $u, v, w$ | 沿 $x, y, z$ 方向的位移分量 |
| $E$ | 弹性模量（杨氏模量） |
| $\mu$（或 $\nu$） | 泊松比 |
| $G$ | 剪切模量 |
| $\sigma_1, \sigma_2, \sigma_3$ | 主应力 |
| $\phi$ | 应力函数（Airy 应力函数） |

---

## 问答记录

### 2026-10-05 示例：平面应力问题与平面应变问题有什么区别？

**问题：**
教材里经常提到「平面应力问题」和「平面应变问题」，它们到底有什么区别？什么时候该用哪一个？

**解答：**
两者都是把三维弹性问题简化为二维问题，但简化掉的那个方向分量不同：

- **平面应力问题**：厚度方向（通常取 $z$）的正应力为零，即
  $$\sigma_z = 0,\quad \tau_{xz} = \tau_{yz} = 0$$
  典型情况是**很薄的板**，只在板平面内受力。因为上下表面自由，$z$ 方向应力释放掉了。此时 $z$ 方向的应变 $\varepsilon_z \neq 0$（由泊松效应产生）。

- **平面应变问题**：厚度方向的正应变为零，即
  $$\varepsilon_z = 0,\quad \gamma_{xz} = \gamma_{yz} = 0$$
  典型情况是**很长的柱体**（如水坝、挡土墙、隧道、长圆柱），横截面受力沿长度方向不变，两端受约束，$z$ 方向不能自由变形。此时 $z$ 方向的应力 $\sigma_z \neq 0$。

> 记忆口诀：**「薄板平面应力，长柱平面应变」**。

**例子：**
一块很薄的钢板（厚度 $t$ 远小于长宽）在板面内受均匀拉力，这是平面应力问题；
一座很长的重力坝，取垂直于坝轴线的一个截面分析，这是平面应变问题。

---

### 2026-10-05 张量：表示与计算

**问题：**
什么是张量？在弹性力学里张量如何表示、如何进行计算？

**解答：**

**（1）为什么要学张量？**
物理规律不应取决于坐标系的选取。一点的应力用一个数（标量）描述不完，用一个矢量（3 个分量）也描述不完，需要 **9 个分量**才能完整描述。张量就是描述「与方向有关、且满足坐标变换规律」的量的工具。核心特征：换坐标系后分量按固定规律变换，但物理量本身不变。

**（2）张量的阶**
按分量个数 $3^n$ 分阶：

| 阶 | 名称 | 分量个数 | 例子 |
|----|------|---------|------|
| 0 | 标量 | $3^0=1$ | 温度 $T$、密度 $\rho$ |
| 1 | 矢量 | $3^1=3$ | 位移 $u_i$、力 $F_i$ |
| 2 | 二阶张量 | $3^2=9$ | 应力 $\sigma_{ij}$、应变 $\varepsilon_{ij}$ |

**（3）指标记法 + 爱因斯坦求和约定**

- 把 $x,y,z$ 改写成 $x_1,x_2,x_3$，矢量写成 $u_i$（$i=1,2,3$）。
- **求和约定**：同一项里下标重复出现两次（哑标）就默认从 1 到 3 求和，省略 Σ：
  $$a_i b_i = a_1b_1+a_2b_2+a_3b_3,\qquad a_{ii}=a_{11}+a_{22}+a_{33}$$
- **哑标**（重复出现）可换字母；**自由标**（只出现一次）代表一个方程，一项里自由标必须一致。
- ⚠️ 同一项里下标最多重复两次。

**（4）两个重要符号**

克罗内克符号（单位矩阵）：
$$\delta_{ij}=\begin{cases}1 & i=j\\0 & i\neq j\end{cases},\qquad \delta_{ii}=3,\qquad \delta_{ij}a_j=a_i\ (\text{换标})$$

置换符号（用于叉积、行列式）：
$$\varepsilon_{ijk}=\begin{cases}+1 & \text{偶排列}\\ -1 & \text{奇排列}\\ 0 & \text{有下标重复}\end{cases},\qquad (\vec a\times\vec b)_i=\varepsilon_{ijk}a_jb_k$$

**（5）二阶张量的表示**

$$\sigma_{ij}=\begin{bmatrix}\sigma_{11}&\sigma_{12}&\sigma_{13}\\\sigma_{21}&\sigma_{22}&\sigma_{23}\\\sigma_{31}&\sigma_{32}&\sigma_{33}\end{bmatrix}$$

对角线是正应力，非对角线是剪应力。由剪应力互等定理，$\sigma_{ij}=\sigma_{ji}$（对称张量），9 个分量只有 6 个独立。

**（6）张量的运算**

| 运算 | 指标形式 | 阶数变化 |
|------|---------|---------|
| 加减 | $A_{ij}\pm B_{ij}$ | 同阶 |
| 数乘 | $k\,A_{ij}$ | 不变 |
| 并积 | $A_{ij}B_{kl}=C_{ijkl}$ | $2+2=4$ |
| 点积 | $C_{ij}=A_{ik}B_{kj}$ | $2+2-2=2$ |
| 双点积 | $A_{ij}B_{ij}$ | 得到标量 |

点积即矩阵乘法；双点积 $\sigma:\varepsilon=\sigma_{ij}\varepsilon_{ij}$ 是应变能密度里最常见的运算。

**（7）坐标变换 —— 张量的本质定义**

方向余弦 $a_{ij}=\cos(x'_i,x_j)$，$x'_i=a_{ij}x_j$。变换规律：

$$\text{标量：}\ T'=T,\qquad \text{矢量：}\ u'_i=a_{ij}u_j,\qquad \text{二阶张量：}\ \sigma'_{ij}=a_{ik}a_{jl}\sigma_{kl}$$

> **判断标准**：凡是按「变换一次乘一个 $a$」变化的是一阶张量，「变换两次乘两个 $a$」是二阶张量。不是「长得像矩阵就是张量」，而是「满足变换规律才是张量」。

**（8）不变量**

主应力由 $\left|\sigma_{ij}-\sigma\,\delta_{ij}\right|=0$ 求得。三个不变量：

$$I_1=\sigma_{ii},\qquad I_2=\frac12(\sigma_{ii}\sigma_{jj}-\sigma_{ij}\sigma_{ij}),\qquad I_3=\det(\sigma_{ij})$$

$I_1$ 是迹（平均应力的 3 倍），$I_3$ 是行列式（与体积变形能相关）。

**例子：求主应力**

某点应力张量（MPa）：
$$\sigma_{ij}=\begin{bmatrix}3 & 1 & 1\\1 & 0 & 2\\1 & 2 & 0\end{bmatrix}$$

特征方程 $\det(\sigma_{ij}-\sigma\delta_{ij})=0$：

$$\begin{vmatrix}3-\sigma & 1 & 1\\1 & -\sigma & 2\\1 & 2 & -\sigma\end{vmatrix}=0\;\Rightarrow\;\sigma^3-3\sigma^2-6\sigma+8=0$$

试根 $\sigma=1$：$1-3-6+8=0$，故 $(\sigma-1)$ 是因子：

$$(\sigma-1)(\sigma^2-2\sigma-8)=(\sigma-1)(\sigma-4)(\sigma+2)=0$$

结果：$\sigma_1=4,\ \sigma_2=1,\ \sigma_3=-2$（MPa）。

验证不变量：$I_1=3+0+0=3$，而 $4+1+(-2)=3$ ✓，不随坐标选择改变。

---

### 2026-10-05 应力张量里分量的「顺序」是约定的还是物理的？

**问题：**
描述一点应力状态时常用应力张量表示，张量里分量的排列顺序是约定俗成的，还是有特定物理含义？

**解答：**
分两层看：

- **下标本身的含义是物理确定的**，不是约定。$\sigma_{ij}$ 中第一个下标 $i$ = 作用面的外法线方向，第二个下标 $j$ = 应力分量的方向。即「$\sigma_{ij}$ = 法线沿 $i$ 的面上、沿 $j$ 方向的应力」。
- **3×3 里具体摆在哪一行哪一列是约定俗成的**，但一旦定下「行 = 面、列 = 方向」，每个位置就都有明确物理意义。

一点取三个互相垂直的微面（法线沿 $x_1,x_2,x_3$），每个面上 3 个分量，共 9 个：

```
            沿x1      沿x2      沿x3      ← 应力的方向（列 j）
法线沿x1  [ σ_11     σ_12     σ_13 ]    ← "1面"上的分量
法线沿x2  [ σ_21     σ_22     σ_23 ]    ← "2面"上的分量
法线沿x3  [ σ_31     σ_32     σ_33 ]    ← "3面"上的分量
```

- **对角线** $\sigma_{11},\sigma_{22},\sigma_{33}$ = 正应力（应力垂直于作用面）；**非对角线** = 剪应力（应力平行于作用面）。

更深一层：张量不是「9 个数装进方阵」，而是**线性变换**。任意斜面（法线 $\vec n$）上的应力由 **Cauchy 公式** $t_i=\sigma_{ij}n_j$ 确定——知道张量就能算过该点**任意方向平面**的应力。这就是它排成二阶张量（面 × 方向）的根本原因。

对称性 $\sigma_{ij}=\sigma_{ji}$（剪应力互等）由微元体力矩平衡导出，也是物理结果，所以 9 个分量只有 6 个独立。

真正「约定俗成」的部分：坐标轴方向怎么取、正负号规定（拉正压负）、行/列对应关系——这些改变不影响物理结果。

---

### 2026-10-05 $\sigma_1$ 就是 $\sigma_{11}$ 吗？

**问题：**
主应力记号 $\sigma_1$ 是不是就等于应力分量 $\sigma_{11}$？

**解答：**
**不是。** 两者是两套完全不同的记号：

| | $\sigma_{11}$（双下标） | $\sigma_1$（单下标） |
|---|---|---|
| 是什么 | 正应力分量 | 主应力（特征值） |
| 属于 | 某个选定坐标系 | 张量本身的性质 |
| 会变吗 | 坐标系一旋转就变 | 不随坐标变（不变量） |

只有**坐标轴恰好选在主方向上**（主轴坐标系）时，剪应力全为零，对角线分量才等于主应力：

$$\sigma_{11}=\sigma_1,\quad \sigma_{22}=\sigma_2,\quad \sigma_{33}=\sigma_3$$

即：$\sigma_{11}$ 是「当前坐标系里的正应力」，$\sigma_1$ 是「所有可能坐标系里正应力的极值」。

**例子：**
$\sigma_{ij}=\begin{bmatrix}3 & 1 & 1\\1 & 0 & 2\\1 & 2 & 0\end{bmatrix}$，其正应力分量 $\sigma_{11}=3$，而主应力 $\sigma_1=4$，两者不相等。

> ⚠️ 注意记号：有的入门教材用 $\sigma_1,\sigma_2,\sigma_3$ 表示三个方向的正应力分量（等价于 $\sigma_{xx}$ 等），那时 $\sigma_1$ 就等于 $\sigma_{11}$。但弹性力学标准记号里 $\sigma_1,\sigma_2,\sigma_3$ **专指主应力**，读题时要先确认约定。

---

### 2026-10-05 应力的正负号如何确定？

**问题：**
老师说「正面与坐标轴一致为正，负面与坐标反向为正」，这是什么意思？

**解答：**

**（1）先分清「正面」和「负面」**（看外法线方向）

- **正面**：外法线指向坐标轴**正**方向的面（右面、上面、前面）
- **负面**：外法线指向坐标轴**负**方向的面（左面、下面、后面）

**（2）正负号规则**

> 正面上的应力分量与坐标轴**同向**为正；负面上的应力分量与坐标轴**反向**为正。

**（3）为什么负面要「反过来」？—— 为了保证「正应力为正 = 拉伸」**

拉伸时：

```
  左面(负面,法线朝-x)          右面(正面,法线朝+x)
        ←──[ 微元 ]──→
      σₓ 朝 -x                σₓ 朝 +x
       → 正（拉）              → 正（拉）
```

- 右面（正面）：拉应力朝 $+x$，与坐标轴同向 → 正 ✓
- 左面（负面）：拉应力朝 $-x$，与坐标轴反向 → 也正 ✓

效果：**正 = 拉伸，负 = 压缩**，正负面统一，不会自相矛盾。

剪应力同理：如 $\tau_{xy}$ 在 $x$ 正面（右面）上沿 $+y$ 为正，在 $x$ 负面（左面）上沿 $-y$ 为正。

**（4）这套约定的好处**

「正 = 拉、负 = 压」物理含义清晰，且让 Cauchy 公式 $t_i=\sigma_{ij}n_j$ 和剪应力互等 $\sigma_{ij}=\sigma_{ji}$ 自然成立，张量形式最简洁。

**（5）⚠️ 与材料力学的区别**

材料力学剪应力正负号常按「使微元顺时针转」规定，与弹性力学**不是一套规则**。学弹性力学时统一用「正面正向、负面负向」，判断正负第一步永远是先看这个面是正面还是负面。

---

### 2026-10-05 体力、面力、应力分别是什么？应力就是面力吗？

**问题：**
弹性力学里的「体力」和「面力」都是什么意思？我们现在分析的应力，是不是就是面力？

**解答：**

**（1）体力（body force）** —— 作用在物体**内部每一个质点**上，与质量/体积成正比，非接触力。

- 单位：$\text{N/m}^3$（力/体积）
- 例子：重力（自重）、惯性力、电磁力
- 记号：$f_x, f_y, f_z$

**（2）面力（surface force / traction）** —— 作用在物体**外表面**上，接触力。

- 单位：$\text{N/m}^2$（Pa）
- 例子：水坝迎水面的水压、桥面荷载、摩擦力
- 记号：$\bar f_x, \bar f_y$（顶上加横杠表示「表面上的」）

**（3）应力（stress）** —— **内力集度**。假想切开物体，切面上「被扔掉那半」对「留下这半」的作用力是内力，内力除以面积（取极限）就是应力。是**待求的未知量**。

| | 体力 | 面力 | 应力 |
|---|---|---|---|
| 作用位置 | 内部每点 | 外表面 | 内部假想截面 |
| 性质 | 非接触力 | 接触力 | 内力集度 |
| 单位 | N/m³ | N/m²（Pa） | N/m²（Pa） |
| 已知/未知 | 已知 | 已知（边界条件） | **未知（要解）** |

**（4）应力就是面力吗？—— 不是，但本质相同、边界上重合**

- **本质相同**：面力和应力都是「单位面积上的力」，量纲都是 Pa。
- **区别在位置**：面力在外表面（已知外力）；应力在内部假想截面（待求内力）。
- **关键联系**：假想截面取到物体边界时，「内部应力」就变成「表面面力」。

> **应力是广义的、内部的面力；面力是物体表面处的应力。**

这正是**应力边界条件**的含义：

$$t_i = \sigma_{ij}\,n_j = \bar f_i \quad(\text{在边界 }S\text{ 上})$$

左边是边界处算出的应力矢量，右边是题目给的面力。**题目给的面力，就是用来「卡」住应力的边界条件。**

**（5）量纲小技巧**

体力比应力/面力多一个「长度」量纲（力/体积 vs 力/面积），所以平衡方程里体力项能和其他项相加：

$$\frac{\partial\sigma_x}{\partial x}+\frac{\partial\tau_{yx}}{\partial y}+f_x=0$$

前两项量纲为 $\dfrac{\text{力/面积}}{\text{长度}}=\dfrac{\text{力}}{\text{体积}}$，与 $f_x$（力/体积）一致 ✓。

---

### 2026-10-05 方向余弦 l、m、n 是什么？

**问题：**
弹性力学里的方向余弦 $l,m,n$ 这三个量分别表示什么？怎么用？

**解答：**

**（1）定义**：设方向 $\vec N$（通常取斜面外法线）与坐标轴夹角为 $(\vec N,x),(\vec N,y),(\vec N,z)$，则

$$l=\cos(\vec N,x),\qquad m=\cos(\vec N,y),\qquad n=\cos(\vec N,z)$$

**（2）几何意义**：$\vec N$ 取单位矢量时，$(l,m,n)$ 就是它沿三个坐标轴的分量 $\vec N=(l,m,n)$，且满足

$$\boxed{l^2+m^2+n^2=1}$$

所以 $l,m,n$ 只有两个独立。

**特例**：法线沿 $x$ 轴 → $(1,0,0)$；法线在 $xy$ 面内与 $x$ 轴成 $\theta$ → $(\cos\theta,\sin\theta,0)$。

**（3）核心用途 —— Cauchy 公式求斜面应力**

已知一点应力，求法线为 $(l,m,n)$ 的斜面上总应力 $\vec p$ 的分量：

$$p_x=\sigma_x l+\tau_{xy}m+\tau_{zx}n$$

$$p_y=\tau_{xy}l+\sigma_y m+\tau_{yz}n$$

$$p_z=\tau_{zx}l+\tau_{yz}m+\sigma_z n$$

（即 $t_i=\sigma_{ij}n_j$ 的展开，$n_j=(l,m,n)$。）

**（4）斜面上的正应力与剪应力**

正应力（投影到法线）：$\sigma_N=p_x l+p_y m+p_z n$

剪应力：$\tau_N=\sqrt{p_x^2+p_y^2+p_z^2-\sigma_N^2}$

**例子：**
某点应力（MPa）：$\sigma_x=3,\sigma_y=0,\sigma_z=0,\tau_{xy}=1,\tau_{zx}=1,\tau_{yz}=2$，求等倾方向 $l=m=n=\tfrac{1}{\sqrt3}$ 斜面上的应力。

① 总应力分量：$p_x=\tfrac{5}{\sqrt3}$，$p_y=\sqrt3$，$p_z=\sqrt3$

② 正应力：$\sigma_N=\tfrac{5}{3}+1+1=\tfrac{11}{3}\approx 3.67$ MPa

③ 剪应力：$\tau_N=\sqrt{\tfrac{43}{3}-\tfrac{121}{9}}=\tfrac{2\sqrt2}{3}\approx 0.94$ MPa

**（5）与指标记号的关系**：$n_1=l,\ n_2=m,\ n_3=n$，徐芝纶教材用 $l,m,n$，张量教材用 $n_i$，同一个式子。

---

### 2026-10-05 偏导 $\partial$ 和 $d$（全微分）有什么区别？何时可以互等？

**问题：**
计算时一会是 $\dfrac{\partial}{\partial x}$（偏导），一会是 $\dfrac{d}{dx}$，两者什么关联？什么情况下可以互等？

**解答：**

**（1）含义**

- **偏导 $\partial$**：多元函数固定其他变量、只对一个变量求导。如 $u=u(x,y,z)$，求 $\dfrac{\partial u}{\partial x}$ 时把 $y,z$ 当常数。
- **全微分 $d$**：一元函数的导数 $\dfrac{du}{dx}$；或多元函数的总变化量
  $$du=\frac{\partial u}{\partial x}dx+\frac{\partial u}{\partial y}dy+\frac{\partial u}{\partial z}dz$$

**（2）弹性力学为什么几乎都用 $\partial$**

应力、应变、位移都是坐标 $(x,y,z)$ 的多元函数。如 $\varepsilon_x=\dfrac{\partial u}{\partial x}$ 表示「固定 $y,z$，看 $u$ 沿 $x$ 的变化率」，必须用偏导。

**（3）何时可以互等（关键）**

**当函数实际只依赖一个自变量时**（其他变量不存在或固定），$\partial$ 与 $d$ 数值相同。

例：单向拉伸杆 $u=u(x)$，则 $\varepsilon_x=\dfrac{\partial u}{\partial x}=\dfrac{du}{dx}$。

具体函数：$u(x,y)=x^2+3xy$，$\dfrac{\partial u}{\partial x}=2x+3y$；若在一维线上（$y=c$ 常数），$\dfrac{du}{dx}=2x+3c$，两者数值一致。

**（4）判断表**

| 记号 | 用在 | 例子 |
|------|------|------|
| $\dfrac{\partial f}{\partial x}$ | 多元函数，固定其他变量 | $\varepsilon_x=\dfrac{\partial u}{\partial x}$ |
| $\dfrac{df}{dx}$ | 一元函数 | 一维杆 $\varepsilon_x=\dfrac{du}{dx}$ |
| $df$（全微分） | 多元函数总变化量 | $du=\dfrac{\partial u}{\partial x}dx+\cdots$ |

**实用判断**：问「这个量是否还依赖别的坐标？」——是 → 用 $\partial$；否（一维）→ 用 $d$，此时等价。弹性力学一般情形默认用 $\partial$ 最保险。

---

### 2026-10-05 张量坐标变换式 $\sigma_{i'j'}=\sigma_{ij}n_{i'i}n_{j'j}$ 怎么读？

**问题：**
$\sigma_{i'j'}=\sigma_{ij}\,n_{i'i}\,n_{j'j}$ 这个式子的符号表示不太清楚，请解释并举一反三。

**解答：**

**（1）逐符号解读**

| 符号 | 是什么 | 作用 |
|------|--------|------|
| $i', j'$ | 带撇指标 = 新坐标系 | 自由标，代表要求的新分量 |
| $i, j$ | 不带撇指标 = 旧坐标系 | 哑标（各出现两次），表示求和 |
| $n_{i'i}$ | 方向余弦 $\cos(x_{i'},x_i)$ | 新轴 $i'$ 与旧轴 $i$ 的夹角余弦 |

读法：新应力分量 = 旧应力分量 × 两个方向余弦，对 $i,j$ 求和。

**（2）带撇指标记法**：把「撇」加在指标上（$i'$ vs $i$），一眼分清新旧。方向余弦 $n$ 的**第一个下标带撇（新轴）、第二个下标不带撇（旧轴）**。

**（3）方向余弦矩阵**：每一行 = 一个新轴在旧坐标系里的三个方向余弦。它是正交矩阵，逆变换把求和指标换成带撇即可：$\sigma_{ij}=\sigma_{i'j'}n_{i'i}n_{j'j}$。

**（4）举一反三：不同阶张量乘几个 $n$**

| 阶 | 变换规律 |
|----|---------|
| 0（标量） | $T'=T$（不变） |
| 1（矢量） | $u_{i'}=n_{i'i}u_i$ |
| 2（二阶张量） | $\sigma_{i'j'}=\sigma_{ij}n_{i'i}n_{j'j}$ |
| n 阶 | 乘 n 个 $n$ |

**规律：几阶张量，就乘几个方向余弦 $n$。**

**（5）完整数值例子**

新坐标系绕 $x_3$ 逆时针转 $\theta=30°$（$\cos\theta\approx0.866,\ \sin\theta=0.5$）：

$$[n]=\begin{bmatrix}0.866 & 0.5\\-0.5 & 0.866\end{bmatrix}$$

旧应力（MPa）：$\sigma_{11}=100,\ \sigma_{22}=0,\ \sigma_{12}=\sigma_{21}=50$。

$$\sigma_{1'1'}=\sigma_{ij}n_{1'i}n_{1'j}=100(0.866)^2+50(0.866)(0.5)+50(0.5)(0.866)+0\approx 118.3\ \text{MPa}$$

$$\sigma_{2'2'}\approx -18.3\ \text{MPa},\qquad \sigma_{1'2'}\approx -18.3\ \text{MPa}$$

**（6）验算**：迹不变 $\sigma_{1'1'}+\sigma_{2'2'}=100=\sigma_{11}+\sigma_{22}$ ✓（检查坐标变换算没算错的最常用手段）。

---

### 2026-10-05 位移分量与应变分量是什么？两者关系是什么？

**问题：**
应变状态理论里，位移分量和应变分量分别是什么？两者的关系是什么？

**解答：**

**（1）位移分量**：物体受力变形，质点从 $P(x,y,z)$ 移到 $P'$，移动量在坐标轴上的投影：
$u=u(x,y,z)$（沿 $x$）、$v=v(x,y,z)$（沿 $y$）、$w=w(x,y,z)$（沿 $z$）。位移是矢量，有 3 个分量。

**（2）应变分量**：描述「变形」（形状尺寸改变）的量，有 6 个分量：

| 类型 | 分量 | 物理意义 |
|------|------|---------|
| 正应变（线应变） | $\varepsilon_x,\varepsilon_y,\varepsilon_z$ | 沿坐标轴的伸长/缩短 |
| 剪应变（角应变） | $\gamma_{xy},\gamma_{yz},\gamma_{zx}$ | 原本垂直两线间直角的改变量 |

**（3）两者的关系 —— 几何方程（核心）**

正应变 = 同向位移梯度：
$$\varepsilon_x=\frac{\partial u}{\partial x},\quad \varepsilon_y=\frac{\partial v}{\partial y},\quad \varepsilon_z=\frac{\partial w}{\partial z}$$

剪应变 = 两个交叉偏导之和：
$$\gamma_{xy}=\frac{\partial u}{\partial y}+\frac{\partial v}{\partial x},\quad \gamma_{yz}=\frac{\partial v}{\partial z}+\frac{\partial w}{\partial y},\quad \gamma_{zx}=\frac{\partial w}{\partial x}+\frac{\partial u}{\partial z}$$

**（4）几何直观**

- 正应变：微线段 $dx$ 两端点位移差 $du=\dfrac{\partial u}{\partial x}dx$，相对伸长 $\varepsilon_x=\dfrac{du}{dx}=\dfrac{\partial u}{\partial x}$。
- 剪应变：水平线转角 $\alpha\approx\dfrac{\partial v}{\partial x}$，竖直线转角 $\beta\approx\dfrac{\partial u}{\partial y}$，直角减小量 $\gamma_{xy}=\alpha+\beta$，所以是两个偏导之和。

**（5）位移 ≠ 变形**

位移包含**刚体位移**（平动+转动），不产生应变。例：$u=u_0,\ v=v_0$（整体平动）时所有应变 = 0。应变只取决于位移的**空间变化率（梯度）**。

**例子：**

- 均匀拉伸：$u=kx,\ v=0,\ w=0$ → $\varepsilon_x=k$，其余为 0。
- 纯剪切：$u=ky,\ v=0$ → $\gamma_{xy}=k$，正应变为 0（矩形变平行四边形）。

---

### 2026-10-05 正应变与切应变的区别

**问题：**
正应变和切应变有什么区别？

**解答：**

**（1）定义**

- **正应变（线应变）$\varepsilon$**：某方向线段长度的相对变化 $\varepsilon_x=\dfrac{\Delta L}{L}$。拉长为正、压短为负。
- **切应变（剪应变/角应变）$\gamma$**：原本互相垂直的两条线段之间直角的变化量（弧度）。

**（2）几何图像**

正应变——只变长度、直角不变、仍是矩形；切应变——只变角度、矩形变平行四边形。

**（3）公式**

$$\varepsilon_x=\frac{\partial u}{\partial x}\ (\text{一个偏导}),\qquad \gamma_{xy}=\frac{\partial u}{\partial y}+\frac{\partial v}{\partial x}\ (\text{两个偏导之和})$$

**（4）关键区别**

| | 正应变 $\varepsilon$ | 切应变 $\gamma$ |
|---|---|---|
| 描述 | 长度的相对变化 | 直角的变化 |
| 几何效果 | 尺寸变（仍矩形） | 形状变（矩形→平行四边形） |
| 改变什么 | 改变体积 | 纯剪切不改变体积 |
| 公式 | 一个偏导 | 两个偏导之和 |

**（5）⚠️ 进阶：差 2 倍的关系**

张量剪应变 $\varepsilon_{xy}=\dfrac{\gamma_{xy}}{2}=\dfrac12\left(\dfrac{\partial u}{\partial y}+\dfrac{\partial v}{\partial x}\right)$。

几何方程里的 $\gamma_{xy}$ 是「工程剪应变」，直接等于直角变化量；张量应变 $\varepsilon_{ij}$ 为了让 6 个分量组成满足坐标变换规律的对称张量，把剪应变除以了 2。读题时先确认用的是哪个。

**（6）生活化例子**

拉橡皮筋 = 正应变（变长）；横向推一叠纸/一本书 = 切应变（矩形错成平行四边形，每张纸长度不变）。

---

### 2026-10-05 线应变与切应变的量纲区别

**问题：**
线应变和切应变的量纲有什么区别？

**解答：**

**（1）结论：量纲相同，都是无量纲（1）**

- 线应变 $\varepsilon_x=\dfrac{\Delta L}{L}=\dfrac{[L]}{[L]}=1$（无量纲）
- 切应变 $\gamma$ 单位是弧度，而弧度 = 弧长/半径 = $\dfrac{[L]}{[L]}=1$，所以**弧度本身无量纲**，切应变也无量纲。

**（2）区别只在「单位习惯」**

| | 线应变 $\varepsilon$ | 切应变 $\gamma$ |
|---|---|---|
| 量纲 | 无量纲 | 无量纲 |
| 本质 | 长度/长度 | 弧长/半径（弧度） |
| 常用单位 | 无、$\mu\varepsilon$（$10^{-6}$）、% | rad |

**（3）无量纲 ≠ 无物理意义**

$\varepsilon=0.001$ 表示长度伸长 0.1%；$\gamma=0.001\ \text{rad}$ 表示直角改变约 0.057°。数值可相同，一个比长度、一个比角度。

**（4）为什么量纲一致很重要**

正因两者都无量纲，胡克定律两边量纲才能对上：$\varepsilon_x=\dfrac{1}{E}\sigma_x$，右边 $[Pa]/[Pa]=1$ = 左边 ✓。

---

### 2026-10-05 相对位移张量与转动分量

**问题：**
相对位移张量和转动分量是什么？怎么理解？

**解答：**

**（1）相对位移张量**：相邻两点 $A,B$（相距 $\mathrm{d}x_i$）的位移差 $\mathrm{d}u_i=\dfrac{\partial u_i}{\partial x_j}\mathrm{d}x_j$，位移梯度 $\dfrac{\partial u_i}{\partial x_j}$ 就是相对位移张量，同时含「变形」和「转动」两种信息。

**（2）分解为对称 + 反对称**

$$\frac{\partial u_i}{\partial x_j}=\varepsilon_{ij}+\omega_{ij}$$

- 对称部分（应变张量，纯变形）：$\varepsilon_{ij}=\dfrac12\left(\dfrac{\partial u_i}{\partial x_j}+\dfrac{\partial u_j}{\partial x_i}\right)$
- 反对称部分（转动张量，刚体转动）：$\omega_{ij}=\dfrac12\left(\dfrac{\partial u_i}{\partial x_j}-\dfrac{\partial u_j}{\partial x_i}\right)$

二维矩阵：

$$\begin{bmatrix}\frac{\partial u}{\partial x} & \frac{\partial u}{\partial y}\\\frac{\partial v}{\partial x} & \frac{\partial v}{\partial y}\end{bmatrix}=\begin{bmatrix}\varepsilon_x & \varepsilon_{xy}\\\varepsilon_{xy} & \varepsilon_y\end{bmatrix}+\begin{bmatrix}0 & \omega_{xy}\\-\omega_{xy} & 0\end{bmatrix}$$

其中 $\varepsilon_{xy}=\dfrac12\left(\dfrac{\partial u}{\partial y}+\dfrac{\partial v}{\partial x}\right)$，$\omega_{xy}=\dfrac12\left(\dfrac{\partial u}{\partial y}-\dfrac{\partial v}{\partial x}\right)$。

**（3）物理意义**

| 部分 | 对称性 | 意义 | 独立分量 |
|------|--------|------|---------|
| 应变张量 $\varepsilon_{ij}$ | 对称 | 纯变形 | 6 |
| 转动张量 $\omega_{ij}$ | 反对称 | 刚体转动 | 3 |

**（4）转动分量（转动矢量）**：反对称张量的 3 个独立分量对应绕三轴的转动角：

$$\omega_3=\frac12\left(\frac{\partial v}{\partial x}-\frac{\partial u}{\partial y}\right),\quad \omega_2=\frac12\left(\frac{\partial u}{\partial z}-\frac{\partial w}{\partial x}\right),\quad \omega_1=\frac12\left(\frac{\partial w}{\partial y}-\frac{\partial v}{\partial z}\right)$$

**（5）例子**

- 纯刚体转动 $u=-\theta y,\ v=\theta x$：应变全为 0，$\omega_3=\theta$（在转、不变形）。
- 纯剪切 $u=ky,\ v=kx$：$\gamma_{xy}=2k$，$\omega_3=0$（有变形、无转动）。

**（6）为什么重要**：应变只取位移梯度的**对称部分**，因为反对称部分（转动）对应刚体转动、不产生变形。这也是张量剪应变取对称平均、转动分量取差一半的根本原因。

---

### 2026-10-05 为什么要把相对位移张量分解为对称（变形）和反对称（转动）？

**问题：**
为什么要把相对位移张量分解为两个张量？为什么分解后的两部分分别对应「纯变形」和「刚体转动」？

**解答：**

**（1）动机**：相对位移张量（位移梯度）混着两种信息——真正的变形（形状尺寸改变）和刚体转动（整体旋转、形状尺寸不变）。应变必须只反映变形，不能把刚体转动掺进来，所以要拆开提取纯变形。

**（2）数学事实**：任意二阶张量都能唯一分解为对称 + 反对称：
$$A=\frac{A+A^T}{2}+\frac{A-A^T}{2}$$

**（3）为什么反对称 = 刚体转动（两个证据）**

证据 1：纯刚体转动 $u=-\theta y,\ v=\theta x$ 的位移梯度
$$\begin{bmatrix}0 & -\theta\\ \theta & 0\end{bmatrix}$$
转置等于负本身，正是**反对称**的。纯转动 → 反对称矩阵。

证据 2：反对称张量作用在 $\mathbf r$ 上等价于转动矢量叉乘：
$$\begin{bmatrix}0 & -\omega_3 & \omega_2\\ \omega_3 & 0 & -\omega_1\\ -\omega_2 & \omega_1 & 0\end{bmatrix}\mathbf r=\vec\omega\times\mathbf r$$
而叉乘就是旋转的数学表达。

**（4）为什么对称 = 纯变形（两条线的几何直观）**

两条垂直线分别转角 $\alpha_x=\dfrac{\partial v}{\partial x}$（水平）、$\alpha_y=\dfrac{\partial u}{\partial y}$（竖直）：

| 组合 | 数学 | 几何意义 |
|------|------|---------|
| 和 $\alpha_x+\alpha_y$ | 对称部分 | 相对转动 → 直角改变 → 变形 |
| 差 $\alpha_x-\alpha_y$ | 反对称部分 | 共同转动 → 整体旋转 → 刚体转动 |

验证：刚体转动时 $\alpha_x=\theta,\ \alpha_y=-\theta$（反向），直角变化 $=0$、转动 $=2\theta$；纯剪切时 $\alpha_x=\alpha_y=k$（同向），直角变化 $=2k$、转动 $=0$。

**一句话**：两条线「相对转」是变形（对称），「一起转」是刚体转动（反对称）。

---

### 2026-10-05 转轴时应变变换用到的「方向导数公式」

**问题：**
学习转轴时应变分量的变换时，方向导数公式是什么？怎么用它？

**解答：**

**（1）方向导数公式**：标量场 $\varphi$ 沿方向 $\vec s$（单位矢量，方向余弦 $l,m,n$）的变化率：

$$\frac{\partial\varphi}{\partial s}=\frac{\partial\varphi}{\partial x}l+\frac{\partial\varphi}{\partial y}m+\frac{\partial\varphi}{\partial z}n=\nabla\varphi\cdot\hat s$$

几何意义：方向导数 = 梯度在该方向的投影；沿梯度方向取最大，垂直梯度时为 0。

**（2）在转轴问题中的作用**：新坐标轴 $x'$ 本身是一个「方向」（方向余弦 $l_1,m_1,n_1$），所以对新坐标求偏导 = 沿 $x'$ 求方向导数：

$$\frac{\partial\varphi}{\partial x'}=\frac{\partial\varphi}{\partial x}l_1+\frac{\partial\varphi}{\partial y}m_1+\frac{\partial\varphi}{\partial z}n_1$$

它把「新坐标偏导」翻译成「旧坐标偏导 + 方向余弦」。

**（3）用它推导平面应变变换（转轴 $\theta$）**

新位移投影 $u'=u\cos\theta+v\sin\theta$，$\varepsilon_{x'}=\dfrac{\partial u'}{\partial x'}$ 用方向导数展开：

$$\varepsilon_{x'}=\varepsilon_x\cos^2\theta+\varepsilon_y\sin^2\theta+\gamma_{xy}\sin\theta\cos\theta$$

**（4）数值例子**

$\varepsilon_x=500\mu\varepsilon,\ \varepsilon_y=300\mu\varepsilon,\ \gamma_{xy}=200\mu\varepsilon$，转轴 $30°$：

$$\varepsilon_{x'}=500(0.75)+300(0.25)+200(0.866)(0.5)\approx 536.6\mu\varepsilon$$

**（5）结论**：方向导数公式把「新坐标偏导」翻译成「旧坐标偏导」，从而推出应变变换。应变变换与应力变换是同一套（二阶张量变换 $\varepsilon_{i'j'}=\varepsilon_{ij}n_{i'i}n_{j'j}$）。

---

### 2026-10-05 多元函数的泰勒展开

**问题：**
多元函数的泰勒展开是什么？在弹性力学里怎么用？

**解答：**

**（1）一元复习**：$f(x+\Delta x)=f(x)+f'(x)\Delta x+\dfrac{f''(x)}{2!}\Delta x^2+\cdots$

**（2）多元一阶展开 = 全微分（最常用）**

$$f(x+\mathrm{d}x,y+\mathrm{d}y)=f(x,y)+\frac{\partial f}{\partial x}\mathrm{d}x+\frac{\partial f}{\partial y}\mathrm{d}y+\text{高阶}$$

向量形式：$f(\mathbf r+\mathrm{d}\mathbf r)=f(\mathbf r)+\nabla f\cdot\mathrm{d}\mathbf r$

**（3）二阶展开**：$f+\nabla f\cdot\mathrm{d}\mathbf r+\dfrac12\mathrm{d}\mathbf r^T H\,\mathrm{d}\mathbf r$，$H$ 为 Hessian 矩阵。

**（4）弹性力学为什么只用一阶**：小变形假设下 $\mathrm{d}x,\mathrm{d}y$ 是小量，二阶项可忽略，只保留一阶。

**（5）关键应用**：平衡方程推导里，微元体右面（$x+\mathrm{d}x$）应力 $\sigma_x(x+\mathrm{d}x)=\sigma_x(x)+\dfrac{\partial\sigma_x}{\partial x}\mathrm{d}x$，就是应力的一阶泰勒展开。

**（6）例子**

- 数学：$f(x,y)=x^2+xy$ 在 $(1,2)$ 处一阶展开 $f\approx 3+4\mathrm{d}x+1\cdot\mathrm{d}y$。
- 弹性力学：$\sigma_x=100$ MPa、$\dfrac{\partial\sigma_x}{\partial x}=50$ MPa/m，前进 $0.01$ m 后 $\sigma_x\approx 100+50\times0.01=100.5$ MPa。

---

### 2026-10-05 广义胡克定律的张量形式 $\sigma_{ij}=C_{ijkl}\varepsilon_{kl}$ 和四阶张量

**问题：**
$\sigma_{ij}=C_{ijkl}\varepsilon_{kl}$ 是什么意思？四阶张量 $C_{ijkl}$ 是什么？

**解答：**

**（1）式子的意思**：广义胡克定律的张量形式——每个应力分量是各应变分量的线性组合。$k,l$ 是哑标求和，$\sigma_{11}=C_{11kl}\varepsilon_{kl}$ 展开为 9 项。

**（2）为什么是四阶**：线性变换的系数阶数 = 输入阶数 + 输出阶数。应变 2 阶 + 应力 2 阶 = 系数 4 阶。

| 变换 | 表示 | 系数阶数 |
|------|------|---------|
| 标量→标量 | $y=ax$ | 0 |
| 矢量→矢量 | $v_i=A_{ij}u_j$ | 2（矩阵） |
| 二阶张量→二阶张量 | $\sigma_{ij}=C_{ijkl}\varepsilon_{kl}$ | 4 |

$C_{ijkl}$ 本质是把二阶应变线性映射到二阶应力的「系数表」（矩阵的矩阵）。

**（3）分量个数与对称性**：四阶张量三维空间有 $3^4=81$ 分量。对称性削减：应力对称 $C_{ijkl}=C_{jikl}$、应变对称 $C_{ijkl}=C_{ijlk}$、应变能 $C_{ijkl}=C_{klij}$ → $81\to21$。各向同性材料只剩 2 个（拉梅常数 $\lambda,\mu$）：

$$C_{ijkl}=\lambda\delta_{ij}\delta_{kl}+\mu(\delta_{ik}\delta_{jl}+\delta_{il}\delta_{jk})$$

代入得广义胡克定律标准形式：

$$\sigma_{ij}=\lambda\varepsilon_{kk}\delta_{ij}+2\mu\varepsilon_{ij}$$

**（4）与工程记号对照**：$\sigma_{11}=\lambda\theta+2\mu\varepsilon_{11}$（即 $\sigma_x=\lambda\theta+2\mu\varepsilon_x$）；$\sigma_{12}=2\mu\varepsilon_{12}=\mu\gamma_{xy}$（即 $\tau_{xy}=G\gamma_{xy}$）。

**（5）数值例子**：$\lambda=120$ GPa、$\mu=80$ GPa，$\varepsilon_{11}=0.001,\ \varepsilon_{22}=0.0005,\ \varepsilon_{33}=0,\ \varepsilon_{12}=0.0002$，$\theta=0.0015$：

$\sigma_{11}=120(0.0015)+2(80)(0.001)=340$ MPa；$\sigma_{12}=2(80)(0.0002)=32$ MPa。

---

### 2026-10-05 高斯积分公式（奥高公式 / 散度定理）

**问题：**
高斯积分公式是什么？在弹性力学里怎么用？

**解答：**

**（1）高斯公式（散度定理）**：把体积分和面积分互相转换：

$$\iiint_V\nabla\cdot\mathbf F\,\mathrm{d}V=\oiint_S\mathbf F\cdot\mathbf n\,\mathrm{d}S$$

指标记号：$\displaystyle\int_V F_{i,i}\,\mathrm{d}V=\int_S F_i n_i\,\mathrm{d}S$

**（2）物理含义**：「体积内部产生的总量 = 通过表面流出的总量」。散度的体积分 = 源的总产生量，通量的面积分 = 表面总流出量。

**散度的逐点定义**（本质）：

$$\nabla\cdot\mathbf F=\lim_{\Delta V\to 0}\frac{1}{\Delta V}\oint_{\partial(\Delta V)}\mathbf F\cdot\mathbf n\,\mathrm{d}S$$

即散度 = 单位体积的"净源强度"（正=源，负=汇）。

**为什么成立（微元求和）**：把 $V$ 切成无数小立方体，每个小体上 $(\nabla\cdot\mathbf F)\Delta V\approx\oint_{\text{小面}}\mathbf F\cdot\mathbf n\,\mathrm{d}S$；全部相加时，相邻小体的公共面通量等大反向**互相抵消**，只剩最外表面 $S$ 的通量——这就是高斯公式。

**高维推广**：一维牛顿-莱布尼茨 $\int_a^b f'\mathrm{d}x=f(b)-f(a)$ → 二维格林公式 → 三维高斯公式，统一思想是「区域内变化率积分 = 边界上的值」。

**（3）推广到张量**（平衡方程用）：$\displaystyle\int_V\frac{\partial\sigma_{ij}}{\partial x_j}\mathrm{d}V=\int_S\sigma_{ij}n_j\,\mathrm{d}S$

**（4）应用：积分形式平衡方程**

对 $\dfrac{\partial\sigma_{ij}}{\partial x_j}+f_i=0$ 体积分，用高斯公式 + Cauchy 公式 $\sigma_{ij}n_j=t_i$：

$$\int_S t_i\,\mathrm{d}S+\int_V f_i\,\mathrm{d}V=0$$

即「表面面力合力 + 体积力合力 = 0」（整体平衡）。

**（5）验证例子**：取 $\mathbf F=\mathbf r$，区域为半径 $R$ 的球。左边 $\int_V 3\,\mathrm{d}V=4\pi R^3$；右边 $\oint_S R\,\mathrm{d}S=4\pi R^3$，相等 ✓。

---

### 2026-10-05 格林公式（二维散度定理）

**问题：**
格林公式是什么？和高斯公式什么关系？

**解答：**

**（1）格林公式 = 二维散度定理**：二维区域 $D$（边界 $C$，外法线方向余弦 $l,m$）：

$$\iint_D\nabla\cdot\mathbf F\,\mathrm{d}A=\oint_C\mathbf F\cdot\mathbf n\,\mathrm{d}s$$

$$\iint_D\left(\frac{\partial F_x}{\partial x}+\frac{\partial F_y}{\partial y}\right)\mathrm{d}A=\oint_C(F_x l+F_y m)\,\mathrm{d}s$$

**（2）数学等价写法**：$\iint_D\left(\dfrac{\partial Q}{\partial x}-\dfrac{\partial P}{\partial y}\right)\mathrm{d}x\mathrm{d}y=\oint_C(P\,\mathrm{d}x+Q\,\mathrm{d}y)$

**（3）与高斯公式的关系（降一维规律）**

| 维度 | 公式 | 转换 |
|------|------|------|
| 一维 | 牛顿-莱布尼茨 | 线积分↔端点 |
| 二维 | 格林公式 | 面积分↔线积分 |
| 三维 | 高斯公式 | 体积分↔面积分 |

三者本质相同（广义斯托克斯定理），都是「区域内总量 = 边界总量」。

**（4）弹性力学应用**：拉普拉斯算子的形式 $\iint_D\nabla^2\varphi\,\mathrm{d}A=\oint_C\dfrac{\partial\varphi}{\partial n}\,\mathrm{d}s$（令 $\mathbf F=\nabla\varphi$），用于平面应力函数解法和位移单值条件。

**（5）验证例子**：$P=-\dfrac y2,\ Q=\dfrac x2$，单位圆 $R$：面积分 $\iint_D 1\,\mathrm{d}A=\pi R^2$；线积分 $=\dfrac{R^2}{2}\cdot2\pi=\pi R^2$，相等 ✓。

---

### 2026-10-05 应变能密度是二次齐次函数，由欧拉定理得到什么式子？

**问题：**
「应力应变线性 → 应变能密度是应变分量的齐二次函数 → 由齐次函数欧拉定理得到一个式子」是什么意思？

**解答：**

**（1）应变能密度是二次齐次函数**：线性弹性 $\sigma=C\varepsilon$，能量累积
$$W=\int\sigma\,\mathrm{d}\varepsilon=\frac12 C_{ijkl}\varepsilon_{ij}\varepsilon_{kl}$$
每项是两个应变分量相乘，故 $W(t\varepsilon_{ij})=t^2W(\varepsilon_{ij})$，是 2 次齐次函数。

**（2）欧拉定理**：若 $f$ 是 $k$ 次齐次函数，则 $\sum_i x_i\dfrac{\partial f}{\partial x_i}=kf$。对 $W$（$k=2$）：
$$\varepsilon_{ij}\frac{\partial W}{\partial\varepsilon_{ij}}=2W$$

**（3）关键**：$\dfrac{\partial W}{\partial\varepsilon_{ij}}=\sigma_{ij}$（增加单位应变所需多做功 = 应力，即超弹性本构/Green 公式）。

**（4）代入得**：$\varepsilon_{ij}\sigma_{ij}=2W$，即
$$W=\frac12\sigma_{ij}\varepsilon_{ij}$$

**（5）单向拉伸例子**：$W=\frac12E\varepsilon^2$；$\dfrac{\partial W}{\partial\varepsilon}=E\varepsilon=\sigma$；欧拉定理 $\varepsilon\dfrac{\partial W}{\partial\varepsilon}=E\varepsilon^2=2W$ ✓。

**逻辑链**：线性 → $W$ 二次齐次 → 欧拉定理 $\varepsilon_{ij}\partial W/\partial\varepsilon_{ij}=2W$ → 又 $\sigma_{ij}=\partial W/\partial\varepsilon_{ij}$ → $\sigma_{ij}\varepsilon_{ij}=2W$ → $W=\frac12\sigma_{ij}\varepsilon_{ij}$。$\frac12$ 是「线性→二次→欧拉定理」的必然结果。

---

### 2026-10-05 各向异性弹性体的弹性常数个数与推导

**问题：**
不同各向异性弹性体的独立弹性常数各有多少个？推导过程是怎样的？

**解答：**

**（1）总览**

| 材料类型 | 对称性 | 独立常数 | 例子 |
|---------|--------|---------|------|
| 三斜晶系 | 无对称面 | 21 | 最一般晶体 |
| 单斜晶系 | 1 个对称面 | 13 | 某些矿物 |
| 正交各向异性 | 3 个互相垂直对称面 | 9 | 木材、层合板 |
| 横观各向同性 | 1 根旋转对称轴 | 5 | 纤维复合材料、六方晶体 |
| 各向同性 | 完全对称 | 2 | 金属、玻璃 |

**（2）基础：81 → 21（三条普遍对称性）**

四阶张量 $C_{ijkl}$ 有 $3^4=81$ 分量，三条与材料无关的对称性：

- 应力对称 $C_{ijkl}=C_{jikl}$
- 应变对称 $C_{ijkl}=C_{ijlk}$
- 能量对称 $C_{ijkl}=C_{klij}$

$(i,j)$ 与 $(k,l)$ 各 6 种组合，能量对称使 $6\times6$ 矩阵对称，独立分量 $=6\times7/2=21$。

**（3）Voigt 记法**：把对称二阶张量写成 6 元列向量，$C$ 写成 $6\times6$ 对称矩阵（剪应变乘 2 换成工程剪应变）。

**（4）材料对称性逐步削减**

机制：有对称面时，「下标含某数字奇数次」的常数为零。

- 21→13（单斜，1 个对称面）：含奇数个「3」的常数为零。
- 13→9（正交，3 个对称面）：含奇数个 1、2、3 的全为零，矩阵块对角（正应力与剪应力不耦合），9 个：$C_{11},C_{22},C_{33},C_{12},C_{13},C_{23},C_{44},C_{55},C_{66}$。
- 9→5（横观各向同性）：$C_{11}=C_{22},\ C_{13}=C_{23},\ C_{44}=C_{55},\ C_{66}=\tfrac{C_{11}-C_{12}}2$。
- 5→2（各向同性）：$C_{11}=C_{22}=C_{33}=\lambda+2\mu$，$C_{12}=C_{13}=C_{23}=\lambda$，$C_{44}=C_{55}=C_{66}=\mu$。

各向同性 6×6 矩阵：

$$\begin{bmatrix}\lambda+2\mu&\lambda&\lambda&0&0&0\\\lambda&\lambda+2\mu&\lambda&0&0&0\\\lambda&\lambda&\lambda+2\mu&0&0&0\\0&0&0&\mu&0&0\\0&0&0&0&\mu&0\\0&0&0&0&0&\mu\end{bmatrix}$$

**（5）推导链**：81 →（三条对称性）→ 21 →（1 对称面）→ 13 →（3 对称面）→ 9 →（旋转轴）→ 5 →（完全对称）→ 2。

---

### [2026-10-08] 体力为常量时物理量的特性

**问题：** 现在进入「弹性力学问题的建立和一般原理」。当体力为常量时，一些物理量有什么特性？

**解答：** 所谓「常体力」，指体力分量 $X$、$Y$（平面问题）或 $X,Y,Z$（空间问题）在区域内处处相等，最典型的是自重（重力）。此时方程中凡含 $\dfrac{\partial X}{\partial x}$、$\dfrac{\partial Y}{\partial y}$ 等的项全部为零，由此带来四个重要特性：

**（1）应力相容方程简化，$\sigma_x+\sigma_y$ 成为调和函数**

平面问题用应力表示的相容方程（常体力时）为

$$\nabla^2(\sigma_x+\sigma_y)=-\big(1+\nu\big)\Big(\frac{\partial X}{\partial x}+\frac{\partial Y}{\partial y}\Big)$$

当 $X,Y$ 为常量时右端为零：

$$\nabla^2(\sigma_x+\sigma_y)=0$$

即 $\sigma_x+\sigma_y$ 满足拉普拉斯方程，是调和函数。（平面应变情形系数换成 $\dfrac{1}{1-\nu}$，但结论相同：右端仍为零。）

**（2）应力分布与弹性常数无关（单连体 + 全部应力边界条件）**

因为平衡微分方程、应力相容方程、应力边界条件这三个方程里都不出现弹性常数 $E,\nu$，所以在「单连体、边界全为应力边界条件」的前提下，**应力解与材料性质无关**。这正是光弹性实验（光弹法）的理论基础：可以用有机玻璃等便于观察的材料做模型，测得的应力直接换算到真实结构。

> 为什么必须强调「单连体 + 纯应力边界」？若是**多连体**（有孔），还要补充**位移单值条件**，它含有弹性常数；若边界给定位移（位移边界条件），求位移时会带入 $E,\nu$。这两种情形下应力就与材料有关了。

**（3）平衡方程可分解为「特解 + 齐次解」，引入应力函数**

常体力下平衡微分方程

$$\frac{\partial\sigma_x}{\partial x}+\frac{\partial\tau_{yx}}{\partial y}+X=0,\qquad \frac{\partial\sigma_y}{\partial y}+\frac{\partial\tau_{xy}}{\partial x}+Y=0$$

可取特解 $\sigma_x=-Xx,\ \sigma_y=-Yy,\ \tau_{xy}=0$（代入验算成立），再叠加上用艾里应力函数 $\phi$ 表示的齐次解，得

$$\sigma_x=\frac{\partial^2\phi}{\partial y^2}-Xx,\qquad \sigma_y=\frac{\partial^2\phi}{\partial x^2}-Yy,\qquad \tau_{xy}=-\frac{\partial^2\phi}{\partial x\partial y}$$

其中 $\phi$ 满足双调和方程 $\nabla^4\phi=0$。

**（4）位移仍与弹性常数有关**

应力虽与材料无关，但位移要由应力经物理方程、几何方程积分求得，积分中会带入 $E,\nu$，所以**位移分布仍随材料变化**。

**例子：** 重力坝、挡土墙等只受自重作用的结构。自重 $Y=\rho g$（向下，为常量），可直接按上述方法：先写 $\sigma_y=\dfrac{\partial^2\phi}{\partial x^2}-Yy$ 等，再由边界条件定 $\phi$，求出应力后再求位移。

---

### [2026-10-08] 调和函数

**问题：** 前面提到常体力时 $\sigma_x+\sigma_y$ 是"调和函数"，什么叫调和函数？它有什么性质、在弹性力学里有什么用？

**解答：** 满足**拉普拉斯方程**的函数叫调和函数。二维情形：

$$\nabla^2 u=\frac{\partial^2 u}{\partial x^2}+\frac{\partial^2 u}{\partial y^2}=0$$

$\nabla^2$（拉普拉斯算子）就是"各方向二阶导之和"。物理上，**稳态、无源**的物理量通常是调和函数，例如内部无热源的稳态温度场、无电荷区域的电势、不可压缩流体的速度势。

两条核心性质：

1. **平均值性质**：任一点的值等于以该点为圆心的任意圆周上的平均值，故不会在一点突兀地突变。
2. **极值原理**：非常数调和函数在区域内部取不到最大/最小值，**最值只能出现在边界上**。

**在弹性力学中的意义：** 常体力时 $\nabla^2(\sigma_x+\sigma_y)=0$，即 $\sigma_x+\sigma_y$（应力第一不变量 $I_1$）是调和函数。于是它的最大值必在边界上取得、且内部变化平滑——判断结构最危险位置时可先看边界。

**例子：** 一矩形板受自重（常体力）作用。要求最可能先破坏（$\sigma_x+\sigma_y$ 最大）的位置，由极值原理不必逐点算内部，直接检查四个边界即可。

---

### [2026-10-08] 第一应变不变量

**问题：** 什么叫第一应变不变量？它有什么物理意义？

**解答：** 应变张量（张量记法，切应变为工程剪应变的一半）

$$\varepsilon_{ij}=\begin{bmatrix}\varepsilon_x & \tfrac12\gamma_{xy} & \tfrac12\gamma_{xz}\\ \tfrac12\gamma_{yx} & \varepsilon_y & \tfrac12\gamma_{yz}\\ \tfrac12\gamma_{zx} & \tfrac12\gamma_{zy} & \varepsilon_z\end{bmatrix}$$

与应力类似，有主应变 $\varepsilon_1,\varepsilon_2,\varepsilon_3$ 和三个不变量，其中**第一应变不变量**

$$I_1'=\varepsilon_x+\varepsilon_y+\varepsilon_z$$

的物理意义是**体积应变**：微长方体棱长 $dx,dy,dz$ 变形后为 $(1+\varepsilon_x)dx,\cdots$，体积

$$V=(1+\varepsilon_x)(1+\varepsilon_y)(1+\varepsilon_z)V_0\approx(1+\varepsilon_x+\varepsilon_y+\varepsilon_z)V_0$$

故体积应变

$$\theta=\frac{V-V_0}{V_0}=\varepsilon_x+\varepsilon_y+\varepsilon_z=I_1'$$

要点：切应变只改变形状、不改变体积，所以对第一不变量无贡献；$\theta$ 只由三个正应变相加得到。

与应力对比：$I_1=\sigma_x+\sigma_y+\sigma_z$ 对应平均应力 $\sigma_m=I_1/3$；各向同性材料中体积应变 $\theta$ 正比于平均应力 $\sigma_m$（体积胡克定律 $\sigma_m=K\theta$）。

**例子：** 某点 $\varepsilon_x=0.002,\ \varepsilon_y=-0.001,\ \varepsilon_z=0.001$，则体积应变 $\theta=0.002-0.001+0.001=0.002$，即该点附近体积增大了 $0.2\%$。剪应变再大也不改变这个值。

---

### [2026-10-08] 调和函数与重调和（双调和）函数

**问题：** 调和函数和重调和函数（双调和函数）分别是什么？它们有什么关系？在弹性力学里有什么用？

**解答：**

- **调和函数**：满足拉普拉斯方程 $\nabla^2 u=0$。
- **重调和（双调和）函数**：满足 $\nabla^4 u=\nabla^2(\nabla^2 u)=0$，即"拉普拉斯再套拉普拉斯等于零"。

二维展开：

$$\nabla^2=\frac{\partial^2}{\partial x^2}+\frac{\partial^2}{\partial y^2},\qquad \nabla^4=\frac{\partial^4}{\partial x^4}+2\frac{\partial^4}{\partial x^2\partial y^2}+\frac{\partial^4}{\partial y^4}$$

**关系：调和 ⊂ 双调和。** 若 $\nabla^2 u=0$，则 $\nabla^4 u=\nabla^2(0)=0$，故调和函数必是双调和函数；反之不然（如 $u=x^2$ 满足 $\nabla^4u=0$ 但 $\nabla^2u=2\neq0$）。

**在弹性力学中的应用：** 常体力下应力函数 $\phi$ 满足

$$\sigma_x=\frac{\partial^2\phi}{\partial y^2},\quad \sigma_y=\frac{\partial^2\phi}{\partial x^2},\quad \tau_{xy}=-\frac{\partial^2\phi}{\partial x\partial y}$$

代入相容方程 $\nabla^2(\sigma_x+\sigma_y)=0$，得

$$\nabla^2(\nabla^2\phi)=\nabla^4\phi=0$$

即**应力函数 $\phi$ 是双调和函数**。求平面问题本质就是找一个满足边界条件的双调和函数。

**例子：**
- $\phi=x^2$（双调和）：$\sigma_y=2,\ \sigma_x=0,\ \tau_{xy}=0$，代表均匀单向拉伸。
- $\phi=x^3y$（双调和）：$\sigma_y=6xy,\ \tau_{xy}=-3x^2$，用于构造梁弯曲解。

---

### [2026-10-08] 什么叫换标（哑标换名）

**问题：** 张量指标记法里的"换标"是什么意思？怎么换？有什么规则？

**解答：** 先分清两种指标：

- **哑标**：同一项中出现两次、表示求和的指标，如 $a_ib_i=a_1b_1+a_2b_2+a_3b_3$ 中的 $i$。
- **自由指标**：一项中只出现一次、不求和、等式两边要对应的指标，如 $\sigma_{ij}n_j=t_i$ 中的 $i$。

**换标**就是把哑标换成任意其他字母，式子含义不变：

$$\sigma_{ii}=\sigma_{jj}=\sigma_{kk},\qquad a_ib_i=a_jb_j$$

**规则：**
1. 只能换哑标；自由指标不能乱换（要换须等式两边同步换）。
2. 新字母不能与同一项中已有指标冲突。

**例子：**
- 柯西公式：$t_i=\sigma_{ij}n_j=\sigma_{ik}n_k$（把 $j$ 换成 $k$）。
- 两个求和相乘须用不同哑标：$t_it_i=(\sigma_{ij}n_j)(\sigma_{ik}n_k)$；若都写成 $j$ 则 $j$ 出现三次，含义混乱。
- 应变能密度：$u=\tfrac12\sigma_{ij}\varepsilon_{ij}=\tfrac12\sigma_{ji}\varepsilon_{ji}$（利用对称性交换 $i,j$）。

**一句话：** 换标 = 给负责求和的哑标改名字，式子不变；自由指标不能动。

---

### [2026-10-12] 圆柱扭转问题：为何"两条微分线段保持不动"能消除刚体位移

**问题：** 教材说，为使圆柱体不能随便转动，只要规定过坐标原点且与坐标轴平行的三条微分线段 $dx,dy,dz$ 中任意两条保持不动即可。例如规定 $dz$ 不动，则有 $\left.\dfrac{\partial u}{\partial z}\right|_{(0,0,0)}=0$、$\left.\dfrac{\partial v}{\partial z}\right|_{(0,0,0)}=0$。这是怎么得到的？为什么？

**解答：**

**（1）根源：位移解含 6 个刚体自由度。** 刚体位移（微小转动）位移场

$$u=u_0+\omega_y z-\omega_z y,\quad v=v_0+\omega_z x-\omega_x z,\quad w=w_0+\omega_x y-\omega_y x$$

含 3 个平动 $u_0,v_0,w_0$ + 3 个转动 $\omega_x,\omega_y,\omega_z$，需 6 个约束消除。

**（2）约束拆解：** 原点不动 $u=v=w=0$（原点）消 3 个平动；微分线段方向不变消 3 个转动。

**（3）为什么 $\partial u/\partial z$ 代表线段 dz 的转动：** 线段 dz 两端点为 $O(0,0,0)$ 与 $A(0,0,dz)$。原点不动，终点 A 的横向位移（泰勒展开一阶）：

$$u(0,0,dz)=\frac{\partial u}{\partial z}dz,\qquad v(0,0,dz)=\frac{\partial v}{\partial z}dz$$

A 在 x 方向偏移 $\frac{\partial u}{\partial z}dz$ → 线段在 x-z 平面倾斜 → 绕 y 轴转角 $\theta_y\approx\frac{\partial u}{\partial z}$；A 在 y 方向偏移 → 绕 x 轴转角 $\theta_x\approx\frac{\partial v}{\partial z}$。故"dz 方向不变" ⟺ 这两个偏导为零，即教材条件。

**（4）为何没有 $\partial w/\partial z$、且需要两条线段：** $\partial w/\partial z$ 是轴向伸缩（真实变形），刚体位移中恒为 0，与转动无关；线段绕自身轴（z）的转动 $\omega_z$ 不改变其方向，$\partial u/\partial z,\partial v/\partial z$ 约束不到它。因此一条线段只约束 2 个转动，须第二条线段补上最后的 $\omega_z$。

**（5）验证（用 $\partial u/\partial z=\omega_y,\ \partial v/\partial z=-\omega_x,\ \partial v/\partial x=\omega_z$）：** 选 dz+dx 两条线段：$\partial u/\partial z=0\to\omega_y=0$；$\partial v/\partial z=0\to\omega_x=0$；$\partial v/\partial x=0\to\omega_z=0$。三个转动全消除。

**总结：** 原点不动(3 平动) + 两条线段方向不变(3 转动) = 6 约束 ↔ 6 刚体自由度，位移解唯一。

**例子：** 若只规定一条线段 dz 不动，$\omega_z$（绕 z 轴的扭转角）仍任意——这恰好对应扭转问题的真实变形（绕轴扭转），所以教材不会也不该消掉它；第二条线段消除的是"刚体整体绕轴转动"的任意性，而非"扭转变形"本身。5679

---

### [2026-10-12] 应力函数（Airy 应力函数）详解

**问题：** 现在进入应力函数。应力函数是什么？为什么要引入？怎么用它求解？

**解答：**

**（1）为什么要引入。** 平面问题（无体力）有 $\sigma_x,\sigma_y,\tau_{xy}$ 三个未知量，受平衡方程（2 个）+ 相容方程（1 个）约束，直接解偏微分方程组很麻烦。应力函数把三个未知量化成**一个函数 $\phi(x,y)$**，且自动满足平衡方程。

**（2）定义（无体力）。** 令

$$\sigma_x=\frac{\partial^2\phi}{\partial y^2},\qquad \sigma_y=\frac{\partial^2\phi}{\partial x^2},\qquad \tau_{xy}=-\frac{\partial^2\phi}{\partial x\partial y}$$

代入平衡方程验证：$\dfrac{\partial\sigma_x}{\partial x}+\dfrac{\partial\tau_{xy}}{\partial y}=\dfrac{\partial^3\phi}{\partial x\partial y^2}-\dfrac{\partial^3\phi}{\partial x\partial y^2}=0$ ✓（另一式同理）。任意光滑 $\phi$ 都自动满足平衡。

**（3）相容方程 → 双调和方程。** 代入 $\nabla^2(\sigma_x+\sigma_y)=0$ 得 $\nabla^4\phi=0$，即

$$\frac{\partial^4\phi}{\partial x^4}+2\frac{\partial^4\phi}{\partial x^2\partial y^2}+\frac{\partial^4\phi}{\partial y^4}=0$$

**（4）常体力推广。** 体力 $X,Y$ 为常数时叠加特解：

$$\sigma_x=\frac{\partial^2\phi}{\partial y^2}-Xx,\quad \sigma_y=\frac{\partial^2\phi}{\partial x^2}-Yy,\quad \tau_{xy}=-\frac{\partial^2\phi}{\partial x\partial y}$$

$\phi$ 仍满足 $\nabla^4\phi=0$。

**（5）多项式解法（次数 ≤3 自动双调和）。**

- 二次 $\phi=a_2x^2+b_2xy+c_2y^2$：$\sigma_x=2c_2,\ \sigma_y=2a_2,\ \tau_{xy}=-b_2$，均匀应力状态。只有 $a_2$ → y 向均匀拉压；只有 $b_2$ → 纯剪。
- 三次 $\phi=d_3y^3$：$\sigma_x=6d_3y,\ \sigma_y=0,\ \tau_{xy}=0$，$\sigma_x$ 沿 y 线性分布 = **纯弯曲**（对应材料力学 $\sigma=\tfrac{My}{I}$）。
- 四次及以上对应受横向载荷的梁、弯曲+剪切等复杂情形，系数需满足双调和条件。

**（6）求解步骤。** ① 设定 $\phi$ 形式 → ② 令 $\nabla^4\phi=0$ 定系数关系 → ③ 用应力边界条件定剩余系数 → ④ 求应力分量 → ⑤（如需）求应变、位移。

**（7）边界条件用 $\phi$ 表示**（面力 $\bar f_x,\bar f_y$，方向余弦 $l,m$）：

$$\bar f_x=l\frac{\partial^2\phi}{\partial y^2}-m\frac{\partial^2\phi}{\partial x\partial y},\qquad \bar f_y=m\frac{\partial^2\phi}{\partial x^2}-l\frac{\partial^2\phi}{\partial x\partial y}$$

**例子：矩形梁纯弯曲。** 梁沿 x、高沿 y，端部受弯矩 $M$。取 $\phi=\tfrac{k}{6}y^3$（三次，自动双调和），则 $\sigma_x=ky,\ \sigma_y=\tau_{xy}=0$。由 $M=\int_{-h/2}^{h/2}\sigma_x\,y\,\mathrm{d}y$（单位宽度）定 $k=\dfrac{M}{I}$，得 $\sigma_x=\dfrac{My}{I}$，与材料力学结果一致。

---

### [2026-10-12] 特解与通解：怎么判断？

**问题：** 矩形梁弯曲的三角级数解法里，教材说"可以解一个特解"。这里的"特解"是什么意思？推导出一个解后，如何判断它是特解还是通解？

**解答：**

**（1）概念区分。**

- **通解**：含任意常数的解，常数个数 = 方程阶数，代表一整族解。
- **特解**：满足方程的一个具体解，不含任意常数。
- **齐次方程**：右边为零；**非齐次方程**：右边有非零项。

**（2）通解的结构（关键）。** 齐次方程的解本身就是通解；非齐次方程的通解 = 齐次通解 + 一个特解。"特解"主要在非齐次方程里使用，指"满足非齐次方程的任意一个具体解"。

**（3）弹性力学里的"特解"。** 最常见指**含体力的非齐次平衡方程**的特解：

$$\frac{\partial\sigma_x}{\partial x}+\frac{\partial\tau_{xy}}{\partial y}+X=0,\qquad \frac{\partial\sigma_y}{\partial y}+\frac{\partial\tau_{xy}}{\partial x}+Y=0$$

取特解 $\sigma_x=-Xx,\ \sigma_y=-Yy,\ \tau_{xy}=0$，再叠加应力函数齐次解，得完整解 $\sigma_x=\dfrac{\partial^2\phi}{\partial y^2}-Xx,\ \sigma_y=\dfrac{\partial^2\phi}{\partial x^2}-Yy$。其中 $-Xx,-Yy$ 即特解。

**（4）三角级数解法中的区分。** 把 $\phi=\sum f_m(y)\sin\tfrac{m\pi x}{l}$ 代入 $\nabla^4\phi=0$，得 $f_m$ 的**齐次**四阶常微分方程 $f_m''''-2\alpha^2f_m''+\alpha^4f_m=0$，其解（含 4 个任意常数）是**通解**，不是特解。

**（5）判断方法（三步）。**
1. 看原方程齐次性（右边是否为零）。
2. 看解是否含任意常数：含 → 通解；不含 → 特解。
3. 数常数个数：$n$ 阶方程通解含 $n$ 个独立任意常数。

**口诀：** 含任意常数 = 通解，不含 = 特解；非齐次方程才需要"特解 + 齐次通解"。

**例子：**
- 齐次 $y''+y=0$：通解 $y=C_1\cos x+C_2\sin x$；特解如 $y=\sin x$。
- 非齐次 $y''+y=x$：特解 $y=x$；通解 $y=C_1\cos x+C_2\sin x+x$。
- 平衡方程 $\dfrac{\partial\sigma_y}{\partial y}+\dfrac{\partial\tau_{xy}}{\partial x}+Y=0$：特解 $\sigma_y=-Yy$；完整解 $\sigma_y=\dfrac{\partial^2\phi}{\partial x^2}-Yy$。

---

### [2026-10-12] 张量记法 εxx/εxy 与工程记法 εx/γxy 的关系

**问题：** $\varepsilon_{xx}$ 和 $\varepsilon_x$ 是什么关系？$\varepsilon_{xy}$ 和 $\gamma_{xy}$ 是什么关系？

**解答：**

**（1）正应变：完全相同。** $\varepsilon_{xx}=\varepsilon_x=\dfrac{\partial u}{\partial x}$，其余方向同理。张量记法（双下标）与工程记法（单下标）指同一个量，**无系数差别**。

**（2）剪应变：差 2 倍。** 工程剪应变 $\gamma_{xy}=\dfrac{\partial u}{\partial y}+\dfrac{\partial v}{\partial x}$（直角改变量）；张量剪应变 $\varepsilon_{xy}=\dfrac12\Big(\dfrac{\partial u}{\partial y}+\dfrac{\partial v}{\partial x}\Big)=\dfrac{\gamma_{xy}}2$。即 $\varepsilon_{xy}=\gamma_{xy}/2$，**张量剪应变是工程剪应变的一半**。

**（3）为什么正应变无 1/2、剪应变有。** 应变张量是位移梯度的对称部分 $\varepsilon_{ij}=\dfrac12\Big(\dfrac{\partial u_i}{\partial x_j}+\dfrac{\partial u_j}{\partial x_i}\Big)$。正应变两个加数相同（$\dfrac12\big(\frac{\partial u}{\partial x}+\frac{\partial u}{\partial x}\big)=\frac{\partial u}{\partial x}$），1/2 抵消；剪应变两个加数不同，1/2 保留。

**（4）两套记法的用途。** 工程记法 $\gamma$ 物理直观；张量记法 $\varepsilon_{ij}$ 满足坐标变换、张量运算简洁。本构关系一致：$\tau_{xy}=G\gamma_{xy}=\mu\gamma_{xy}=2\mu\varepsilon_{xy}$。

**（5）对照表。**

| 类型 | 工程记法 | 张量记法 | 关系 |
|---|---|---|---|
| 正应变 $x$ | $\varepsilon_x=\frac{\partial u}{\partial x}$ | $\varepsilon_{xx}=\frac{\partial u}{\partial x}$ | 相等 |
| 剪应变 $xy$ | $\gamma_{xy}=\frac{\partial u}{\partial y}+\frac{\partial v}{\partial x}$ | $\varepsilon_{xy}=\frac12\Big(\frac{\partial u}{\partial y}+\frac{\partial v}{\partial x}\Big)$ | $\varepsilon_{xy}=\gamma_{xy}/2$ |

**例子：** 位移场 $u=0.001y,\ v=0$：$\gamma_{xy}=0.001$，$\varepsilon_{xy}=0.0005$，$\varepsilon_x=\varepsilon_{xx}=0$。

---

### [2026-10-12] 为什么张量剪应变要除以 2？物理含义

**问题：** 为什么 $\varepsilon_{xy}=\gamma_{xy}/2$？这个 1/2 的物理含义是什么？

**解答：**

**（1）几何图景（纯剪切）。** 正方形微元做纯剪切，水平线转 $\theta$、竖直线反向转 $\theta$，直角 $90°\to90°-2\theta$。于是直角改变量 $=2\theta=\gamma_{xy}$，每条线段转角 $=\theta=\varepsilon_{xy}$。故 $\varepsilon_{xy}=\gamma_{xy}/2$。

**物理含义：** $\gamma_{xy}$ 是"两条线段转角之和 = 直角总改变量"，$\varepsilon_{xy}$ 是"每条线段转的角度"。差 2 倍因为直角由两条边构成，每边转 $\theta$ 直角就变 $2\theta$。

**（2）数学来源。** 位移梯度分解为对称（变形）+ 反对称（转动）：$\dfrac{\partial u_i}{\partial x_j}=\varepsilon_{ij}+\omega_{ij}$。任何矩阵分解为对称+反对称，对称部分必为 $\varepsilon_{ij}=\dfrac12\Big(\dfrac{\partial u_i}{\partial x_j}+\dfrac{\partial u_j}{\partial x_i}\Big)$。$\tfrac12$ 不是人为取的，而是保证两部分相加恒等于原矩阵的必然结果。

**（3）为什么"变形"要取一半。** 工程 $\gamma_{xy}$ 是直观的"直角改变量"；张量 $\varepsilon_{xy}$ 要的是"抠掉刚体转动后的纯变形"。取对称部分天然排除转动，而对称平均必然带出 $\tfrac12$。除以 2 后，6 个分量才满足坐标变换规律 $\varepsilon'_{ij}=a_{ik}a_{jl}\varepsilon_{kl}$，构成真张量，本构关系 $\sigma_{ij}=C_{ijkl}\varepsilon_{kl}$ 才简洁。

**（4）例子。** 纯剪切 $u=\tfrac{k}{2}y,\ v=\tfrac{k}{2}x$：$\gamma_{xy}=k,\ \varepsilon_{xy}=\tfrac{k}{2},\ \omega_z=0$。简单剪切 $u=ky,\ v=0$：$\gamma_{xy}=k,\ \varepsilon_{xy}=\tfrac{k}{2},\ \omega_z=-\tfrac{k}{2}$（= 纯剪切 + 刚体转动）。两种剪切 $\varepsilon_{xy}$ 相同，说明 $\varepsilon_{xy}$ 才是净变形。

---

### [2026-10-12] 张量并积、点积、双点积的数字计算例子

**问题：** 并积和点积具体怎么算？给个数字例子。

**解答：** 设 $A=\begin{bmatrix}1&2\\3&4\end{bmatrix}$，$B=\begin{bmatrix}5&6\\7&8\end{bmatrix}$（2×2 示意，算法同 3×3）。

**（1）并积 $C_{ijkl}=A_{ij}B_{kl}$**：四下标不重复，无求和，逐对相乘，阶数 $2+2=4$。

$$C=\begin{bmatrix} A_{11}B & A_{12}B \\ A_{21}B & A_{22}B \end{bmatrix}=\begin{bmatrix} \begin{bmatrix}5&6\\7&8\end{bmatrix} & \begin{bmatrix}10&12\\14&16\end{bmatrix} \\[4pt] \begin{bmatrix}15&18\\21&24\end{bmatrix} & \begin{bmatrix}20&24\\28&32\end{bmatrix} \end{bmatrix}$$

例：$C_{1111}=1\times5=5$，$C_{1211}=2\times5=10$。

**（2）点积 $C_{ij}=A_{ik}B_{kj}$**：$k$ 重复求和（一次收缩），阶数 $2+2-2=2$，即矩阵乘法。

$$C_{11}=1\times5+2\times7=19,\quad C_{12}=1\times6+2\times8=22$$

$$C_{21}=3\times5+4\times7=43,\quad C_{22}=3\times6+4\times8=50$$

$$C=AB=\begin{bmatrix}19&22\\43&50\end{bmatrix}$$

**（3）双点积 $A:B=A_{ij}B_{ij}$**：两下标都求和（两次收缩），阶数 $2+2-4=0$，得标量。

$$A:B=1\cdot5+2\cdot6+3\cdot7+4\cdot8=70$$

**规律：** 每收缩一次（一对重复下标求和）阶数降 2。

| 运算 | 收缩次数 | 阶数 |
|---|---|---|
| 并积 $A_{ij}B_{kl}$ | 0 | $2+2=4$ |
| 点积 $A_{ik}B_{kj}$ | 1 | $2+2-2=2$ |
| 双点积 $A_{ij}B_{ij}$ | 2 | $2+2-4=0$ |

---

### [2026-10-12] 柱形杆的扭转和弯曲：基础理论与公式推导

**问题：** 进入「柱形杆的扭转和弯曲」章节，请讲一下基础知识和理论公式推导。

**解答：**

#### 一、扭转问题（圣维南半逆解法）

**（1）位移假设。** 设 $\alpha$ 为单位长度扭转角，$\phi(x,y)$ 为翘曲函数：

$$u=-\alpha z y,\qquad v=\alpha z x,\qquad w=\alpha\,\phi(x,y)$$

**（2）应变（几何方程）。** 只有两个剪应变非零：

$$\gamma_{zx}=\alpha\Big(\frac{\partial\phi}{\partial x}-y\Big),\qquad \gamma_{zy}=\alpha\Big(\frac{\partial\phi}{\partial y}+x\Big)$$

**（3）应力（物理方程）。**

$$\tau_{zx}=G\alpha\Big(\frac{\partial\phi}{\partial x}-y\Big),\qquad \tau_{zy}=G\alpha\Big(\frac{\partial\phi}{\partial y}+x\Big)$$

**（4）平衡方程 → 调和方程。** $\dfrac{\partial\tau_{zx}}{\partial x}+\dfrac{\partial\tau_{zy}}{\partial y}=0$ 代入得

$$\nabla^2\phi=0$$

**（5）侧面边界条件。** 侧面无面力，法线 $\vec n=(l,m,0)$：

$$\frac{\partial\phi}{\partial n}=ly-mx\qquad(\text{边界上})$$

**（6）扭矩关系。** $M=\iint(x\tau_{zy}-y\tau_{zx})\mathrm{d}x\mathrm{d}y=G\alpha J$，其中 $J=\iint(x^2+y^2+x\frac{\partial\phi}{\partial y}-y\frac{\partial\phi}{\partial x})\mathrm{d}x\mathrm{d}y$。

**（7）普朗特应力函数 $\psi$（更常用）。** 令 $\tau_{zx}=\dfrac{\partial\psi}{\partial y},\ \tau_{zy}=-\dfrac{\partial\psi}{\partial x}$，平衡自动满足，消去 $\phi$ 得

$$\nabla^2\psi=-2G\alpha$$

边界条件 $\psi=0$（单连通），扭矩 $M=2\iint\psi\,\mathrm{d}x\mathrm{d}y$。

**（8）圆截面例子。** 取 $\psi=\dfrac{G\alpha}{2}(R^2-x^2-y^2)$：$\tau=G\alpha r$（与半径成正比），$M=G\alpha\dfrac{\pi R^4}{2}=G\alpha J_p$，与材料力学一致。

#### 二、弯曲问题（概述）

悬臂梁（沿 $z$）自由端受横力 $P$（沿 $x$），半逆解法：

- 正应力 $\sigma_z=\dfrac{M(z)x}{I}$，$M(z)=P(L-z)$（纯弯曲）。
- 剪应力由平衡方程确定，引入弯曲应力函数 $\chi$，满足泊松方程（右端为 $\dfrac{P}{I}\cdot\dfrac{\mu}{1+\mu}x+\text{常数}$），再配合边界与端面条件求解。

弯曲与扭转是同一套"应力函数 + 泊松方程"方法，仅源项不同。

**例子：** 圆截面扭转——无翘曲，剪应力沿半径线性分布，最大在表面 $r=R$ 处 $\tau_{\max}=G\alpha R$；抗扭能力用 $J_p=\pi R^4/2$ 衡量。

---

### [2026-10-12] 柱形杆弯曲的完整推导

**问题：** 弯曲应力函数 $\chi$ 怎么来？端面条件怎么定？

**解答：** 悬臂梁沿 $z$、截面在 $xy$ 平面，自由端受横力 $P$（沿 $x$）。

**（1）正应力（纯弯曲）。** $\sigma_z=\dfrac{P(L-z)x}{I_y}$，$I_y=\iint x^2\mathrm{d}x\mathrm{d}y$；其余正应力、$\tau_{xy}$ 为零。

**（2）剪应力 + 弯曲应力函数 $\chi$。** 平衡方程 $\dfrac{\partial\tau_{zx}}{\partial x}+\dfrac{\partial\tau_{zy}}{\partial y}=\dfrac{Px}{I_y}$（非齐次）。按"特解 + 齐次解"拆：

$$\tau_{zx}=\frac{\partial\chi}{\partial y}+\frac{Px^2}{2I_y},\qquad \tau_{zy}=-\frac{\partial\chi}{\partial x}$$

其中 $\dfrac{Px^2}{2I_y}$ 为特解，$\chi$ 为弯曲应力函数。代入验证平衡成立。

**（3）相容方程 → 泊松方程。** $\chi$ 满足

$$\nabla^2\chi=\frac{\mu}{1+\mu}\frac{P}{I_y}x$$

（系数 $\frac{\mu}{1+\mu}$ 来自正应力与剪应变的耦合；纯弯曲无扭转时即此式。）

**（4）边界与端面条件。** 侧面 $l\tau_{zx}+m\tau_{zy}=0$；自由端合力 $\iint\tau_{zx}\mathrm{d}x\mathrm{d}y=P$、$\iint\tau_{zy}\mathrm{d}x\mathrm{d}y=0$、合力矩为零，用于定 $\chi$ 常数。

**（5）与扭转类比。** 同是"应力函数 + 泊松方程"，扭转源项为常数 $-2G\alpha$，弯曲源项为 $x$ 的线性函数 $\frac{\mu}{1+\mu}\frac{P}{I_y}x$。

---

### [2026-10-12] 薄膜比拟（扭转的几何类比）

**问题：** 薄膜比拟是什么？为什么 $M=2\iint\psi\,\mathrm{d}x\mathrm{d}y$？

**解答：**

**（1）薄膜问题。** 与截面同形、张力 $T$ 的薄膜，受均匀气压 $q$，挠度 $w$ 满足 $\nabla^2w=-\dfrac{q}{T}$，边界 $w=0$。

**（2）与扭转对应。** 普朗特应力函数 $\nabla^2\psi=-2G\alpha$，边界 $\psi=0$。逐项对应：$\psi\leftrightarrow w$，$2G\alpha\leftrightarrow \dfrac{q}{T}$。

**（3）几何意义：$M=2V$。** $M=2\iint\psi\,\mathrm{d}x\mathrm{d}y$，而 $\iint\psi\,\mathrm{d}x\mathrm{d}y$ 是薄膜体积 $V$，故**扭矩 = 薄膜体积的 2 倍**。

**（4）梯度 ↔ 剪应力。** $\tau_{zx}=\dfrac{\partial\psi}{\partial y},\ \tau_{zy}=-\dfrac{\partial\psi}{\partial x}$，薄膜最陡处 = 剪应力最大处（通常在边界、靠近短边中点）。

**（5）应用。** 定性判断抗扭强弱（体积大→抗扭强，开口薄壁→抗扭弱）；实验测复杂截面；矩形截面最大剪应力在长边中点（非角点）。

**例子：** 圆截面 $\psi=\dfrac{G\alpha}{2}(R^2-r^2)$ 是旋转抛物面，体积 $V=\iint\psi\mathrm{d}A=\dfrac{G\alpha}{2}\cdot\dfrac{\pi R^4}{2}$，故 $M=2V=G\alpha\dfrac{\pi R^4}{2}=G\alpha J_p$ ✓。

---

### [2026-10-12] 厚壁圆筒扭转：为什么只在一条边界取 ψ=0

**问题：** 厚壁圆筒有内外两条边界，为什么应力函数 $\psi$ 只在其中一条边界取 0，而不是两条边界都为 0（"相乘为 0"）？

**解答：**

**（1）边界条件的本质。** 侧面无面力 ⟹ $\psi$ 沿每条边界为**常数**（由 $\mathrm{d}\psi/\mathrm{d}s=0$），不是必须为 0。

**（2）单连通 vs 双连通。** 单连通：边界一条闭合曲线，$\psi$ 常数可整体取 0。双连通（环形）：边界两条独立曲线，$\psi$ 在外圆 $=C_1$、内圆 $=C_2$，两者可不同。

**（3）为什么只能一条为 0。** $\psi$ 整体加常数不影响应力（应力是导数），所以只能自由消掉**一次**常数偏移（一条边界取 0）；另一条边界的 $\psi$ 值有物理意义，由物理条件确定，不能随便设 0。

**（4）过度约束。** 轴对称通解 $\psi(r)=-\frac{G\alpha r^2}{2}+A\ln r+B$ 含 2 常数。取 $\psi(b)=0$ 定 $B$，$A$（$\ln r$ 项，对应内外边界 $\psi$ 之差）由无翘曲/位移单值条件定。若强行 $\psi(a)=\psi(b)=0$ 则过度约束，一般无解。

**（5）厚壁圆筒结果。** 无翘曲 ⟹ $A=0$，$\psi(r)=\frac{G\alpha}{2}(b^2-r^2)$，外边界 $\psi(b)=0$、内边界 $\psi(a)=\frac{G\alpha}{2}(b^2-a^2)\neq0$。

**（6）内边界非零的物理后果。** 双连通区域扭矩公式需修正：

$$M=2\iint\psi\,\mathrm{d}A+2\pi a^2\,\psi(a)$$

代入得 $M=G\alpha\frac{\pi(b^4-a^4)}2=G\alpha J_p$ ✓。少了内边界修正项就凑不出 $J_p$。

**例子：** 实心圆（$a=0$）回到单连通：$M=2\iint\psi\,\mathrm{d}A=G\alpha\frac{\pi b^4}2$；厚壁圆筒（$a>0$）须加 $2\pi a^2\psi(a)$ 项。

---

### [2026-10-12] 薄膜比拟在多连体（厚壁圆筒）中的区别：内孔浮板

**问题：** 用薄膜比拟做多连体（有孔）扭转，和单连通有什么不同？此时薄膜有什么特别？

**解答：**

**（1）单连通回顾。** 薄膜边界固定 $w=0$，$M=2V$。

**（2）双连通特殊之处：内孔浮板。** 环形截面外圆薄膜固定 $w(b)=0$；内圆处放一块**无重刚性平板**，可上下移动、不能倾斜。对应：可移动 → $\psi(a)=C$ 待定；不倾斜 → $\psi$ 沿内边界为常数；无重 → 边界条件纯粹。

**（3）浮板高度由竖向力平衡定。** 气压向上合力 $q\pi a^2$ 与薄膜张力竖向分力 $T\cdot2\pi a\frac{\mathrm{d}w}{\mathrm{d}r}\big|_{r=a}$ 平衡：

$$T\cdot2\pi a\,\frac{\mathrm{d}w}{\mathrm{d}r}\Big|_{r=a}=q\,\pi a^2\quad\Rightarrow\quad 2\pi a\frac{\mathrm{d}w}{\mathrm{d}r}\Big|_{r=a}=2G\alpha\,\pi a^2$$

这正是扭转**位移单值条件** $\oint\frac{\partial\psi}{\partial n}\mathrm{d}s=2G\alpha\cdot(\text{孔面积})$ 的薄膜版。

**（4）扭矩要加浮板下方体积。**

$$M=2\Big[\iint w\,\mathrm{d}A+\pi a^2 w(a)\Big]$$

对照 $M=2\iint\psi\,\mathrm{d}A+2\pi a^2\psi(a)$：$\iint w\leftrightarrow\iint\psi$，$\pi a^2 w(a)\leftrightarrow\pi a^2\psi(a)$。

**（5）厚壁圆筒。** $w\propto(b^2-r^2)$，浮板高度 $w(a)\propto(b^2-a^2)$，代入得 $M=G\alpha J_p=\frac{G\alpha\pi(b^4-a^4)}2$ ✓。

**对比表：**

| | 单连通薄膜 | 双连通薄膜 |
|---|---|---|
| 内边界 | 无 | 浮板（高度常数、可移动、不倾斜） |
| 内边界高度 | — | 竖向力平衡定（↔ 位移单值） |
| 扭矩 | $M=2V$ | $M=2(V+\text{浮板下方体积})$ |

**一句话：** 多连体薄膜在内孔浮一块"无重、可上下移动、不倾斜"的刚性平板，高度由力平衡决定，扭矩须计入浮板下方体积。

---

### [2026-10-12] ds、s 与 dy/ds 的含义（弧长参数）

**问题：** 经常看到 $\mathrm{d}s$，$s$ 是什么方向？$\mathrm{d}y/\mathrm{d}s$ 又是什么意思？

**解答：**

**（1）s 与 ds。** $s$ 是弧长参数——沿曲线从起点量起的弧长；$\mathrm{d}s$ 是弧长微元，满足 $(\mathrm{d}s)^2=(\mathrm{d}x)^2+(\mathrm{d}y)^2$。

**（2）s 的方向 = 切线方向。** 切向单位矢量 $\vec t=(\frac{\mathrm{d}x}{\mathrm{d}s},\frac{\mathrm{d}y}{\mathrm{d}s})$。故 $\frac{\mathrm{d}y}{\mathrm{d}s}$ 是切线方向的 $y$ 分量（沿曲线走 $\mathrm{d}s$ 时 $y$ 的变化率）。

**（3）关键：方向余弦与弧长的关系。** 边界逆时针走向，外法线 $\vec n=(\frac{\mathrm{d}y}{\mathrm{d}s},-\frac{\mathrm{d}x}{\mathrm{d}s})$，故

$$l=\cos(n,x)=\frac{\mathrm{d}y}{\mathrm{d}s},\qquad m=\cos(n,y)=-\frac{\mathrm{d}x}{\mathrm{d}s}$$

**（4）例子。** 圆 $x=R\cos\theta,\ y=R\sin\theta$：$l=\cos\theta,\ m=\sin\theta$，外法线径向向外 ✓。

**（5）用途。** 把方向余弦换成 $\mathrm{d}s$ 后，边界条件化成沿弧长全微分。如侧面无面力 $l\tau_{zx}+m\tau_{zy}=0$ 代入应力函数得 $\frac{\mathrm{d}\psi}{\mathrm{d}s}=0$，即 $\psi$ 沿边界为常数。

**一句话：** $s$ 是沿曲线的弧长坐标，$\mathrm{d}s$ 是弧长微元（切向），$\frac{\mathrm{d}y}{\mathrm{d}s}$ 是切线方向 $y$ 分量；用它把方向余弦写成 $l=\frac{\mathrm{d}y}{\mathrm{d}s},\ m=-\frac{\mathrm{d}x}{\mathrm{d}s}$，边界条件便化为沿弧长的全微分。

---

## 常用公式速查

（随学习进度补充）

### 平衡微分方程（平面问题）

$$
\frac{\partial \sigma_x}{\partial x} + \frac{\partial \tau_{yx}}{\partial y} + f_x = 0
$$

$$
\frac{\partial \tau_{xy}}{\partial x} + \frac{\partial \sigma_y}{\partial y} + f_y = 0
$$

其中 $f_x, f_y$ 为体积力分量。

### 几何方程（应变—位移关系）

$$
\varepsilon_x = \frac{\partial u}{\partial x},\quad
\varepsilon_y = \frac{\partial v}{\partial y},\quad
\gamma_{xy} = \frac{\partial u}{\partial y} + \frac{\partial v}{\partial x}
$$

### 物理方程（平面应力，Hooke 定律）

$$
\varepsilon_x = \frac{1}{E}\left(\sigma_x - \mu \sigma_y\right)
$$

$$
\varepsilon_y = \frac{1}{E}\left(\sigma_y - \mu \sigma_x\right)
$$

$$
\gamma_{xy} = \frac{2(1+\mu)}{E}\,\tau_{xy} = \frac{1}{G}\,\tau_{xy}
$$

### 相容方程（平面应力，用应力表示）

$$
\left(\frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2}\right)(\sigma_x + \sigma_y) = -(1+\mu)\left(\frac{\partial f_x}{\partial x} + \frac{\partial f_y}{\partial y}\right)
$$

无体积力时：$\nabla^2(\sigma_x + \sigma_y) = 0$

### 应力函数（Airy 应力函数，平面问题）

无体力时：

$$\sigma_x=\frac{\partial^2\phi}{\partial y^2},\qquad \sigma_y=\frac{\partial^2\phi}{\partial x^2},\qquad \tau_{xy}=-\frac{\partial^2\phi}{\partial x\partial y}$$

常体力 $X,Y$ 时：

$$\sigma_x=\frac{\partial^2\phi}{\partial y^2}-Xx,\qquad \sigma_y=\frac{\partial^2\phi}{\partial x^2}-Yy,\qquad \tau_{xy}=-\frac{\partial^2\phi}{\partial x\partial y}$$

$\phi$ 须满足双调和方程：

$$\nabla^4\phi=\frac{\partial^4\phi}{\partial x^4}+2\frac{\partial^4\phi}{\partial x^2\partial y^2}+\frac{\partial^4\phi}{\partial y^4}=0$$

常用多项式对应受力（次数 ≤3 自动双调和）：

| $\phi$ | 应力 | 含义 |
|---|---|---|
| $a_2x^2$ | $\sigma_y=2a_2$ | y 向均匀拉压 |
| $b_2xy$ | $\tau_{xy}=-b_2$ | 纯剪 |
| $d_3y^3$ | $\sigma_x=6d_3y$ | 纯弯曲（线性分布） |

### 张量基础

求和约定：$a_i b_i = a_1b_1+a_2b_2+a_3b_3$，$a_{ii}=a_{11}+a_{22}+a_{33}$

克罗内克符号：$\delta_{ij}=\begin{cases}1 & i=j\\0 & i\neq j\end{cases}$，$\delta_{ii}=3$，$\delta_{ij}a_j=a_i$

置换符号：$\varepsilon_{ijk}$（偶排列 $+1$，奇排列 $-1$，有重复 $0$）

ε-δ 恒等式：$\varepsilon_{ijk}\,\varepsilon_{imn}=\delta_{jm}\delta_{kn}-\delta_{jn}\delta_{km}$

叉积：$(\vec a\times\vec b)_i=\varepsilon_{ijk}a_jb_k$

坐标变换（方向余弦 $a_{ij}$）：

$$u'_i=a_{ij}u_j,\qquad \sigma'_{ij}=a_{ik}a_{jl}\sigma_{kl}$$

主应力：由 $\left|\sigma_{ij}-\sigma\,\delta_{ij}\right|=0$ 解出 $\sigma_1,\sigma_2,\sigma_3$

不变量：

$$I_1=\sigma_{ii},\qquad I_2=\frac12(\sigma_{ii}\sigma_{jj}-\sigma_{ij}\sigma_{ij}),\qquad I_3=\det(\sigma_{ij})$$

### 矢量分析：梯度、散度、旋度

**梯度（标量 → 矢量）**：$\nabla\varphi=\left(\dfrac{\partial\varphi}{\partial x},\dfrac{\partial\varphi}{\partial y},\dfrac{\partial\varphi}{\partial z}\right)$，指标 $\varphi_{,i}$

- 物理含义：标量场增加最快的方向。

**散度（矢量 → 标量）**：$\nabla\cdot\mathbf F=\dfrac{\partial F_x}{\partial x}+\dfrac{\partial F_y}{\partial y}+\dfrac{\partial F_z}{\partial z}=F_{i,i}$

- 物理含义：矢量的「发散程度」，$>0$ 源、$<0$ 汇、$=0$ 无源。

**旋度（矢量 → 矢量）**：$(\nabla\times\mathbf F)_i=\varepsilon_{ijk}\dfrac{\partial F_k}{\partial x_j}$

- 物理含义：矢量的「旋转程度」。转动矢量 $\vec\omega=\dfrac12\nabla\times\vec u$。

**三种「乘」的区别**

| 运算 | 输入 | 输出 | 计算 | 物理含义 |
|------|------|------|------|---------|
| 数乘 $k\mathbf a$ | 标量×矢量 | 矢量 | 每分量乘 $k$ | 改变大小 |
| 点乘 $\mathbf a\cdot\mathbf b$ | 矢量×矢量 | 标量 | $a_ib_i=\|\mathbf a\|\|\mathbf b\|\cos\theta$ | 投影、做功 |
| 叉乘 $\mathbf a\times\mathbf b$ | 矢量×矢量 | 矢量 | $(\mathbf a\times\mathbf b)_i=\varepsilon_{ijk}a_jb_k$ | 力矩、面积 |

- 点乘 $=0$ ↔ 两矢量**垂直**；叉乘 $=0$ ↔ 两矢量**平行**。

**在弹性力学中的应用**：梯度 → 几何方程（应变=位移梯度对称部分）；散度 → 平衡方程 $\dfrac{\partial\sigma_{ij}}{\partial x_j}+f_i=0$；旋度 → 转动矢量与相容方程。

---

*文件创建于 2026-10-05，随学习持续更新。*
