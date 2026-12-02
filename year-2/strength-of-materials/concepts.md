# 材料力学（甲）知识总结

---

## 第1章 绪论

### 1.1 材料力学的三大任务

| 任务 | 英文 | 含义 |
|------|------|------|
| 强度 | Strength | 构件抵抗破坏的能力 |
| 刚度 | Rigidity | 构件抵抗变形的能力 |
| 稳定性 | Stability | 构件保持原有平衡形态的能力 |

### 1.2 基本假设

1. **连续性假设**：材料内部无空隙，密实连续
2. **均匀性假设**：材料各处的力学性能相同
3. **各向同性假设**：材料沿各方向的力学性能相同
4. **小变形假设**：变形远小于构件原始尺寸

### 1.3 圣维南原理（Saint Venant's Principle）

> 分布于构件上一小块区域内的荷载，如果以静力等效的力系替代，则只对荷载作用区附近的应力分布产生影响，离该区域较远处的应力分布不受影响。

### 1.4 基本变形形式

- 拉伸与压缩（Tension and Compression）
- 剪切（Shear）
- 扭转（Torsion）
- 弯曲（Bending）

### 1.5 截面法（求内力的基本方法）

1. 截开：在所求内力处假想截开
2. 代替：用内力代替被弃部分的作用
3. 平衡：对保留部分列平衡方程

---

## 第2章 拉伸与压缩（Tension & Compression）

### 2.1 物理量一览

| 符号 | 名称 | 单位 | 公式 |
|------|------|------|------|
| $N$ | 轴力（Axial Force） | N | 由截面法求 |
| $\sigma$ | 正应力（Normal Stress） | Pa | $\sigma = N/A$ |
| $\varepsilon$ | 线应变（Normal Strain） | 无量纲 | $\varepsilon = \Delta l / l$ |
| $E$ | 弹性模量（Young's Modulus） | Pa | $\sigma = E\varepsilon$ |
| $\nu$（或 $\mu$） | 泊松比（Poisson's Ratio） | 无量纲 | — |
| $\delta$ | 伸长率（Elongation） | % | $\delta = \frac{l_1 - l}{l} \times 100\%$ |
| $\psi$ | 断面收缩率（Reduction of Area） | % | $\psi = \frac{A - A_1}{A} \times 100\%$ |
| $\alpha_l$ | 线膨胀系数 | 1/°C | — |
| $\tau$ | 切应力（Shearing Stress） | Pa | $\tau = Q/A_Q$ |
| $\sigma_{jy}$ | 挤压应力（Bearing Stress） | Pa | $\sigma_{jy} = P_{jy}/A_{jy}$ |

### 2.2 核心公式

#### 等截面杆

$$\sigma = \frac{N}{A} \qquad \text{（拉为正，压为负）}$$

#### 变截面杆

$$\sigma(x) = \frac{N(x)}{A(x)}$$

#### 斜截面上的应力

设斜截面与横截面夹角为 $\alpha$（或方位角），则：

$$\sigma_\alpha = \sigma_0 \cos^2\alpha = \frac{\sigma}{2}(1 + \cos 2\alpha)$$

$$\tau_\alpha = \frac{\sigma_0}{2}\sin 2\alpha$$

- 当 $\alpha = 0$（横截面）：$\sigma_\alpha = \sigma_{\max} = \sigma_0$，$\tau_\alpha = 0$
- 当 $\alpha = 45°$：$\tau_\alpha = \tau_{\max} = \sigma_0/2$
- 当 $\alpha = 90°$（纵截面）：$\sigma_\alpha = 0$，$\tau_\alpha = 0$

#### 胡克定律（Hooke's Law）

$$\sigma = E\varepsilon \qquad \text{或} \qquad \Delta l = \frac{Nl}{EA}$$

其中 $EA$ 称为**抗拉刚度**（Axial Rigidity）。

#### 横向变形

$$\varepsilon' = -\nu\varepsilon \qquad \nu = \left|\frac{\varepsilon'}{\varepsilon}\right|$$

### 2.3 低碳钢拉伸曲线（$\sigma$-$\varepsilon$ 曲线）四阶段

| 阶段 | 特征点 | 含义 |
|------|--------|------|
| 1. 弹性阶段（Elastic） | $\sigma_p$ 比例极限, $\sigma_e$ 弹性极限 | 满足 Hooke 定律 |
| 2. 屈服阶段（Yielding） | $\sigma_s$（或 $\sigma_{0.2}$）屈服极限 | 出现塑性变形，滑移线 45° |
| 3. 强化阶段（Strengthening） | $\sigma_b$ 强度极限 | 材料抵抗变形能力增强 |
| 4. 颈缩阶段（Necking） | 断裂 | 局部截面急剧缩小 |

### 2.4 塑性与脆性材料

| 类型 | $\delta$ 值 | 代表材料 | 破坏特征 |
|------|------------|----------|----------|
| 塑性材料（Ductile） | $\delta > 5\%$ | 低碳钢、铜、铝合金 | 屈服→强化→颈缩 |
| 脆性材料（Brittle） | $\delta < 5\%$ | 铸铁、玻璃、陶瓷 | 无屈服，直接断裂 |

### 2.5 极限应力、许用应力与安全系数

极限应力 $\sigma_u$：
- 塑性材料：$\sigma_u = \sigma_s$（屈服极限）
- 脆性材料：$\sigma_u = \sigma_b$（强度极限）

许用应力：

$$[\sigma] = \frac{\sigma_u}{n}$$

其中 $n$ 为安全系数（$n_s$ 或 $n_b$）。

**强度条件**：$\sigma_{\max} \leq [\sigma]$

三类问题：
1. 校核强度：$\sigma_{\max} \leq [\sigma]$
2. 设计截面：$A \geq N_{\max}/[\sigma]$
3. 确定许用荷载：$N_{\max} \leq [\sigma]A$

### 2.6 热应力（Thermal Stress）

温度变化引起的变形：

$$\Delta l_T = \alpha_l \cdot \Delta T \cdot l$$

当变形受约束时产生热应力，需用**变形协调条件**求解。

### 2.7 装配应力（Assembly Stress）

因制造误差使超静定结构在装配时产生初应力，解法同超静定问题。

### 2.8 应力集中（Stress Concentration）

$$K = \frac{\sigma_{\max}}{\sigma_{avg}}$$

$K$ 为理论应力集中系数。塑性材料在静载下通常不考虑应力集中，脆性材料必须考虑。

### 2.9 剪切与挤压

**剪切强度条件**：$\tau = Q/A_Q \leq [\tau]$

**挤压强度条件**：$\sigma_{jy} = P_{jy}/A_{jy} \leq [\sigma_{jy}]$

其中 $A_{jy}$ 为挤压面的投影面积。

---

## 第3章 扭转（Torsion）

### 3.1 物理量一览

| 符号 | 名称 | 单位 | 公式 |
|------|------|------|------|
| $T$（或 $M_n$） | 扭矩（Torque） | N·m | 截面法 |
| $m$ | 外力偶矩 | N·m | $m = 9549\frac{P}{n}$ |
| $\tau$ | 切应力（Shearing Stress） | Pa | — |
| $\gamma$ | 切应变（Shearing Strain） | rad | — |
| $\varphi$ | 扭转角（Angle of Twist） | rad | — |
| $\theta$ | 单位长度扭转角 | rad/m | $\theta = d\varphi/dx$ |
| $G$ | 切变模量（Shear Modulus） | Pa | $G = \frac{E}{2(1+\nu)}$ |
| $I_p$（或 $I_t$） | 极惯性矩（Polar Moment of Inertia） | m⁴ | — |
| $W_t$（或 $W_p$） | 抗扭截面系数 | m³ | — |

### 3.2 外力偶矩

$$m = 9549 \frac{P\text{ (kW)}}{n\text{ (r/min)}} \quad \text{（单位：N·m）}$$

### 3.3 薄壁圆筒扭转

切应变与扭转角关系：

$$\gamma = \frac{R\varphi}{L}$$

切应力（因壁薄，$\tau$ 沿壁厚均匀分布）：

$$\tau = \frac{T}{2A_0 t}$$

其中 $A_0$ 是平均半径所围面积，$t$ 为壁厚。

### 3.4 剪切胡克定律

$$\tau = G\gamma$$

$$G = \frac{E}{2(1+\nu)}$$

三个弹性常数 $E$、$G$、$\nu$ 中只有两个独立。

### 3.5 圆轴扭转公式推导

**推导三步法**：

**（1）几何方程（变形关系）**：
$$\gamma_\rho = \rho \frac{d\varphi}{dx}$$

（横截面保持平面，半径仍为直线，间距不变 → $\gamma$ 与 $\rho$ 成正比）

**（2）物理方程（本构关系）**：
$$\tau_\rho = G\gamma_\rho = G\rho\frac{d\varphi}{dx}$$

（剪切胡克定律）

**（3）静力学方程（平衡关系）**：
$$T = \int_A \rho \cdot \tau_\rho \cdot dA = G\frac{d\varphi}{dx}\int_A \rho^2 dA = GI_p\frac{d\varphi}{dx}$$

得：

$$\frac{d\varphi}{dx} = \frac{T}{GI_p}$$

代回得**扭转切应力公式**：

$$\tau_\rho = \frac{T\rho}{I_p}$$

**最大切应力**（在 $\rho = R$ 处）：

$$\tau_{\max} = \frac{TR}{I_p} = \frac{T}{W_t}, \quad W_t = \frac{I_p}{R}$$

### 3.6 圆形截面的 $I_p$ 和 $W_t$

| 截面类型 | $I_p$（精确/近似） | $W_t$（精确/近似） |
|----------|-------------------|---------------------|
| 实心圆 | $I_p = \frac{\pi D^4}{32} \approx 0.1D^4$ | $W_t = \frac{\pi D^3}{16} \approx 0.2D^3$ |
| 空心圆 | $I_p = \frac{\pi D^4}{32}(1-\alpha^4) \approx 0.1D^4(1-\alpha^4)$ | $W_t = \frac{\pi D^3}{16}(1-\alpha^4) \approx 0.2D^3(1-\alpha^4)$ |

其中 $\alpha = d/D$（内径/外径）。

### 3.7 圆轴扭转的强度与刚度条件

**强度条件**：
$$\tau_{\max} = \frac{T_{\max}}{W_t} \leq [\tau]$$

**刚度条件**：
$$\theta_{\max} = \frac{T_{\max}}{GI_p} \times \frac{180°}{\pi} \leq [\theta] \text{（°/m）}$$

### 3.8 扭转角计算

$$\varphi = \int_l \frac{T}{GI_p}dx = \frac{Tl}{GI_p} \quad (\text{等截面等扭矩时})$$

**阶梯轴**：$\varphi = \sum \frac{T_i l_i}{G I_{pi}}$

### 3.9 密圈螺旋弹簧

**弹簧指数（旋绕比）**：$C = D/d$（$D$ 为簧圈平均直径，$d$ 为簧丝直径）

**最大切应力**（精确公式）：
$$\tau_{\max} = \frac{8DP}{\pi d^3}\left(\frac{4C-1}{4C-4} + \frac{0.615}{C}\right)$$

近似公式（$C$ 较大时）：
$$\tau_{\max} \approx \frac{8DP}{\pi d^3}$$

**弹簧位移（伸长/缩短量）**：
$$\lambda = \frac{64PR^3n}{Gd^4} = \frac{P}{K}$$

其中 $n$ 为有效圈数，$K$ 为弹簧刚度。

### 3.10 非圆截面杆的自由扭转

#### 矩形截面

**最大切应力**（在长边中点）：
$$\tau_{\max} = \frac{T}{\alpha h b^2}$$

**单位长度扭转角**：
$$\theta = \frac{T}{G\beta h b^3} = \frac{T}{GI_t}$$

其中 $I_t = \beta h b^3$（相当极惯性矩），$h$ 为长边，$b$ 为短边。

系数 $\alpha$、$\beta$ 由 $h/b$ 比值查表。

当 $h/b > 10$（狭长矩形）时：$\alpha = \beta \approx 1/3$，则：
$$\tau_{\max} = \frac{T}{\frac{1}{3}h b^2}, \quad \theta = \frac{T}{G\frac{1}{3}h b^3}$$

> **注意**：$\tau_{\max} = \tau_1$（长边中点），短边中点的切应力 $\tau_2 = \nu\tau_{\max}$（$\nu$ 查表）。

### 3.11 薄壁杆件的自由扭转

#### 开口薄壁截面
$$\tau_i = \frac{T t_i}{I_t}, \quad I_t = \sum \frac{h_i t_i^3}{3}$$

扭转角相同：$\varphi = \varphi_1 = \varphi_2 = \cdots$

扭矩按刚度分配：$T_i = \frac{I_{ti}}{I_t}T$

#### 闭口薄壁截面
$$\tau = \frac{T}{2\Omega t_{\min}}$$

$$\theta = \frac{T}{4G\Omega^2}\oint \frac{ds}{t}$$

其中 $\Omega$ 为截面中线所围面积。

---

## 第4章 弯曲内力（Bending — Internal Forces）

### 4.1 物理量

| 符号 | 名称 | 单位 |
|------|------|------|
| $Q(x)$（或 $F_S$） | 剪力（Shearing Force） | N |
| $M(x)$ | 弯矩（Bending Moment） | N·m |
| $q(x)$ | 分布荷载集度 | N/m |

### 4.2 梁的分类

- **简支梁**（Simple Beam）
- **外伸梁**（Beam with an Overhang）
- **悬臂梁**（Cantilever Beam）
- **超静定梁**（Statically Indeterminate Beam）

### 4.3 剪力、弯矩与分布荷载的微分关系

$$\frac{dQ(x)}{dx} = q(x)$$

$$\frac{dM(x)}{dx} = Q(x)$$

$$\frac{d^2M(x)}{dx^2} = q(x)$$

**由此可得剪力图和弯矩图的规律**：
- $q=0$ 段：$Q$ = 常数（水平线），$M$ = 线性（斜线）
- $q=$ 常数段：$Q$ = 线性，$M$ = 二次抛物线
- $Q=0$ 处：$M$ 取极值
- 集中力处：$Q$ 图突变，$M$ 图转折
- 集中力偶处：$Q$ 图无变化，$M$ 图突变

### 4.4 叠加原理

当各参数与外力成线性关系（满足胡克定律）时：
$$Q(P_1, P_2, \ldots, P_n) = \sum Q_i(P_i)$$
$$M(P_1, P_2, \ldots, P_n) = \sum M_i(P_i)$$

---

## 第5章 弯曲应力（Bending Stresses）

### 5.1 基本概念

- **纯弯曲（Pure Bending）**：截面上只有弯矩无剪力
- **横力弯曲（Nonuniform Bending）**：截面上同时有弯矩和剪力
- **中性层（Neutral Layer）**：梁内既不伸长也不缩短的一层
- **中性轴（Neutral Axis）**：中性层与横截面的交线，过形心

### 5.2 纯弯曲的两个基本假设

1. **平截面假设**：变形前为平面的横截面，变形后仍保持为平面，仅绕中性轴旋转一个角度
2. **纵向纤维间无正应力**：各纵向纤维只受单向拉伸或压缩

### 5.3 纯弯曲正应力公式推导

**（1）几何方程**：

由平截面假设，距中性层 $y$ 处的应变：
$$\varepsilon_x = \frac{y}{\rho}$$

**（2）物理方程**：

由单向胡克定律：
$$\sigma_x = E\varepsilon_x = E\frac{y}{\rho}$$

**（3）静力学方程**：

$$\sum F_x = 0: \int_A \sigma_x dA = \frac{E}{\rho}\int_A y dA = \frac{E}{\rho}S_z = 0 \quad \Rightarrow \quad S_z = 0$$

→ 中性轴（$z$ 轴）过截面形心

$$\sum M_y = 0: \int_A z\sigma_x dA = \frac{E}{\rho}\int_A yz dA = \frac{E}{\rho}I_{yz} = 0 \quad \Rightarrow \quad I_{yz} = 0$$

→ $y$、$z$ 轴为主惯性轴（对纯弯曲，荷载在主轴平面内）

$$\sum M_z = M: \int_A y\sigma_x dA = \frac{E}{\rho}\int_A y^2 dA = \frac{E}{\rho}I_z = M$$

### 5.4 纯弯曲正应力公式

**曲率**：
$$\frac{1}{\rho} = \frac{M}{EI_z}$$

**正应力**（代回物理方程）：
$$\sigma = \frac{My}{I_z}$$

$EI_z$ 称为**抗弯刚度**（Flexural Rigidity）。

**符号规则**：以中性轴为界，一侧受拉（正），另一侧受压（负）。

### 5.5 横力弯曲正应力

横力弯曲时，上述公式仍近似成立（当 $L/h \geq 5$ 时误差可忽略）：

$$\sigma = \frac{M(x)y}{I_z}$$

**最大正应力**：
$$\sigma_{\max} = \frac{M_{\max} \cdot y_{\max}}{I_z} = \frac{M_{\max}}{W_z}$$

其中 $W_z = I_z / y_{\max}$ 为**抗弯截面系数**。

### 5.6 常用截面的 $I_z$ 和 $W_z$

| 截面形状 | $I_z$ | $W_z$ |
|----------|-------|-------|
| 矩形 $b \times h$ | $\frac{bh^3}{12}$ | $\frac{bh^2}{6}$ |
| 实心圆 $D$ | $\frac{\pi D^4}{64}$ | $\frac{\pi D^3}{32}$ |
| 空心圆 $D, d$ | $\frac{\pi D^4}{64}(1-\alpha^4)$ | $\frac{\pi D^3}{32}(1-\alpha^4)$ |
| 工字形 | 查表 | 查表 |

### 5.7 弯曲切应力

#### 矩形截面梁（两个假设）

1. 横截面上各点切应力方向均平行于剪力 $Q$
2. 距中性轴等距离处切应力相等

**推导**（取 $dx$ 微段，水平方向力平衡）：

$$\tau(y) = \frac{Q S_z^*}{b I_z}$$

其中 $S_z^*$ 是距中性轴 $y$ 处外侧部分面积对 $z$ 轴的**静矩**。

**矩形截面最大切应力**（在中性轴处）：
$$\tau_{\max} = \frac{3Q}{2A} = \frac{3}{2}\tau_{avg}$$

#### 常用截面最大切应力

| 截面 | $\tau_{\max}$ |
|------|---------------|
| 矩形 | $\frac{3Q}{2A}$ |
| 工字形 | $\approx \frac{Q}{A_f}$（$A_f$ 为腹板面积） |
| 圆形 | $\frac{4Q}{3A}$ |
| 薄壁圆环 | $2\frac{Q}{A}$ |

### 5.8 弯曲强度条件

**正应力强度条件**：
$$\sigma_{\max} = \frac{M_{\max}}{W_z} \leq [\sigma]$$

**切应力强度条件**：
$$\tau_{\max} = \frac{Q_{\max} S_{z,\max}^*}{b I_z} \leq [\tau]$$

**需校核切应力的情况**：
1. 短梁（跨度小，$Q$ 大 $M$ 小）
2. 铆接/焊接组合截面（腹板较薄）
3. 胶合梁（需校核胶合面）

### 5.9 提高弯曲强度的措施

- 采用合理截面：工字形 > 矩形 > 圆形（增大 $W/A$ 比）
- 采用变截面梁（等强度梁）
- 改善受力方式（分散集中力，合理安排支座）

---

## 附录 截面的几何性质

### A.1 静矩与形心

**静矩（Static Moment）**：
$$S_z = \int_A y dA, \quad S_y = \int_A z dA$$

**形心（Centroid）**：
$$\bar{y} = \frac{S_z}{A} = \frac{\int_A y dA}{A}, \quad \bar{z} = \frac{S_y}{A} = \frac{\int_A z dA}{A}$$

**组合截面**：
$$S_z = \sum A_i \bar{y}_i, \quad S_y = \sum A_i \bar{z}_i$$

### A.2 惯性矩与惯性积

**惯性矩（Moment of Inertia）**：
$$I_z = \int_A y^2 dA, \quad I_y = \int_A z^2 dA$$

**惯性积（Product of Inertia）**：
$$I_{yz} = \int_A yz dA$$

**惯性半径（Radius of Gyration）**：
$$i_z = \sqrt{I_z/A}, \quad i_y = \sqrt{I_y/A}$$

### A.3 平行移轴定理（Parallel Axis Theorem）

若 $y_c$、$z_c$ 过形心：
$$I_{z1} = I_{zc} + a^2 A$$
$$I_{y1} = I_{yc} + b^2 A$$
$$I_{y1z1} = I_{yc zc} + abA$$

> 移轴后惯性矩 ≥ 形心轴惯性矩

### A.4 转轴定理（Rotation Axis Theorem）

$$I_{y1} = \frac{I_y + I_z}{2} + \frac{I_y - I_z}{2}\cos 2\theta - I_{yz}\sin 2\theta$$

$$I_{z1} = \frac{I_y + I_z}{2} - \frac{I_y - I_z}{2}\cos 2\theta + I_{yz}\sin 2\theta$$

$$I_{y1z1} = \frac{I_y - I_z}{2}\sin 2\theta + I_{yz}\cos 2\theta$$

**主惯性轴**：$I_{yz} = 0$ 的轴，主惯性矩为极值。

**主惯性轴方位**：
$$\tan 2\theta_0 = -\frac{2I_{yz}}{I_y - I_z}$$

---

## 第6章 弯曲变形（Beam Deflections）

### 6.1 基本概念

| 符号 | 名称 | 含义 |
|------|------|------|
| $y$（或 $w$、$v$） | 挠度（Deflection） | 横截面形心垂直于轴线方向的位移 |
| $\theta$ | 转角（Angle of Rotation） | 横截面绕中性轴转过的角度 |

### 6.2 挠曲线近似微分方程

**精确曲率**：
$$\frac{1}{\rho(x)} = \pm\frac{\frac{d^2y}{dx^2}}{\left[1 + \left(\frac{dy}{dx}\right)^2\right]^{3/2}}$$

**小变形假设下** $\frac{dy}{dx} \ll 1$，简化为：
$$\frac{1}{\rho(x)} \approx \pm\frac{d^2y}{dx^2}$$

结合曲率公式 $\frac{1}{\rho} = \frac{M}{EI}$，得：

$$EI \frac{d^2y}{dx^2} = M(x)$$

符号规则：$y$ 轴向上为正时取正号，向下为正时取负号。

### 6.3 积分法

一次积分（转角方程）：
$$EI\theta = EI\frac{dy}{dx} = \int M(x)dx + C$$

二次积分（挠度方程）：
$$EIy = \iint M(x)dx dx + Cx + D$$

### 6.4 边界条件与连续性条件

**边界条件**：

| 支座类型 | 条件 |
|----------|------|
| 固定端 | $y = 0,\ \theta = 0$ |
| 铰支座 | $y = 0$（$M=0$ 自然满足） |

**连续性条件**：在分段处，左右两段的挠度和转角相等：
$$y_1|_{x=a} = y_2|_{x=a}, \quad \theta_1|_{x=a} = \theta_2|_{x=a}$$

### 6.5 叠加法（Method of Superposition）

多个荷载作用下梁的变形 = 各荷载单独作用下变形的代数和（线性系统）。

常用简单梁的挠度和转角应**熟记**（见教材附表）。

---

## 第7章 应力状态与强度理论（Stress State & Strength Theories）

### 7.1 基本概念

| 概念 | 定义 |
|------|------|
| **主平面（Principal Plane）** | 切应力为零的平面 |
| **主应力（Principal Stress）** | 主平面上的正应力 |
| **单向应力状态** | 只有一个主应力非零 |
| **二向/平面应力状态** | 两个主应力非零 |
| **三向/空间应力状态** | 三个主应力均非零 |

约定：$\sigma_1 \geq \sigma_2 \geq \sigma_3$（代数值）

### 7.2 平面应力状态 — 解析法

#### 斜截面应力公式（方位角 $\alpha$ 从 $x$ 轴量起）

$$\sigma_\alpha = \frac{\sigma_x + \sigma_y}{2} + \frac{\sigma_x - \sigma_y}{2}\cos 2\alpha - \tau_{xy}\sin 2\alpha$$

$$\tau_\alpha = \frac{\sigma_x - \sigma_y}{2}\sin 2\alpha + \tau_{xy}\cos 2\alpha$$

#### 主应力

$$\sigma_{\max \atop \min} = \frac{\sigma_x + \sigma_y}{2} \pm \sqrt{\left(\frac{\sigma_x - \sigma_y}{2}\right)^2 + \tau_{xy}^2}$$

**主方向**：
$$\tan 2\alpha_0 = -\frac{2\tau_{xy}}{\sigma_x - \sigma_y}$$

#### 极值切应力

$$\tau_{\max \atop \min} = \pm\sqrt{\left(\frac{\sigma_x - \sigma_y}{2}\right)^2 + \tau_{xy}^2}$$

**方位关系**：$\alpha_1 = \alpha_0 + 45°$

#### 切应力互等定理（Theorem of Conjugate Shearing Stress）

$$\tau_{xy} = \tau_{yx}$$

### 7.3 平面应力状态 — 应力圆（Mohr's Circle）

圆心：$C\left(\frac{\sigma_x + \sigma_y}{2},\ 0\right)$

半径：$R = \sqrt{\left(\frac{\sigma_x - \sigma_y}{2}\right)^2 + \tau_{xy}^2}$

### 7.4 三向应力状态

#### 斜截面应力

设截面法线方向余弦为 $l$、$m$、$n$：

$$\sigma_n = \sigma_x l^2 + \sigma_y m^2 + \sigma_z n^2 + 2\tau_{xy}lm + 2\tau_{yz}mn + 2\tau_{zx}nl$$

$$\tau_n = \sqrt{S_x^2 + S_y^2 + S_z^2 - \sigma_n^2}$$

#### 主应力 — 特征方程

$$\begin{vmatrix} \sigma - \sigma_0 & \tau_{xy} & \tau_{xz} \\ \tau_{yx} & \sigma_y - \sigma_0 & \tau_{yz} \\ \tau_{zx} & \tau_{zy} & \sigma_z - \sigma_0 \end{vmatrix} = 0$$

展开后三个实根即 $\sigma_1$、$\sigma_2$、$\sigma_3$。

#### 三向应力圆

最大切应力：
$$\tau_{\max} = \frac{\sigma_1 - \sigma_3}{2}$$

（作用于与 $\sigma_1$、$\sigma_3$ 所在平面成 45° 的平面上）

### 7.5 广义胡克定律（Generalized Hooke's Law）

$$\varepsilon_x = \frac{1}{E}[\sigma_x - \nu(\sigma_y + \sigma_z)]$$

$$\varepsilon_y = \frac{1}{E}[\sigma_y - \nu(\sigma_x + \sigma_z)]$$

$$\varepsilon_z = \frac{1}{E}[\sigma_z - \nu(\sigma_x + \sigma_y)]$$

$$\gamma_{xy} = \frac{\tau_{xy}}{G},\ \gamma_{yz} = \frac{\tau_{yz}}{G},\ \gamma_{zx} = \frac{\tau_{zx}}{G}$$

**主应变形式**：
$$\varepsilon_1 = \frac{1}{E}[\sigma_1 - \nu(\sigma_2 + \sigma_3)]$$
$$\varepsilon_2 = \frac{1}{E}[\sigma_2 - \nu(\sigma_3 + \sigma_1)]$$
$$\varepsilon_3 = \frac{1}{E}[\sigma_3 - \nu(\sigma_1 + \sigma_2)]$$

#### 什么时候必须用广义胡克定律？什么时候不需要？

**核心区别**：广义胡克定律与简单胡克定律（$\sigma = E\varepsilon$）的根本不同在于——广义胡克定律考虑了**各方向应力通过泊松比 $\nu$ 相互耦合**对变形的影响。

---

##### 一、必须使用广义胡克定律的场景

**场景1：已知复杂应力状态，求某方向的应变（或变形）**

> 当一个点处于**二向或三向应力状态**时，求任意方向的应变，必须用广义胡克定律。

例题类型：

- *已知 $\sigma_x$、$\sigma_y$、$\tau_{xy}$（平面应力），求 $x$ 方向的线应变 $\varepsilon_x$*
- *已知圆筒受内压（轴向应力 + 环向应力），求轴向应变*

此时：$\varepsilon_x = \frac{1}{E}[\sigma_x - \nu\sigma_y] \neq \sigma_x/E$

若误用简单胡克定律 $\varepsilon_x = \sigma_x/E$，忽略了 $-\nu\sigma_y$ 项，**结果会错**。

**场景2：应变片/应变花（Strain Rosette）测应力**

> 已知测得的三个方向的线应变 $\varepsilon_a$、$\varepsilon_b$、$\varepsilon_c$，反求 $\sigma_x$、$\sigma_y$、$\tau_{xy}$。

例题类型：

- *45° 应变花贴在构件表面，测得三个方向的应变值，求主应力和主方向*

解题步骤：
1. 用应变转换公式或广义胡克定律建立 $\varepsilon_a, \varepsilon_b, \varepsilon_c$ 与 $\sigma_x, \sigma_y, \tau_{xy}$ 的关系
2. 解出 $\sigma_x, \sigma_y, \tau_{xy}$
3. 再用应力状态公式求主应力

**场景3：体积应变 / 体积变化问题**

> 求构件在三向应力作用下的体积变化率。

公式：$\theta = \varepsilon_1 + \varepsilon_2 + \varepsilon_3 = \frac{1-2\nu}{E}(\sigma_1 + \sigma_2 + \sigma_3)$

**场景4：判断第二强度理论的相当应力**

第二强度理论以最大拉应变 $\varepsilon_{\max}$ 为依据：

$$\sigma_{r2} = \sigma_1 - \nu(\sigma_2 + \sigma_3)$$

这里直接用了广义胡克定律的形式。

**场景5：已知某方向应变受限（$\varepsilon = 0$），求约束应力**

> 例如：刚性模具中的试件受单向压缩，但侧向变形被约束（$\varepsilon_y = \varepsilon_z = 0$），求三个方向的应力。

由 $\varepsilon_y = \frac{1}{E}[\sigma_y - \nu(\sigma_x + \sigma_z)] = 0$ 推出约束应力。

**场景6：刚度矩阵 / 柔度矩阵计算（复合材料力学 / 有限元基础）**

广义胡克定律以矩阵形式表示为应力-应变关系的本构方程。

---

##### 二、不需要广义胡克定律的场景

**场景1：单向应力状态的问题**

> 拉压杆的应力/变形计算、纯弯曲（纵向纤维单向受力）

只需 $\sigma = E\varepsilon$ 或 $\Delta l = Nl/EA$。

**场景2：弯曲正应力公式的推导和使用**

弯曲正应力公式 $\sigma = My/I_z$ 的推导中，第二步"物理方程"用了 $\sigma = E\varepsilon$（单向应力假设），因为弯曲时纵向纤维之间无挤压（假设2），每个纤维处于**单向拉压状态**。

**场景3：扭转切应力的计算**

扭转只涉及切应力与切应变的关系 $\tau = G\gamma$，属于纯剪切状态，不涉及正应力方向的耦合。

**场景4：用强度理论校核时（第三、第四强度理论）**

直接用相当应力与 $[\sigma]$ 比较：

- $\sigma_{r3} = \sigma_1 - \sigma_3$
- $\sigma_{r4} = \sqrt{\frac{1}{2}[(\sigma_1-\sigma_2)^2 + (\sigma_2-\sigma_3)^2 + (\sigma_3-\sigma_1)^2]}$

不需要先算应变。

**场景5：超静定拉压问题（变形协调法）**

用变形协调条件 $\Delta l_1 = \Delta l_2$ 加 Hooke 定律 $\Delta l = Nl/EA$ 即可，不需要广义胡克定律。

---

##### 三、判断流程图

```
已知应力求变形/应变？
├── 是单向应力状态？ → 用 σ = Eε 或 Δl = Nl/EA 即可
├── 是多向应力状态？ → 必须用广义胡克定律
│   ├── 已知应力求应变 → 直接代入 ε_x = [σ_x - ν(σ_y + σ_z)]/E
│   ├── 已知应变求应力 → 反解上述方程组
│   └── 求体积应变 → θ = (1-2ν)(σ₁+σ₂+σ₃)/E
└── 强度校核？
    ├── 第三/第四强度理论 → 不需要胡克定律，直接用 σ_r
    └── 第二强度理论 → 需要广义胡克定律（ε_max → σ_r₂）
```

---

##### 四、一个决定性判据

> **只要问题的背景是"多方向同时有正应力，且我关心的是某个方向的变形/应变"，就必须用广义胡克定律。**
>
> 因为其他方向的应力会通过泊松效应影响这个方向的变形。忽略它，就是忽略了 $\nu$ 带来的耦合项。

### 7.6 体积应变

$$\theta = \varepsilon_1 + \varepsilon_2 + \varepsilon_3 = \frac{1-2\nu}{E}(\sigma_1 + \sigma_2 + \sigma_3)$$

**平均应力**：$\sigma_m = \frac{1}{3}(\sigma_1 + \sigma_2 + \sigma_3)$

**体积模量**：$K = \frac{E}{3(1-2\nu)}$，则 $\theta = \frac{\sigma_m}{K}$

### 7.7 应变能

**应变能密度**（三向应力状态）：
$$u = \frac{1}{2}(\sigma_1\varepsilon_1 + \sigma_2\varepsilon_2 + \sigma_3\varepsilon_3)$$

$$u = \frac{1}{2E}[\sigma_1^2 + \sigma_2^2 + \sigma_3^2 - 2\nu(\sigma_1\sigma_2 + \sigma_2\sigma_3 + \sigma_3\sigma_1)]$$

**体积改变能密度**：
$$u_v = \frac{1-2\nu}{6E}(\sigma_1 + \sigma_2 + \sigma_3)^2$$

**畸变能密度（Distortion Energy）**：
$$u_d = \frac{1+\nu}{6E}[(\sigma_1 - \sigma_2)^2 + (\sigma_2 - \sigma_3)^2 + (\sigma_3 - \sigma_1)^2]$$

### 7.8 四大强度理论

#### 第一强度理论（最大拉应力理论）— 脆性断裂

$$\sigma_{r1} = \sigma_1 \leq [\sigma] = \frac{\sigma_b}{n}$$

适用于：铸铁等脆性材料的拉伸破坏。

#### 第二强度理论（最大拉应变理论）— 脆性断裂

$$\sigma_{r2} = \sigma_1 - \nu(\sigma_2 + \sigma_3) \leq [\sigma] = \frac{\sigma_b}{n}$$

适用于：脆性材料的二向拉伸-压缩等。

#### 第三强度理论（最大切应力理论）— 塑性屈服

$$\sigma_{r3} = \sigma_1 - \sigma_3 \leq [\sigma] = \frac{\sigma_s}{n}$$

适用于：塑性材料的屈服。

#### 第四强度理论（畸变能理论）— 塑性屈服

$$\sigma_{r4} = \sqrt{\frac{1}{2}[(\sigma_1 - \sigma_2)^2 + (\sigma_2 - \sigma_3)^2 + (\sigma_3 - \sigma_1)^2]} \leq [\sigma]$$

**用应力分量表示**：
$$\sigma_{r4} = \sqrt{\sigma_x^2 + \sigma_y^2 + \sigma_z^2 - \sigma_x\sigma_y - \sigma_y\sigma_z - \sigma_z\sigma_x + 3(\tau_{xy}^2 + \tau_{yz}^2 + \tau_{zx}^2)}$$

**平面应力**（$\sigma_z = 0$，$\tau_{xz} = \tau_{yz} = 0$）：
$$\sigma_{r4} = \sqrt{\sigma_x^2 - \sigma_x\sigma_y + \sigma_y^2 + 3\tau_{xy}^2}$$

适用于：塑性材料，与实验结果吻合最好。

#### 莫尔强度理论（Mohr's Theory）

$$\sigma_{rM} = \sigma_1 - \frac{[\sigma_t]}{[\sigma_c]}\sigma_3 \leq [\sigma_t]$$

适用于：拉压强度不同的材料（如铸铁）。

### 7.9 断裂力学初步

**应力强度因子**：$K_I = Y\sigma\sqrt{\pi a}$

**断裂判据**：$K_I \geq K_{IC}$（$K_{IC}$ 为断裂韧性）

---

## 第8章 组合变形（Combined Deformations）

### 8.1 叠加原理的适用条件

- 材料服从胡克定律（线弹性）
- 小变形
- 各变形互不耦合

### 8.2 组合变形分析步骤

1. **外力分析**：将外力向截面形心简化，沿主惯性轴分解
2. **内力分析**：分别作各内力分量的内力图，确定危险截面
3. **应力分析**：在危险截面上叠加各内力对应的应力，确定危险点
4. **强度校核**：根据危险点的应力状态选用合适的强度理论

### 8.3 拉伸/压缩 + 弯曲

**正应力叠加**：
$$\sigma = \frac{N}{A} + \frac{M_z y}{I_z}$$

（如两个平面内都有弯曲，再叠加 $\frac{M_y z}{I_y}$）

**强度条件**：
$$\sigma_{t,\max} = \frac{N}{A} + \frac{M_{\max}}{W_z} \leq [\sigma_t]$$
$$\sigma_{c,\max} = \left|\frac{N}{A} - \frac{M_{\max}}{W_z}\right| \leq [\sigma_c]$$

### 8.4 偏心压缩与截面核心

**偏心压缩的正应力**（压力 $P$ 作用于 $(y_P, z_P)$）：

$$\sigma = -\frac{P}{A} - \frac{P z_P z}{I_y} - \frac{P y_P y}{I_z}$$

**中性轴方程**：
$$1 + \frac{y_P y_0}{i_z^2} + \frac{z_P z_0}{i_y^2} = 0$$

其中 $i_y = \sqrt{I_y/A}$、$i_z = \sqrt{I_z/A}$ 为惯性半径。

**截面核心（Kernel of Section）**：压力作用在核心内时，截面上不出现拉应力。

核心边界点坐标：
$$a_y = -\frac{i_z^2}{y_F}, \quad a_z = -\frac{i_y^2}{z_F}$$

（$y_F$、$z_F$ 为中性轴与截面边界相切时的截距）

### 8.5 弯曲 + 扭转（圆轴）

危险点应力状态：$\sigma = M/W_z$，$\tau = T/W_t$

对圆截面 $W_t = 2W_z$，代入得主应力：

$$\sigma_{1,3} = \frac{\sigma}{2} \pm \sqrt{\left(\frac{\sigma}{2}\right)^2 + \tau^2}$$

**第三强度理论**：
$$\sigma_{r3} = \sqrt{\sigma^2 + 4\tau^2} = \frac{\sqrt{M^2 + T^2}}{W_z} \leq [\sigma]$$

**第四强度理论**：
$$\sigma_{r4} = \sqrt{\sigma^2 + 3\tau^2} = \frac{\sqrt{M^2 + 0.75T^2}}{W_z} \leq [\sigma]$$

---

## 第9章 压杆稳定（Buckling）

### 9.1 基本概念

- **失稳（Buckling）**：细长杆受压时突然发生弯曲而丧失承载能力
- **临界压力 $P_{cr}$**：压杆保持直线平衡形态时能承受的最大压力
- **临界应力 $\sigma_{cr}$**：$\sigma_{cr} = P_{cr}/A$

### 9.2 欧拉公式（Euler's Formula）

$$P_{cr} = \frac{\pi^2 EI}{(\mu l)^2}$$

其中：
- $l$ 为杆长
- $\mu$ 为**长度系数**（与支座约束有关）

| 支座条件 | $\mu$ |
|----------|-------|
| 两端铰支 | 1.0 |
| 一端固定一端自由 | 2.0 |
| 两端固定 | 0.5 |
| 一端固定一端铰支 | 0.7 |

### 9.3 临界应力与柔度

**柔度（长细比，Slenderness Ratio）**：
$$\lambda = \frac{\mu l}{i}, \quad i = \sqrt{I/A}$$

**欧拉临界应力**：
$$\sigma_{cr} = \frac{\pi^2 E}{\lambda^2}$$

（为欧拉双曲线，仅适用于 $\lambda \geq \lambda_p$ 的大柔度杆）

### 9.4 压杆的分类

| 类型 | 柔度范围 | 临界应力公式 | 破坏形式 |
|------|----------|-------------|----------|
| 大柔度杆 | $\lambda \geq \lambda_p$ | $\sigma_{cr} = \frac{\pi^2 E}{\lambda^2}$（欧拉） | 弹性失稳 |
| 中柔度杆 | $\lambda_s \leq \lambda < \lambda_p$ | $\sigma_{cr} = a - b\lambda$（直线经验公式） | 弹塑性失稳 |
| 小柔度杆 | $\lambda < \lambda_s$ | $\sigma_{cr} = \sigma_s$ | 强度破坏 |

其中：
$$\lambda_p = \pi\sqrt{\frac{E}{\sigma_p}}, \quad \lambda_s = \frac{a - \sigma_s}{b}$$

$a$、$b$ 为材料常数（查表）。

### 9.5 稳定校核

$$P \leq \frac{P_{cr}}{n_{st}} \quad \text{或} \quad \sigma \leq \frac{\sigma_{cr}}{n_{st}} = [\sigma_{st}]$$

**折减系数法**：$\sigma = P/A \leq \varphi[\sigma]$

其中 $\varphi$ 为折减系数（< 1，由 $\lambda$ 查表）。

---

## 第10章 动荷载（Dynamic Load）

### 10.1 动荷系数

$$K_d = \frac{\text{动态响应}}{\text{静态响应}}$$

$$\delta_d = K_d \delta_{st}, \quad \sigma_d = K_d \sigma_{st}$$

### 10.2 匀加速上升/下降

$$K_d = 1 + \frac{a}{g}$$

### 10.3 冲击荷载（Impact Load）

**垂直冲击**：
$$K_d = 1 + \sqrt{1 + \frac{2T_0}{W\delta_{st}}}$$

其中 $T_0$ 为冲击初始动能，$W$ 为冲击物重量，$\delta_{st}$ 为静位移。

- 若冲击物从高度 $h$ 自由落下（$T_0 = Wh$）：
  $$K_d = 1 + \sqrt{1 + \frac{2h}{\delta_{st}}}$$

- 若突加荷载（$h = 0$）：$K_d = 2$

**水平冲击**：
$$K_d = \sqrt{\frac{v^2}{g\delta_{st}}}$$

---

## 第11章 交变应力（Alternating Stresses / Fatigue）

### 11.1 基本参数

| 参数 | 公式 |
|------|------|
| 循环特性 $r$ | $r = \sigma_{\min}/\sigma_{\max}$ |
| 平均应力 $\sigma_m$ | $\sigma_m = \frac{\sigma_{\max} + \sigma_{\min}}{2}$ |
| 应力幅 $\sigma_a$ | $\sigma_a = \frac{\sigma_{\max} - \sigma_{\min}}{2}$ |

**特殊循环**：
- **对称循环**：$r = -1$，$\sigma_m = 0$
- **脉动循环**：$r = 0$，$\sigma_a = \sigma_m = \sigma_{\max}/2$
- **静载**：$r = 1$，$\sigma_a = 0$

### 11.2 疲劳破坏特点

- 裂纹萌生（Crack Nucleation）→ 扩展 → 断裂
- 破坏时应力远低于 $\sigma_b$，甚至低于 $\sigma_s$
- 断口分光滑区（扩展）和粗糙区（瞬时断裂）
- 无明显塑性变形（脆性断裂特征）

### 11.3 影响疲劳极限的因素

构件的持久极限（对称循环）：

$$\sigma_{-1}^0 = \frac{\varepsilon_\sigma \beta_\sigma}{K_\sigma}\sigma_{-1}$$

$$\tau_{-1}^0 = \frac{\varepsilon_\tau \beta_\tau}{K_\tau}\tau_{-1}$$

| 系数 | 名称 | 含义 |
|------|------|------|
| $K_\sigma$（$K_\tau$） | 有效应力集中系数 | 应力集中使持久极限降低 |
| $\varepsilon_\sigma$（$\varepsilon_\tau$） | 尺寸系数 | 尺寸越大持久极限越低 |
| $\beta_\sigma$（$\beta_\tau$） | 表面质量系数 | 表面越粗糙持久极限越低 |

### 11.4 非对称循环下的强度条件

$$n_\sigma = \frac{\sigma_{-1}}{\frac{K_\sigma}{\varepsilon_\sigma\beta_\sigma}\sigma_a + \psi_\sigma\sigma_m} \geq n$$

$$n_\tau = \frac{\tau_{-1}}{\frac{K_\tau}{\varepsilon_\tau\beta_\tau}\tau_a + \psi_\tau\tau_m} \geq n$$

弯扭组合时：
$$\frac{1}{n^2} = \frac{1}{n_\sigma^2} + \frac{1}{n_\tau^2} \geq \frac{1}{[n]^2}$$

---

## 第13章 能量法（Energy Methods）

### 13.1 应变能公式

#### 基本变形

| 变形形式 | 应变能 |
|----------|--------|
| 拉压 | $V_\varepsilon = \int_l \frac{N^2(x)dx}{2EA}$ |
| 纯剪切 | $v_\varepsilon = \frac{\tau^2}{2G}$（比能） |
| 圆轴扭转 | $V_\varepsilon = \int_l \frac{T^2(x)dx}{2GI_p}$ |
| 纯弯曲 | $V_\varepsilon = \frac{M^2l}{2EI}$ |
| 横力弯曲 | $V_\varepsilon = \int_l \frac{M^2(x)dx}{2EI}$ |

**一般情况**（忽略剪切应变能）：
$$V_\varepsilon = \int_l \frac{N^2 dx}{2EA} + \int_l \frac{M^2 dx}{2EI} + \int_l \frac{T^2 dx}{2GI_p}$$

### 13.2 克拉比隆定理（Clapeyron's Theorem）

对于线弹性结构，外力功 = 应变能：
$$W = V_\varepsilon = \frac{1}{2}P_1\delta_1 + \frac{1}{2}P_2\delta_2 + \frac{1}{2}P_3\delta_3 + \cdots$$

### 13.3 功的互等定理（Reciprocal Theorem）

$$P_1\delta_{12} = P_2\delta_{21}$$

### 13.4 卡氏定理（Castigliano's Theorem）

$$\delta_i = \frac{\partial V_\varepsilon}{\partial P_i}$$

**弯曲**：
$$\delta_i = \int_l \frac{M(x)}{EI}\frac{\partial M(x)}{\partial P_i}dx$$

**桁架**：
$$\delta_j = \sum_{i=1}^n \frac{N_i l_i}{EA_i}\frac{\partial N_i}{\partial P_j}$$

**一般组合变形**：
$$\delta_i = \int_l \frac{N}{EA}\frac{\partial N}{\partial P_i}dx + \int_l \frac{M}{EI}\frac{\partial M}{\partial P_i}dx + \int_l \frac{T}{GI_p}\frac{\partial T}{\partial P_i}dx$$

### 13.5 虚功原理（Virtual Work Principle）

$$\delta W_{\text{ext}} = \delta W_{\text{int}}$$

$$\delta W_{\text{int}} = \int F_N d(\Delta l) + \int M d\theta + \int F_S d\lambda + \int T d\varphi$$

### 13.6 莫尔定理（Mohr's Theorem / 单位荷载法）

$$\Delta = \int_l \frac{\bar{N}N}{EA}dx + \int_l \frac{\bar{M}M}{EI}dx + \int_l \frac{\bar{T}T}{GI_p}dx$$

其中 $\bar{N}$、$\bar{M}$、$\bar{T}$ 为单位力引起的内力。

**桁架**：
$$\Delta = \sum_{i=1}^n \frac{\bar{F}_{Ni}F_{Ni}l_i}{EA_i}$$

### 13.7 图乘法（Vereshchagin's Method）

对等截面直杆（$EI$ = 常数），当 $\bar{M}(x)$ 为线性函数时：

$$\Delta = \frac{1}{EI}\int_l \bar{M}(x)M(x)dx = \frac{\omega M_C}{EI}$$

- $\omega$：$M$ 图的面积
- $M_C$：与 $M$ 图形心对应的 $\bar{M}$ 图纵坐标

**常见图形面积与形心需熟记**（三角形、二次抛物线等）。

---

## 第14章 力法（Force Method）— 超静定结构

### 14.1 基本概念

| 概念 | 含义 |
|------|------|
| 超静定结构 | 约束数 > 独立平衡方程数的结构 |
| 多余约束（Redundant Constraint） | 超出静定所需的约束 |
| 基本体系（Primary Structure） | 解除多余约束后的静定结构 |
| 超静定次数 | = 多余约束数 |

### 14.2 力法正则方程

将多余约束力 $X_1, X_2, \ldots, X_n$ 作为基本未知量：

$$\begin{cases}
\delta_{11}X_1 + \delta_{12}X_2 + \cdots + \delta_{1n}X_n + \Delta_{1P} = 0 \\
\delta_{21}X_1 + \delta_{22}X_2 + \cdots + \delta_{2n}X_n + \Delta_{2P} = 0 \\
\quad\vdots \\
\delta_{n1}X_1 + \delta_{n2}X_2 + \cdots + \delta_{nn}X_n + \Delta_{nP} = 0
\end{cases}$$

其中：
- $\delta_{ij}$：$X_j = 1$ 单独作用时在 $X_i$ 方向引起的位移
- $\Delta_{iP}$：外荷载单独作用时在 $X_i$ 方向引起的位移

**物理意义**：各基本未知量方向上的总位移 = 0（满足原结构约束条件）。

### 14.3 系数与自由项的计算

- $\delta_{ij} = \delta_{ji}$（位移互等定理）
- 用莫尔积分（或图乘法）计算 $\delta_{ij}$ 和 $\Delta_{iP}$

**一次超静定**：
$$\delta_{11}X_1 + \Delta_{1P} = 0 \quad \Rightarrow \quad X_1 = -\frac{\Delta_{1P}}{\delta_{11}}$$

### 14.4 力法解题步骤

1. 确定超静定次数
2. 选择基本体系（合理选择多余约束）
3. 建立力法方程
4. 计算系数 $\delta_{ij}$ 和自由项 $\Delta_{iP}$（图乘法/莫尔积分）
5. 解方程求多余未知力 $X_i$
6. 叠加求内力：$M = M_P + \sum \bar{M}_i X_i$
7. 校核

---

## 第8章补充：曲梁（Curved Beams）

### 中性层曲率半径

对于矩形截面：
$$r = \frac{h}{\ln(R_1/R_2)}$$

对于梯形截面：
$$r = \frac{\frac{1}{2}(b_1+b_2)h}{\frac{b_2R_1 - b_1R_2}{h}\ln\frac{R_2}{R_1} - (b_2-b_1)}$$

其中 $R_1$、$R_2$ 分别为内外边缘到曲率中心的距离。

---

## 附录：核心公式速查表

### 基本变形公式对照

| 变形形式 | 应力公式 | 变形公式 | 刚度 |
|----------|----------|----------|------|
| 拉压 | $\sigma = N/A$ | $\Delta l = Nl/EA$ | $EA$ |
| 扭转 | $\tau = T\rho/I_p$ | $\varphi = Tl/GI_p$ | $GI_p$ |
| 弯曲 | $\sigma = My/I_z$ | $EIy'' = M(x)$ | $EI_z$ |

### 弹性常数关系

$$G = \frac{E}{2(1+\nu)}, \quad K = \frac{E}{3(1-2\nu)}$$

### 强度理论速查

| 理论 | 相当应力 $\sigma_r$ | 适用范围 |
|------|---------------------|----------|
| I（最大拉应力） | $\sigma_1$ | 脆性拉伸 |
| II（最大拉应变） | $\sigma_1 - \nu(\sigma_2 + \sigma_3)$ | 脆性 |
| III（最大切应力） | $\sigma_1 - \sigma_3$ | 塑性（偏安全） |
| IV（畸变能） | $\sqrt{\frac{1}{2}[(\sigma_1-\sigma_2)^2 + (\sigma_2-\sigma_3)^2 + (\sigma_3-\sigma_1)^2]}$ | 塑性（最精确） |
| 莫尔 | $\sigma_1 - \frac{[\sigma_t]}{[\sigma_c]}\sigma_3$ | 拉压异性材料 |

### 矩形截面非圆扭转

$$\tau_{\max} = \frac{T}{\alpha h b^2}, \quad \theta = \frac{T}{G\beta h b^3}$$

$$\tau_{\max} = \tau_1 \quad (\text{长边中点})$$

### 欧拉公式

$$P_{cr} = \frac{\pi^2 EI}{(\mu l)^2}, \quad \sigma_{cr} = \frac{\pi^2 E}{\lambda^2}, \quad \lambda = \frac{\mu l}{i}$$

### 弯扭组合（圆轴）

- 第三强度理论：$\sigma_{r3} = \frac{\sqrt{M^2 + T^2}}{W}$
- 第四强度理论：$\sigma_{r4} = \frac{\sqrt{M^2 + 0.75T^2}}{W}$

---

## 附录：各章必背公式及参数释义

---

### 第2章 拉伸与压缩

| 编号 | 公式 | 参数释义 |
|------|------|----------|
| (2-1) | $\sigma = \dfrac{N}{A}$ | $\sigma$—横截面正应力（拉+ / 压−）；$N$—轴力；$A$—横截面积 |
| (2-2) | $\Delta l = \dfrac{Nl}{EA}$ | $\Delta l$—伸长/缩短量；$l$—杆原长；$E$—弹性模量；$EA$—抗拉刚度 |
| (2-3) | $\sigma = E\varepsilon$ | Hooke定律：应力与应变成正比；$\varepsilon = \Delta l / l$ 为线应变 |
| (2-4) | $\varepsilon' = -\nu\varepsilon$ | 横向应变 $\varepsilon'$ 与纵向应变 $\varepsilon$ 的关系；$\nu$—泊松比 |
| (2-5) | $\sigma_\alpha = \sigma_0\cos^2\alpha$ | 斜截面（与横截面夹角 $\alpha$）上的正应力；$\sigma_0 = N/A$ |
| (2-6) | $\tau_\alpha = \dfrac{\sigma_0}{2}\sin 2\alpha$ | 斜截面上的切应力；$\alpha = 45°$ 时 $\tau_\alpha$ 取最大值 $\sigma_0/2$ |
| (2-7) | $\delta = \dfrac{l_1 - l}{l} \times 100\%$ | 伸长率：$\delta > 5\%$ 塑性材料，$\delta < 5\%$ 脆性材料 |
| (2-8) | $\psi = \dfrac{A - A_1}{A} \times 100\%$ | 断面收缩率 |
| (2-9) | $[\sigma] = \dfrac{\sigma_u}{n}$ | 许用应力 = 极限应力 / 安全系数；塑性：$\sigma_u = \sigma_s$；脆性：$\sigma_u = \sigma_b$ |
| (2-10) | $\Delta l_T = \alpha_l \cdot \Delta T \cdot l$ | 温度变化 $\Delta T$ 引起的自由变形；$\alpha_l$—线膨胀系数 |

---

### 第3章 扭转

| 编号 | 公式 | 参数释义 |
|------|------|----------|
| (3-1) | $m = 9549\dfrac{P}{n}$ | 传动轴外力偶矩（N·m）；$P$—功率（kW）；$n$—转速（r/min） |
| (3-2) | $\tau = \dfrac{T}{2A_0 t}$ | 薄壁圆筒扭转切应力；$T$—扭矩；$A_0$—平均半径围成的面积；$t$—壁厚 |
| (3-3) | $\tau = G\gamma$ | 剪切Hooke定律；$G$—切变模量；$\gamma$—切应变 |
| (3-4) | $G = \dfrac{E}{2(1+\nu)}$ | 三个弹性常数 $E$、$G$、$\nu$ 的关系（只有两个独立） |
| (3-5) | $\tau_\rho = \dfrac{T\rho}{I_p}$ | 圆轴扭转切应力（距圆心 $\rho$ 处）；$I_p$—极惯性矩 |
| (3-6) | $\tau_{\max} = \dfrac{T}{W_t}$ | 最大切应力在圆周边缘；$W_t = I_p/R$—抗扭截面系数 |
| (3-7) | $I_p = \dfrac{\pi D^4}{32} \approx 0.1D^4$ | 实心圆截面极惯性矩 |
| (3-8) | $W_t = \dfrac{\pi D^3}{16} \approx 0.2D^3$ | 实心圆截面抗扭截面系数 |
| (3-9) | $I_p = \dfrac{\pi D^4}{32}(1-\alpha^4)$ | 空心圆截面极惯性矩；$\alpha = d/D$（内径/外径） |
| (3-10) | $\varphi = \dfrac{Tl}{GI_p}$ | 等截面圆轴扭转角（rad）；$GI_p$—抗扭刚度 |
| (3-11) | $\theta = \dfrac{d\varphi}{dx} = \dfrac{T}{GI_p}$ | 单位长度扭转角（rad/m），刚度校核常用 °/m |
| (3-12) | $\tau_{\max} = \dfrac{T}{\alpha h b^2}$ | 矩形截面杆最大切应力（长边中点）；$\alpha$ 由 $h/b$ 查表 |
| (3-13) | $\theta = \dfrac{T}{G\beta h b^3}$ | 矩形截面杆单位长扭转角；$\beta$ 由 $h/b$ 查表 |
| (3-14) | $I_t = \sum \dfrac{h_i t_i^3}{3}$ | 开口薄壁截面相当极惯性矩 |
| (3-15) | $\tau = \dfrac{T}{2\Omega t}$ | 闭口薄壁截面切应力；$\Omega$—截面中线所围面积 |

---

### 第4章 弯曲内力

| 编号 | 公式 | 参数释义 |
|------|------|----------|
| (4-1) | $\dfrac{dQ}{dx} = q(x)$ | 剪力对 $x$ 的导数 = 分布荷载集度 |
| (4-2) | $\dfrac{dM}{dx} = Q(x)$ | 弯矩对 $x$ 的导数 = 剪力 |
| (4-3) | $\dfrac{d^2M}{dx^2} = q(x)$ | 弯矩的二阶导数 = 分布荷载集度（推论） |

> **记忆要点**：$q \xrightarrow{\int} Q \xrightarrow{\int} M$（由荷载积分得剪力，再积分得弯矩）；$q>0$（向上）时 $M$ 图为凹向上抛物线；$Q=0$ 处 $M$ 取极值；集中力使 $Q$ 图突变、$M$ 图转折；集中力偶使 $M$ 图突变。

---

### 第5章 弯曲应力

| 编号 | 公式 | 参数释义 |
|------|------|----------|
| (5-1) | $\dfrac{1}{\rho} = \dfrac{M}{EI_z}$ | 梁弯曲的曲率；$\rho$—曲率半径；$EI_z$—抗弯刚度 |
| (5-2) | $\sigma = \dfrac{My}{I_z}$ | 纯弯曲正应力；$y$—点到中性轴的距离（拉+/压−） |
| (5-3) | $\sigma_{\max} = \dfrac{M_{\max}}{W_z}$ | 最大正应力；$W_z = I_z/y_{\max}$—抗弯截面系数 |
| (5-4) | $I_z = \dfrac{bh^3}{12}$ | 矩形截面（宽 $b$、高 $h$）对形心轴 $z$ 的惯性矩 |
| (5-5) | $W_z = \dfrac{bh^2}{6}$ | 矩形截面抗弯截面系数 |
| (5-6) | $I_z = \dfrac{\pi D^4}{64}$ | 实心圆截面对形心轴的惯性矩 |
| (5-7) | $W_z = \dfrac{\pi D^3}{32}$ | 实心圆截面抗弯截面系数 |
| (5-8) | $\tau = \dfrac{Q S_z^*}{b I_z}$ | 弯曲切应力（矩形截面）；$Q$—剪力；$S_z^*$—计算点外侧面积对中性轴的静矩；$b$—截面宽度 |
| (5-9) | $\tau_{\max} = \dfrac{3Q}{2A}$ | 矩形截面最大切应力（中性轴处） |
| (5-10) | $\tau_{\max} = \dfrac{4Q}{3A}$ | 圆形截面最大切应力 |
| (5-11) | $S_z = \int_A y\,dA = \sum A_i \bar{y}_i$ | 静矩（面积对 $z$ 轴的一次矩） |
| (5-12) | $I_{z1} = I_{zc} + a^2 A$ | 平行移轴定理：$a$ 为两平行轴间距；惯性矩恒以形心轴为最小 |

---

### 第6章 弯曲变形

| 编号 | 公式 | 参数释义 |
|------|------|----------|
| (6-1) | $EI\dfrac{d^2y}{dx^2} = M(x)$ | 挠曲线近似微分方程（小变形，$dy/dx \ll 1$） |
| (6-2) | $EI\theta = \int M(x)dx + C$ | 一次积分得转角 $\theta = dy/dx$ |
| (6-3) | $EIy = \iint M(x)dx\,dx + Cx + D$ | 二次积分得挠度 $y$；$C$、$D$ 由边界条件确定 |

> **常用挠度/转角结论**（建议背诵）：
> - 悬臂梁自由端受集中力 $P$：$y_{\max} = \dfrac{Pl^3}{3EI}$，$\theta_{\max} = \dfrac{Pl^2}{2EI}$
> - 简支梁中点受集中力 $P$：$y_{\max} = \dfrac{Pl^3}{48EI}$，$\theta_A = \theta_B = \dfrac{Pl^2}{16EI}$
> - 简支梁全跨均布荷载 $q$：$y_{\max} = \dfrac{5ql^4}{384EI}$，$\theta_A = \theta_B = \dfrac{ql^3}{24EI}$

---

### 第7章 应力状态与强度理论

| 编号 | 公式 | 参数释义 |
|------|------|----------|
| (7-1) | $\sigma_\alpha = \dfrac{\sigma_x + \sigma_y}{2} + \dfrac{\sigma_x - \sigma_y}{2}\cos 2\alpha - \tau_{xy}\sin 2\alpha$ | 斜截面正应力；$\alpha$—截面法线与 $x$ 轴的夹角 |
| (7-2) | $\tau_\alpha = \dfrac{\sigma_x - \sigma_y}{2}\sin 2\alpha + \tau_{xy}\cos 2\alpha$ | 斜截面切应力 |
| (7-3) | $\sigma_{1,3} = \dfrac{\sigma_x + \sigma_y}{2} \pm \sqrt{\left(\dfrac{\sigma_x - \sigma_y}{2}\right)^2 + \tau_{xy}^2}$ | 主应力（平面应力状态，$\sigma_1 \geq \sigma_3$） |
| (7-4) | $\tan 2\alpha_0 = -\dfrac{2\tau_{xy}}{\sigma_x - \sigma_y}$ | 主应力方向（$\alpha_0$ 对应 $\sigma_{\max}$ 所在平面法线方位） |
| (7-5) | $\tau_{\max} = \sqrt{\left(\dfrac{\sigma_x - \sigma_y}{2}\right)^2 + \tau_{xy}^2}$ | 极值切应力（平面内）；三向中 $\tau_{\max} = (\sigma_1 - \sigma_3)/2$ |
| (7-6) | $\sigma_{r1} = \sigma_1$ | 第一强度理论：最大拉应力理论（脆性断裂） |
| (7-7) | $\sigma_{r2} = \sigma_1 - \nu(\sigma_2 + \sigma_3)$ | 第二强度理论：最大拉应变理论（脆性断裂） |
| (7-8) | $\sigma_{r3} = \sigma_1 - \sigma_3$ | 第三强度理论：最大切应力理论（塑性屈服） |
| (7-9) | $\sigma_{r4} = \sqrt{\frac{1}{2}[(\sigma_1-\sigma_2)^2 + (\sigma_2-\sigma_3)^2 + (\sigma_3-\sigma_1)^2]}$ | 第四强度理论：畸变能理论（塑性屈服，最精确） |
| (7-10) | $\varepsilon_x = \dfrac{1}{E}[\sigma_x - \nu(\sigma_y + \sigma_z)]$ | 广义Hooke定律（$\varepsilon_y$、$\varepsilon_z$ 轮换下标即可） |
| (7-11) | $\theta = \varepsilon_1 + \varepsilon_2 + \varepsilon_3 = \dfrac{1-2\nu}{E}(\sigma_1+\sigma_2+\sigma_3)$ | 体积应变；$\theta > 0$ 体积增大 |
| (7-12) | $u_v = \dfrac{1-2\nu}{6E}(\sigma_1+\sigma_2+\sigma_3)^2$ | 体积改变能密度 |
| (7-13) | $u_d = \dfrac{1+\nu}{6E}[(\sigma_1-\sigma_2)^2 + (\sigma_2-\sigma_3)^2 + (\sigma_3-\sigma_1)^2]$ | 畸变能密度—第四强度理论的能量依据 |

---

### 第8章 组合变形

| 编号 | 公式 | 参数释义 |
|------|------|----------|
| (8-1) | $\sigma = \dfrac{N}{A} \pm \dfrac{M_z y}{I_z}$ | 拉压+弯曲正应力叠加（两弯矩在不同平面时再加 $\pm M_y z/I_y$） |
| (8-2) | $\sigma_{r3} = \dfrac{\sqrt{M^2 + T^2}}{W_z}$ | 圆轴弯扭组合第三强度理论校核；$M$—合成弯矩，$T$—扭矩 |
| (8-3) | $\sigma_{r4} = \dfrac{\sqrt{M^2 + 0.75T^2}}{W_z}$ | 圆轴弯扭组合第四强度理论校核 |
| (8-4) | $1 + \dfrac{y_P y_0}{i_z^2} + \dfrac{z_P z_0}{i_y^2} = 0$ | 偏心压缩的中性轴方程；$(y_P,z_P)$—力作用点；$i = \sqrt{I/A}$—惯性半径 |
| (8-5) | $a_y = -\dfrac{i_z^2}{y_F},\ a_z = -\dfrac{i_y^2}{z_F}$ | 截面核心边界点坐标 |

---

### 第9章 压杆稳定

| 编号 | 公式 | 参数释义 |
|------|------|----------|
| (9-1) | $P_{cr} = \dfrac{\pi^2 EI}{(\mu l)^2}$ | 欧拉临界力；$\mu$—长度系数（铰支=1，固-自=2，固-固=0.5，固-铰=0.7） |
| (9-2) | $\sigma_{cr} = \dfrac{\pi^2 E}{\lambda^2}$ | 欧拉临界应力；$\lambda = \mu l / i$—柔度（长细比）；$i = \sqrt{I/A}$—惯性半径 |
| (9-3) | $\lambda_p = \pi\sqrt{\dfrac{E}{\sigma_p}}$ | 大柔度杆下限（适用欧拉公式的最小柔度） |
| (9-4) | $\sigma_{cr} = a - b\lambda$ | 中柔度杆直线经验公式；$a$、$b$—材料常数（查表） |
| (9-5) | $\sigma_{cr} = \sigma_s$ | 小柔度杆：强度问题，不发生失稳 |

---

### 第10章 动荷载

| 编号 | 公式 | 参数释义 |
|------|------|----------|
| (10-1) | $\sigma_d = K_d\sigma_{st},\ \delta_d = K_d\delta_{st}$ | 动荷系数定义：动态量 = $K_d$ × 静态量 |
| (10-2) | $K_d = 1 + \dfrac{a}{g}$ | 匀加速运动的动荷系数；$a$—加速度 |
| (10-3) | $K_d = 1 + \sqrt{1 + \dfrac{2h}{\delta_{st}}}$ | 自由落体冲击动荷系数；$h$—下落高度；$\delta_{st}$—冲击点静位移 |
| (10-4) | $\delta_{st} = \dfrac{Nl}{EA}\ \text{或}\ \dfrac{Pl^3}{3EI}\ \text{等}$ | 静位移：根据结构形式和受力方式选用对应公式 |

---

### 第11章 交变应力

| 编号 | 公式 | 参数释义 |
|------|------|----------|
| (11-1) | $r = \dfrac{\sigma_{\min}}{\sigma_{\max}}$ | 循环特性：$r=-1$ 对称循环；$r=0$ 脉动循环；$r=1$ 静载 |
| (11-2) | $\sigma_m = \dfrac{\sigma_{\max} + \sigma_{\min}}{2}$ | 平均应力 |
| (11-3) | $\sigma_a = \dfrac{\sigma_{\max} - \sigma_{\min}}{2}$ | 应力幅 |
| (11-4) | $\sigma_{-1}^0 = \dfrac{\varepsilon_\sigma\beta_\sigma}{K_\sigma}\sigma_{-1}$ | 构件对称循环持久极限（考虑应力集中 $K_\sigma$、尺寸 $\varepsilon_\sigma$、表面 $\beta_\sigma$ 影响） |

---

### 第13章 能量法

| 编号 | 公式 | 参数释义 |
|------|------|----------|
| (13-1) | $V_\varepsilon = \int_l \dfrac{N^2 dx}{2EA}$ | 拉压应变能 |
| (13-2) | $V_\varepsilon = \int_l \dfrac{M^2 dx}{2EI}$ | 弯曲应变能 |
| (13-3) | $V_\varepsilon = \int_l \dfrac{T^2 dx}{2GI_p}$ | 扭转应变能 |
| (13-4) | $\delta_i = \dfrac{\partial V_\varepsilon}{\partial P_i}$ | 卡氏定理：应变能对某力求偏导 = 该力对应的位移 |
| (13-5) | $\Delta = \int_l \dfrac{\bar{M}M}{EI}dx + \int_l \dfrac{\bar{N}N}{EA}dx + \int_l \dfrac{\bar{T}T}{GI_p}dx$ | 莫尔定理（单位荷载法）；$\bar{M}$、$\bar{N}$、$\bar{T}$—单位力引起的内力 |
| (13-6) | $\Delta = \dfrac{\omega M_C}{EI}$ | 图乘法（等截面直杆，$\bar{M}$ 线性）；$\omega$—$M$ 图面积；$M_C$—$\omega$ 形心对应 $\bar{M}$ 图纵坐标 |

---

### 第14章 力法

| 编号 | 公式 | 参数释义 |
|------|------|----------|
| (14-1) | $\delta_{11}X_1 + \Delta_{1P} = 0$ | 一次超静定力法方程；$\delta_{11}$—单位力 $X_1=1$ 引起的位移；$\Delta_{1P}$—外荷载引起的位移 |
| (14-2) | $\sum\limits_{j=1}^n \delta_{ij}X_j + \Delta_{iP} = 0$ | $n$ 次超静定力法正则方程（$i=1,2,\ldots,n$） |
| (14-3) | $\delta_{ij} = \delta_{ji}$ | 位移互等定理（方程系数矩阵对称） |
| (14-4) | $M = M_P + \sum \bar{M}_i X_i$ | 最终弯矩 = 外荷载弯矩 + 各多余力引起弯矩的叠加 |

---

## 附录：常用截面几何性质速查表（含积分推导全过程）

> $z$ 轴为截面**水平**形心轴，$y$ 轴为截面**竖直**形心轴（$z$ 通常为弯曲中性轴）。
> 对弯曲：$\sigma = My/I_z$（$y$ 从中性轴垂直量起），用 $I_z$ 和 $W_z$。
> 对扭转：$\tau = T\rho/I_p$，用 $I_p$ 和 $W_t$。

---

### 预备知识：惯性矩的定义

$$I_z = \int_A y^2 \, dA \qquad I_y = \int_A z^2 \, dA \qquad I_p = \int_A \rho^2 \, dA$$

其中 $\rho^2 = y^2 + z^2$，因此 $I_p = I_z + I_y$。

> **思考**：为什么弯曲用 $I_z$ 而扭转用 $I_p$？
> 弯曲正应力公式 $\sigma = My/I_z$ 中，应力沿高度线性分布，力臂是 $y$，所以积分核是 $y^2$。
> 扭转切应力公式 $\tau = T\rho/I_p$ 中，应力沿径向线性分布，力臂是 $\rho$，所以积分核是 $\rho^2$。

---

### 一、矩形截面（$b \times h$）

#### 几何图示

```
           z (中性轴，水平形心轴)
           ↑
           |
     ┌─────┼─────┐  ← y = +h/2 (顶边)
     │     │     │
     │     │  ·  │  ← 微面积带 dA = b · dy
     │  h  │     │
     │     │     │
     └─────┼─────┘  ← y = −h/2 (底边)
           |
     ←—— b ——→
```

> 中性轴 $z$ 过形心，将高度平分为上下各 $h/2$。取水平微条 $dA = b \cdot dy$。

#### 积分推导 $I_z$

$$I_z = \int_A y^2 \, dA = \int_{-h/2}^{h/2} y^2 \cdot (b \, dy) = b \int_{-h/2}^{h/2} y^2 \, dy$$

$$= b \cdot \left[ \frac{y^3}{3} \right]_{-h/2}^{h/2} = b \cdot \left[ \frac{(h/2)^3}{3} - \frac{(-h/2)^3}{3} \right]$$

$$= b \cdot \left[ \frac{h^3}{24} - \left(-\frac{h^3}{24}\right) \right] = b \cdot \frac{h^3}{12}$$

$$\boxed{I_z = \frac{bh^3}{12}}$$

#### 积分推导 $I_y$

取竖直微条 $dA = h \cdot dz$：

$$I_y = \int_A z^2 \, dA = \int_{-b/2}^{b/2} z^2 \cdot (h \, dz) = h \int_{-b/2}^{b/2} z^2 \, dz = \boxed{\frac{hb^3}{12}}$$

#### $W_z$ 的推导

$$W_z = \frac{I_z}{y_{\max}} = \frac{bh^3/12}{h/2} = \boxed{\frac{bh^2}{6}}$$

#### 极惯性矩 $I_p$

$$I_p = I_z + I_y = \frac{bh^3}{12} + \frac{hb^3}{12} = \boxed{\frac{bh}{12}(b^2 + h^2)}$$

#### 结果汇总

| 几何量 | 公式 |
|--------|------|
| $I_z$ | $\dfrac{bh^3}{12}$ |
| $I_y$ | $\dfrac{hb^3}{12}$ |
| $W_z$ | $\dfrac{bh^2}{6}$ |
| $W_y$ | $\dfrac{hb^2}{6}$ |
| $I_p$ | $\dfrac{bh}{12}(b^2 + h^2)$ |
| $i_z$ | $\dfrac{h}{\sqrt{12}} \approx 0.289h$ |

---

### 二、实心圆截面（直径 $D$）

#### 几何图示

```
          z
          ↑
          |
    ╭—————┼—————╮
   ╱      |      ╲
  │       |   ·   │  ← 微环 dA = 2πr·dr，距圆心为 r
  │       |       │     或微条：距 z 轴为 y
   ╲      |      ╱
    ╰—————┼—————╯  ← 半径 R = D/2
          |
```

> **方法一**：用圆环微元积分 $I_p$，再得 $I_z = I_p/2$（最简洁）
> **方法二**：直接用微条积分 $I_z$（如下）

#### 方法一：先求 $I_p$（圆环积分，推荐）

在圆内取半径为 $r$、厚 $dr$ 的薄圆环：$dA = 2\pi r \, dr$。

$$I_p = \int_A \rho^2 \, dA = \int_0^{R} r^2 \cdot (2\pi r \, dr) = 2\pi \int_0^{R} r^3 \, dr$$

$$= 2\pi \cdot \left[ \frac{r^4}{4} \right]_0^{R} = 2\pi \cdot \frac{R^4}{4} = \frac{\pi R^4}{2}$$

代入 $R = D/2$：

$$I_p = \frac{\pi (D/2)^4}{2} = \frac{\pi D^4}{32}$$

由于圆截面的对称性：$I_z = I_y$，且 $I_p = I_z + I_y = 2I_z$。

$$\boxed{I_z = I_y = \frac{I_p}{2} = \frac{\pi D^4}{64}}$$

#### 方法二：直接用微条积分 $I_z$

```
       z
       ↑
  ╭————┼————╮
  │     │  · │ ← 水平微条：y 处，宽 z(y) = 2√(R²−y²)，高 dy
  │  ·  │    │    dA = 2√(R²−y²) · dy
  ╰————┼————╯
```

$$I_z = \int_{-R}^{R} y^2 \cdot \left(2\sqrt{R^2 - y^2}\right) dy$$

令 $y = R\sin\theta$，$dy = R\cos\theta \, d\theta$，$\sqrt{R^2 - y^2} = R\cos\theta$：

$$I_z = \int_{-\pi/2}^{\pi/2} (R^2\sin^2\theta) \cdot (2R\cos\theta) \cdot (R\cos\theta \, d\theta)$$

$$= 2R^4 \int_{-\pi/2}^{\pi/2} \sin^2\theta \cos^2\theta \, d\theta = 2R^4 \int_{-\pi/2}^{\pi/2} \frac{\sin^2 2\theta}{4} d\theta$$

$$= \frac{R^4}{2} \int_{-\pi/2}^{\pi/2} \sin^2 2\theta \, d\theta = \frac{R^4}{2} \cdot \frac{\pi}{2} = \frac{\pi R^4}{4}$$

代入 $R = D/2$：$I_z = \dfrac{\pi(D/2)^4}{4} = \dfrac{\pi D^4}{64}$ ✓

#### $W_z$ 和 $W_t$ 的推导

$$W_z = \frac{I_z}{y_{\max}} = \frac{\pi D^4/64}{D/2} = \boxed{\frac{\pi D^3}{32}}$$

$$W_t = \frac{I_p}{R} = \frac{\pi D^4/32}{D/2} = \boxed{\frac{\pi D^3}{16}}$$

#### 结果汇总

| 几何量 | 精确公式 | 近似值 |
|--------|----------|--------|
| $I_z = I_y$ | $\dfrac{\pi D^4}{64}$ | $\approx 0.05D^4$ |
| $W_z = W_y$ | $\dfrac{\pi D^3}{32}$ | $\approx 0.1D^3$ |
| $I_p$ | $\dfrac{\pi D^4}{32}$ | $\approx 0.1D^4$ |
| $W_t$ | $\dfrac{\pi D^3}{16}$ | $\approx 0.2D^3$ |
| $i$ | $\dfrac{D}{4}$ | — |

> 💡 **重要关系**（仅圆截面成立）：$I_p = 2I_z$，$W_t = 2W_z$

---

### 三、空心圆截面（外径 $D$，内径 $d$，$\alpha = d/D$）

#### 几何图示

```
          ╭——————╮
        ╱ ┌————┐ ╲    外半径 R = D/2
       │  │ ╭╮ │  │   内半径 r = d/2
       │  │ ╰╯ │  │
       │  └————┘  │
        ╲        ╱
          ╰——————╯
```

#### 积分推导（减法原则）

空心圆截面 = 大实心圆截面 − 小实心圆截面

$$I_z = I_{z,\text{大}} - I_{z,\text{小}} = \frac{\pi D^4}{64} - \frac{\pi d^4}{64} = \frac{\pi}{64}(D^4 - d^4)$$

提取 $D^4$ 因子，令 $\alpha = d/D$：

$$\boxed{I_z = \frac{\pi D^4}{64}(1 - \alpha^4)}$$

同理：

$$\boxed{I_p = \frac{\pi D^4}{32}(1 - \alpha^4) \quad W_t = \frac{\pi D^3}{16}(1 - \alpha^4)}$$

#### 结果汇总

| 几何量 | 精确公式 | 近似值 |
|--------|----------|--------|
| $I_z = I_y$ | $\dfrac{\pi D^4}{64}(1-\alpha^4)$ | $\approx 0.05D^4(1-\alpha^4)$ |
| $W_z = W_y$ | $\dfrac{\pi D^3}{32}(1-\alpha^4)$ | $\approx 0.1D^3(1-\alpha^4)$ |
| $I_p$ | $\dfrac{\pi D^4}{32}(1-\alpha^4)$ | $\approx 0.1D^4(1-\alpha^4)$ |
| $W_t$ | $\dfrac{\pi D^3}{16}(1-\alpha^4)$ | $\approx 0.2D^3(1-\alpha^4)$ |

---

### 四、薄壁圆环截面（平均直径 $D_0$，壁厚 $t$，$t \ll D_0$）

#### 几何图示

```
        ╭——————————╮
      ╱            ╲    平均半径 R₀ = D₀/2
     │   ╭══════╮   │
     │   ║  ·   ║   │   横截面为一个薄圆环
     │   ╰══════╯   │
      ╲            ╱
        ╰——————————╯
```

#### 积分推导

由于 $t \ll D_0$，圆环上各点 $\rho \approx R_0$，$dA \approx t \cdot (R_0 d\theta)$。

$$I_p = \int_A \rho^2 \, dA \approx R_0^2 \cdot \int_A dA = R_0^2 \cdot (2\pi R_0 t) = 2\pi R_0^3 t$$

代入 $R_0 = D_0/2$：

$$\boxed{I_p = \frac{\pi D_0^3 t}{4}}$$

由对称性 $I_z = I_p/2$：

$$\boxed{I_z = \frac{\pi D_0^3 t}{8}}$$

#### $W_t$ 的推导

开口薄壁与闭口薄壁扭转公式不同。对于**闭口薄壁圆环**（自由扭转）：

$$\tau = \frac{T}{2\Omega t}, \quad \Omega = \pi R_0^2$$

$$I_p \text{ 的等效用于扭转角：} \quad \theta = \frac{T}{G I_p}$$

#### 结果汇总

| 几何量 | 近似公式（$t \ll D_0$） |
|--------|--------------------------|
| $A$ | $\pi D_0 t$ |
| $I_z = I_y$ | $\dfrac{\pi D_0^3 t}{8}$ |
| $W_z = W_y$ | $\dfrac{\pi D_0^2 t}{4}$ |
| $I_p$ | $\dfrac{\pi D_0^3 t}{4}$ |
| $W_t$ | $\dfrac{\pi D_0^2 t}{2}$ |

---

### 五、三角形截面（底边 $b$，高 $h$，对平行于底边的形心轴）

#### 几何图示

```
                  ← b →
               ╱        ╲
              ╱           ╲    顶点在上，底边在 y = −h/3 处
             ╱      ·      ╲   （形心 C 距底边 h/3）
            ╱       C       ╲
           ╱                ╲
          ╱                  ╲
         └————————————————————┘  ← y = −h/3（底边）
         
         ←—— z（中性轴，过形心平行于底边）——
         
         距中性轴 y 处：微条宽 z(y)，微条高 dy
```

#### 积分推导

设坐标原点在顶点，$y$ 轴向下为正。顶点在 $y=0$，底边在 $y=h$。

在高度 $y$ 处，截面宽度 $z(y) = b \cdot \dfrac{y}{h}$（线性分布）。

形心位置：$\bar{y} = \dfrac{1}{A}\int_0^h y \cdot \dfrac{b y}{h} dy = \dfrac{2}{3}h$

将坐标原点移到形心（距顶点 $2h/3$，距底边 $h/3$）：

$$I_z = \int_A y^2 \, dA = \int_{-h/3}^{2h/3} y^2 \cdot \left( \frac{b}{h}\left(\frac{2h}{3} - y\right) \right) dy$$

> 更简洁的推导：先对顶点轴求 $I$，再用平行移轴：
>
> 对底边的惯性矩：$I_{\text{底}} = \dfrac{bh^3}{12}$（把三角形看成梯形的特例）。
> 对顶点轴：$I_{\text{顶}} = \dfrac{bh^3}{4}$
>
> 形心距顶点 $2h/3$，移轴：$I_z = I_{\text{顶}} - A \cdot (2h/3)^2 = \dfrac{bh^3}{4} - \dfrac{bh}{2} \cdot \dfrac{4h^2}{9}$

$$= \frac{bh^3}{4} - \frac{2bh^3}{9} = \frac{9bh^3 - 8bh^3}{36} = \frac{bh^3}{36}$$

$$\boxed{I_z = \frac{bh^3}{36}}$$

#### 结果汇总

| 几何量 | 公式 |
|--------|------|
| $A$ | $\dfrac{bh}{2}$ |
| $I_z$（对平行于底边的形心轴） | $\dfrac{bh^3}{36}$ |
| 形心到底边 | $\dfrac{h}{3}$ |
| 形心到顶点 | $\dfrac{2h}{3}$ |

---

### 六、工字形截面（翼缘宽 $b$、总高 $h$、腹板厚 $t_w$、翼缘厚 $t_f$）

#### 几何图示

```
     ←—— b ——→
     ┌——————————┐  ← 上翼缘
     │          │     t_f
     │  ┌——┐   │
     │  │  │   │  ← 腹板（宽 t_w）
     │  │  │   │
     │  └——┘   │
     │          │     t_f
     └——————————┘  ← 下翼缘
     ←—— h ——→
```

#### 推导方法（"大矩形 − 两块小矩形"）

将工字形视为：$b \times h$ 大矩形 − $(b - t_w) \times (h - 2t_f)$ 挖空矩形

$$I_z = I_{z,\text{大}} - I_{z,\text{挖}} = \frac{bh^3}{12} - \frac{(b - t_w)(h - 2t_f)^3}{12}$$

$$\boxed{I_z = \frac{bh^3}{12} - \frac{(b-t_w)(h-2t_f)^3}{12}}$$

$$W_z = \frac{I_z}{h/2}$$

对于 $I_y$：翼缘水平方向贡献为主，腹板贡献极小可忽略：

$$I_y \approx 2 \cdot \frac{t_f \cdot b^3}{12}$$

> 精确数值以 GB/T 706 型钢表为准。

---

### 七、平行移轴定理的推导与应用

#### 原理图示

```
     z_c（子图形自身形心轴）
     ↑
     |   ┌————————┐
     |   │ 子图形 │  ← 面积 A
     d   │   · C  │
     |   └————————┘
     ↓
  ——+——————————————— z（整体形心轴）
```

> $z$ 轴与 $z_c$ 轴相距 $d$，已知 $I_{zc}$（对自身形心轴），求 $I_z$。

#### 推导

$$I_z = \int_A y^2 \, dA = \int_A (y_c + d)^2 \, dA$$

$$= \int_A y_c^2 \, dA + 2d\int_A y_c \, dA + d^2\int_A dA$$

第一项 = $I_{zc}$；第二项中 $\int_A y_c \, dA = 0$（$z_c$ 过自身形心，静矩为零）；第三项 = $d^2 A$。

$$\boxed{I_z = I_{zc} + d^2 A}$$

#### 组合截面操作步骤

```
     z_c1       z         z_c2
      ↑         ↑          ↑
      |←— d₁ —→|←—— d₂ ——→|
 ┌————┐            ┌——————┐
 │ A₁ │            │  A₂  │
 │ ·  │            │  ·   │
 └————┘            └——————┘
```

| 步骤 | 操作 |
|------|------|
| 1. | 选参考轴（通常取截面底边），求整体形心位置 $\bar{y} = \dfrac{\sum A_i \bar{y}_i}{\sum A_i}$ |
| 2. | 计算每个子图形对自己形心轴的 $I_{zc,i}$（用前文公式） |
| 3. | $d_i = \bar{y}_i - \bar{y}$，平行移轴：$I_z = \sum\left[I_{zc,i} + A_i \cdot d_i^2\right]$ |
| 4. | $W_z = I_z / y_{\max}$（注意 $y_{\max}$ 是整体形心到最远点的距离） |

---

### 八、计算时最容易出错的对照

| 易错点 | 正确做法 |
|--------|----------|
| 圆截面 $I_z$ 是 $\pi D^4/64$ 还是 $\pi D^4/32$？ | $I_z = \pi D^4/64$，$I_p = \pi D^4/32$（差一倍） |
| $W_z$ 是 $\pi D^3/32$ 还是 $\pi D^3/16$？ | $W_z = \pi D^3/32$（弯曲用），$W_t = \pi D^3/16$（扭转用） |
| 矩形 $I_z = bh^3/12$ 中 $h$ 是什么方向？ | $h$ 是**垂直于中性轴**的尺寸。若梁水平放置、弯曲绕水平轴，$h$ 就是高 |
| 空心截面的 $\alpha$ 是哪两个之比？ | $\alpha = d/D$（内径/外径），$1-\alpha^4$ 不是 $(1-\alpha)^4$ |
| 组合截面：直接加惯性矩行吗？ | **不行**。必须先把所有子图形的 $I$ 移轴到同一根轴后才能相加 |
| 平行移轴后惯性矩变大了还是小了？ | **恒增大**（$I_{z1} = I_{zc} + d^2 A$），形心轴的惯性矩最小 |
| 极惯性矩能否用减法求空心截面？ | 可以：空心圆 $I_p = I_{p,\text{大}} - I_{p,\text{小}}$ |
