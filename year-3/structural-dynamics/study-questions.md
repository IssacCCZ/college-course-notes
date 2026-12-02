# 振动力学 · 学习问答记录

> 本文件用于记录我在学习《振动力学》过程中提出的问题，以及对应的解答。
> 每个问题按「问题 → 解答 → 例子」的结构整理，方便复习和检索。
>
> 公式使用 LaTeX 书写（行内 `$...$`、独立公式 `$$...$$`），可在支持 MathJax/KaTeX 的编辑器中渲染。

---

## 目录

- [使用说明](#使用说明)
- [常用符号约定](#常用符号约定)
- [常用公式速查](#常用公式速查)
- [问答记录](#问答记录)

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
（辅助理解的例子）
```

3. 公式用 LaTeX：行内 `$...$`；独立公式单行 `$$...$$`（整式不换行）；多行推导用 `$$ \begin{aligned}...\end{aligned} $$`，`&` 对齐、`\\` 换行。**禁止在 `$$` 块内使用空行或裸换行**，否则会渲染失败。

---

## 常用符号约定

| 符号 | 含义 |
|------|------|
| $m$ | 质量 |
| $c$ | 阻尼系数 |
| $k$ | 刚度 |
| $x,\ \dot{x},\ \ddot{x}$ | 位移、速度、加速度 |
| $\omega_0$ | 固有（圆）频率，$\omega_0=\sqrt{k/m}$ |
| $C_r$ | 临界阻尼系数，$C_r=2\sqrt{km}=2m\omega_0$ |
| $\xi$ | 阻尼比，$\xi=c/C_r=c/(2\sqrt{km})$（自由振动章节也写作 $\zeta$） |
| $\omega_d$ | 阻尼固有频率，$\omega_d=\omega_0\sqrt{1-\xi^2}$ |
| $\Lambda$ | 对数衰减率，$\Lambda\approx2\pi\xi$ |
| $\omega$ | 激励（圆）频率 |
| $s$ | 频率比，$s=\omega/\omega_0$ |
| $F_0$ | 激励力幅值 |
| $B$ | 静变形，$B=F_0/k$ |
| $\beta$ | 振幅放大因子 |
| $\theta$ | 相位差（响应落后于激励的角度） |
| $Q$ | 品质因子，$Q=1/(2\xi)$ |
| $\bar{X}$ | 复振幅 |
| $H(\omega)$ | 复频响应函数（位移导纳） |
| $Z(\omega)$ | 位移阻抗，$Z(\omega)=k-m\omega^2+i\omega c$ |

---

## 常用公式速查

### 自由振动

$$ \omega_0=\sqrt{\frac{k}{m}} $$

$$ C_r=2\sqrt{km}=2m\omega_0,\qquad \xi=\frac{c}{C_r}=\frac{c}{2\sqrt{km}} $$

$$ \omega_d=\omega_0\sqrt{1-\xi^2} $$

$$ x(t)=A\,e^{-\xi\omega_0 t}\sin(\omega_d t+\varphi) $$

$$ \Lambda=\ln\frac{x_i}{x_{i+1}}\approx 2\pi\xi $$

三种阻尼：$\xi<1$ 欠阻尼（衰减振荡）、$\xi=1$ 临界阻尼（最快回平衡）、$\xi>1$ 过阻尼（非周期蠕动）。

### 简谐力激励的受迫振动（稳态响应）

运动方程

$$ m\ddot{x}+c\dot{x}+kx=F_0\sin(\omega t) $$

$$ B=\frac{F_0}{k},\qquad s=\frac{\omega}{\omega_0} $$

$$ \beta=\frac{1}{\sqrt{(1-s^2)^2+(2\xi s)^2}},\qquad \tan\theta=\frac{2\xi s}{1-s^2} $$

$$ x(t)=B\beta\sin(\omega t-\theta) $$

### 复数法核心

$$ F_0 e^{i\omega t} $$

$$ H(\omega)=\frac{\bar{X}}{F_0}=\frac{1}{k-m\omega^2+i\omega c} $$

$$ \bar{X}=\frac{F_0}{k-m\omega^2+i\omega c}=B\beta\,e^{-i\theta} $$

$$ x(t)=\mathrm{Im}\!\left[\bar{X}e^{i\omega t}\right] $$

### 全响应（过渡阶段）

全响应 = 初始条件响应 + 自由伴随振动 + 强迫响应。前两项为瞬态（以 $\omega_d$ 振动、按 $e^{-\xi\omega_0 t}$ 衰减），最终只剩稳态强迫响应。

### 机械阻抗与导纳

$$ Z(\omega)=k-m\omega^2+i\omega c=\frac{F_0}{\bar{X}},\qquad H(\omega)=\frac{1}{Z(\omega)} $$

### 共振特性

$$ s=1:\quad \beta=\frac{1}{2\xi}=Q,\quad \theta=90^{\circ} $$

$$ Q=\frac{\omega_0}{\Delta\omega},\qquad \xi=\frac{\Delta\omega}{2\omega_0} $$

---

## 问答记录

### [2026-10-13] 简谐激励下受迫振动的复数分析方法

**问题：**
简谐力作用下的单自由度受迫振动，教材用了复数分析方法求解响应，请系统地讲一讲这个方法（为什么用、怎么用、怎么从复振幅回到真实响应）。

**解答：**

**一、为什么用复数法。** 有阻尼单自由度系统简谐激励下的运动方程为

$$ m\ddot{x}+c\dot{x}+kx=F_0\cos(\omega t) $$

直接猜特解 $x_p=X\cos(\omega t-\theta)$ 需展开三角函数并比较 $\sin/\cos$ 系数，繁琐易错。复数法把「三角函数的微分方程」变成「代数方程」。

**二、核心思想：欧拉公式 + 线性叠加。** 由 $e^{i\omega t}=\cos\omega t+i\sin\omega t$ 得 $\cos\omega t=\mathrm{Re}\!\left[e^{i\omega t}\right]$。三点逻辑：

1. 真实激励 $F_0\cos\omega t$ 是复激励 $F_0e^{i\omega t}$ 的实部；
2. 系统线性 → 响应的实部 = 实部激励的响应，即 $\mathrm{Re}\!\left[\text{系统}(F_0e^{i\omega t})\right]=\text{系统}\!\left(\mathrm{Re}\!\left[F_0e^{i\omega t}\right]\right)$；
3. 借道复数域求解，最后取实部回来。

**三、$e^{i\omega t}$ 的好用之处：微分变乘法。**

$$ \frac{d}{dt}e^{i\omega t}=i\omega\,e^{i\omega t},\qquad \frac{d^2}{dt^2}e^{i\omega t}=-\omega^2 e^{i\omega t} $$

**四、推导。** 设复激励 $m\ddot{x}+c\dot{x}+kx=F_0e^{i\omega t}$，设稳态响应 $x=\bar{X}e^{i\omega t}$（$\bar{X}$ 为复振幅），代入得

$$ \dot{x}=i\omega\bar{X}e^{i\omega t},\qquad \ddot{x}=-\omega^2\bar{X}e^{i\omega t} $$

$$ (-m\omega^2+i\omega c+k)\,\bar{X}e^{i\omega t}=F_0e^{i\omega t} $$

约掉公共因子 $e^{i\omega t}$，解出复振幅：

$$ \bar{X}=\frac{F_0}{k-m\omega^2+i\omega c} $$

**五、提取振幅与相位。** 令 $\bar{X}=|\bar{X}|\,e^{-i\theta}$：

$$ |\bar{X}|=\frac{F_0}{\sqrt{(k-m\omega^2)^2+(\omega c)^2}},\qquad \tan\theta=\frac{\omega c}{k-m\omega^2} $$

真实稳态响应 $x(t)=\mathrm{Re}\!\left[\bar{X}e^{i\omega t}\right]=|\bar{X}|\cos(\omega t-\theta)$，幅角取负表示响应落后于激励。

**六、频响函数与机械阻抗。** $H(\omega)=\dfrac{\bar{X}}{F_0}=\dfrac{1}{k-m\omega^2+i\omega c}$，分母 $Z_x(\omega)=k-m\omega^2+i\omega c$ 为**位移阻抗**（力 = 位移阻抗 × 位移，即 $F_0=Z_x\bar{X}$），与电路相量法/复阻抗同源。若取速度、加速度为响应量，则对应速度阻抗、加速度阻抗。

**七、无量纲化。** 令 $\omega_0=\sqrt{k/m}$、$\xi=\dfrac{c}{2m\omega_0}$、$s=\dfrac{\omega}{\omega_0}$，分子分母同除以 $k$：

$$ \bar{X}=\frac{B}{1-s^2+i\,2\xi s} $$

于是放大因子与相位：

$$ \beta=\frac{X}{B}=\frac{1}{\sqrt{(1-s^2)^2+(2\xi s)^2}},\qquad \tan\theta=\frac{2\xi s}{1-s^2} $$

**例子：**
取 $m=1$ kg、$k=100$ N/m、$c=2$ N·s/m，激励 $F(t)=10\cos(5t)$ N。

$\omega_0=10$ rad/s，$\xi=0.1$，$s=0.5$，$B=0.1$ m。

$$ \beta=\frac{1}{\sqrt{0.75^2+0.1^2}}\approx1.322,\qquad X=0.1\times1.322\approx0.132\ \mathrm{m},\qquad \theta=\arctan\frac{0.1}{0.75}\approx7.6^{\circ} $$

稳态响应：$x(t)\approx0.132\cos(5t-7.6^{\circ})\ \mathrm{m}$。

**补充：$\mathrm{Re}\!\left[\bar{X}e^{i\omega t}\right]=|\bar{X}|\cos(\omega t-\theta)$ 的计算过程**

(1) 复振幅极坐标化。记 $a=k-m\omega^2$、$b=\omega c$，$\bar{X}=\dfrac{F_0}{a+ib}$。乘共轭：

$$ \bar{X}=\frac{F_0(a-ib)}{a^2+b^2}=\frac{F_0(k-m\omega^2)}{(k-m\omega^2)^2+(\omega c)^2}-i\,\frac{F_0\,\omega c}{(k-m\omega^2)^2+(\omega c)^2} $$

模 $|\bar{X}|=\dfrac{F_0}{\sqrt{(k-m\omega^2)^2+(\omega c)^2}}$；因虚部为负，幅角为 $-\theta$，$\tan\theta=\dfrac{\omega c}{k-m\omega^2}$。故 $\bar{X}=|\bar{X}|e^{-i\theta}$。

(2) 乘 $e^{i\omega t}$（指数相加）：$\bar{X}e^{i\omega t}=|\bar{X}|e^{i(\omega t-\theta)}$。

(3) 欧拉展开：$=|\bar{X}|\cos(\omega t-\theta)+i|\bar{X}|\sin(\omega t-\theta)$。

(4) 取实部丢 $i\sin$ 项：$\mathrm{Re}\!\left[\bar{X}e^{i\omega t}\right]=|\bar{X}|\cos(\omega t-\theta)$。

(5) 负号含义：$\bar{X}$ 幅角 $-\theta$ 使总相位 $\omega t-\theta$ 比激励少 $\theta$，故响应落后激励 $\theta$。

### [2026-10-13] 复数法中「实虚部分别相等」与「最后取实部」

**问题：** 复数分析法里，是要求实部和虚部都相等吗？最后使用的是实部？

**解答：** 是。复数相等的定义就是实部、虚部分别相等，但复数法**不手动分**，而是用一次复数除法同时解决。

设 $\bar{X}=A+iB$（$A,B$ 实数），代入 $Z\bar{X}=F_0$（$Z=k-m\omega^2+i\omega c$）：

$$ (k-m\omega^2+i\omega c)(A+iB)=\underbrace{(k-m\omega^2)A-\omega c\,B}_{\text{实部}}+i\underbrace{\left[(k-m\omega^2)B+\omega c\,A\right]}_{\text{虚部}}=F_0 $$

因 $F_0$ 纯实数，实虚部分别相等：

$$ (k-m\omega^2)A-\omega c\,B=F_0,\qquad (k-m\omega^2)B+\omega c\,A=0 $$

这正是两个实数方程。但复数法直接 $\bar{X}=\dfrac{F_0}{Z}$ 一步解出 $A,B$，等价且省事——**把解两个实数方程压缩成一次复数除法**。

**取实部的原因：** 复激励 $F_0e^{i\omega t}=F_0\cos\omega t+iF_0\sin\omega t$，实部才是真实激励 $\cos$。线性系统保证「实部激励 → 实部响应」。规则：$\cos$ 激励取实部，$\sin$ 激励取虚部。

### [2026-10-13] 复振幅的两种形式与物理含义

**问题：** $\bar{X}$ 是复数吗？指数形式有物理含义吗？

**解答：** $\bar{X}$ 是复数（复振幅），有两种等价写法：

- 直角坐标（代数形式）：$\bar{X}=A+iB$，$A$ 实部、$B$ 虚部；
- 极坐标（指数形式）：$\bar{X}=|\bar{X}|e^{i\varphi}$，$|\bar{X}|$ 模、$\varphi$ 幅角。

转换：$|\bar{X}|=\sqrt{A^2+B^2}$，$\tan\varphi=B/A$。因本题 $B<0$，$\varphi=-\theta$，故 $\bar{X}=|\bar{X}|e^{-i\theta}$。

**物理含义：**

- 指数形式：模 $|\bar{X}|$ = 稳态**振幅**，幅角 $-\theta$ = **相位差**（响应落后激励 $\theta$）。
- 代数形式：实部 $A$ = 与激励**同相**的分量，虚部 $-B$ = 与激励**差 90°** 的正交分量。

对应关系：$A=\dfrac{F_0(k-m\omega^2)}{(k-m\omega^2)^2+(\omega c)^2}\propto(k-m\omega^2)$（弹性−惯性），$B=-\dfrac{F_0\,\omega c}{(k-m\omega^2)^2+(\omega c)^2}\propto\omega c$（阻尼）。

**三个区段：** $s\to0$ 时 $\theta\to0$、$A\to F_0/k$（弹性主导）；$s=1$ 时 $k-m\omega^2=0$、$A=0$、$\bar{X}$ 纯虚数、$\theta=90^\circ$（阻尼主导，速度与力同相）；$s\to\infty$ 时 $\theta\to180^\circ$（惯性主导，位移与力反相）。

### [2026-10-13] 频响函数与机械阻抗（详细）

**定义：** 简谐激振时复数形式的输入与输出之比。

**位移阻抗（机械阻抗）：** 由 $(k-m\omega^2+i\omega c)\bar{X}=F_0$ 得

$$ Z_x(\omega)=\frac{F_0}{\bar{X}}=k-m\omega^2+i\omega c $$

物理意义：产生单位位移响应所需的力。

**复频响应函数（位移导纳）：**

$$ H(\omega)=\frac{\bar{X}}{F_0}=\frac{1}{k-m\omega^2+i\omega c}=\frac{1}{Z_x(\omega)} $$

单位力幅下的位移响应，与阻抗互为倒数。阻抗大 = 难驱动，导纳大 = 易响应。

**速度/加速度阻抗：** 输出取 $\dot{x}=i\omega\bar{X}e^{i\omega t}$、$\ddot{x}=-\omega^2\bar{X}e^{i\omega t}$：

$$ Z_{\dot{x}}=\frac{Z_x}{i\omega}=c+i\left(m\omega-\frac{k}{\omega}\right),\qquad Z_{\ddot{x}}=\frac{Z_x}{-\omega^2} $$

速度阻抗实部就是阻尼 $c$。

**实虚部与共振：** 无量纲化 $s=\omega/\omega_0$，

$$ H(\omega)=\frac{1}{k}\cdot\frac{1-s^2-i\,2\xi s}{(1-s^2)^2+(2\xi s)^2} $$

共振 $s=1$ 时 $1-s^2=0$，$\mathrm{Re}(H)=0$、$\mathrm{Im}(H)$ 取最大，$Z_x(\omega_0)=i\omega_0 c$ 纯虚数——弹性与惯性抵消，阻抗最小，响应最大。

**乃奎斯特图：** $H(\omega)$ 画在复平面（横轴 $\mathrm{Re}$、纵轴 $\mathrm{Im}$），粘性阻尼为近似圆，共振点附近弧长随 $s$ 变化率最大，实验上用于精确定共振频率与阻尼。

**机电类比：** 力 ↔ 电压、速度 ↔ 电流、阻尼 $c$ ↔ 电阻、质量 $m$ ↔ 电感、刚度 $k$ ↔ $1/C$；速度阻抗对应 RLC 串联阻抗 $R+i(\omega L-1/\omega C)$，机械共振 $\omega_0=\sqrt{k/m}$ 对应电谐振 $1/\sqrt{LC}$。

### [2026-10-13] 复数法求稳态响应——三个数值算例（s<1、s=1、s>1）

三个例子分别覆盖低频、共振、高频区段，统一按「算参数 → 设复激励 → 求导代入 → 解复振幅 → 求模求相位 → 取实/虚部还原」六步。

**例 1：低频（s = 0.5，cos 激励）** $m=1$、$k=100$、$c=2$，$F=10\cos(5t)$。

$\omega_0=10$，$\xi=0.1$，$s=0.5$，$B=0.1$。

复激励 $\ddot{x}+2\dot{x}+100x=10e^{i5t}$，设 $x=\bar{X}e^{i5t}$，代入得 $(75+i10)\bar{X}=10$。

$$ \bar{X}=\frac{10}{75+i10}=\frac{10(75-i10)}{75^2+10^2}=\frac{750-i100}{5725}=0.1310-i\,0.01747 $$

$|\bar{X}|=0.1322$ m，$\tan\theta=0.01747/0.1310=0.1333\to\theta=7.6^{\circ}$。

$$ x(t)=0.1322\cos(5t-7.6^{\circ})\ \mathrm{m} $$

**例 2：共振（s = 1，cos 激励）** $m=1$、$k=100$、$c=0.4$，$F=10\cos(10t)$。

$\omega_0=10$，$\xi=0.02$，$s=1$，$B=0.1$。

代入得 $(i4)\bar{X}=10$（$k-m\omega^2=0$ 相消，只剩阻尼项），故 $\bar{X}=10/(i4)=-i\,2.5$。

$|\bar{X}|=2.5$ m，$\theta=90^{\circ}$，$x(t)=2.5\cos(10t-90^{\circ})=2.5\sin(10t)$ m。

共振放大 $1/(2\xi)=25$ 倍，位移落后力 $90^{\circ}$。

**例 3：高频（s = 2，sin 激励）** $m=1$、$k=100$、$c=2$，$F=10\sin(20t)$。

$\omega_0=10$，$\xi=0.1$，$s=2$，$B=0.1$。

代入得 $(-300+i40)\bar{X}=10$，$\bar{X}=10/(-300+i40)=(-3000-i400)/91600=-0.03275-i\,0.004367$。

$|\bar{X}|=0.03305$ m，$\theta=180^{\circ}-7.6^{\circ}=172.4^{\circ}$（第三象限）。

$$ x(t)=\mathrm{Im}\!\left[\bar{X}e^{i20t}\right]=0.03305\sin(20t-172.4^{\circ})\ \mathrm{m} $$

**对比：**

| 例子 | $s$ | $\xi$ | $\beta$ | $X$ | $\theta$ |
|---|---|---|---|---|---|
| 1 低频 | 0.5 | 0.1 | 1.322 | 0.132 m | 7.6° |
| 2 共振 | 1 | 0.02 | 25 | 2.5 m | 90° |
| 3 高频 | 2 | 0.1 | 0.330 | 0.033 m | 172.4° |

规律：$s\ll1$ 时 $\theta\to0$（近静态同相）；$s=1$ 时 $\theta=90^{\circ}$、振幅由阻尼决定；$s\gg1$ 时 $\theta\to180^{\circ}$、振幅趋近于 0。

### [2026-10-13] 初始条件响应、自由伴随振动、强迫响应——全响应的构成

**问题：** 「初始条件响应、自由伴随振动、强迫响应」这三个概念属于哪部分内容？它们之间是什么关系？

**解答：** 属于单自由度系统受迫振动一章中「全响应（总响应）的构成」部分。

运动方程 $m\ddot{x}+c\dot{x}+kx=F_0\cos\omega t$ 是非齐次方程，完整解 = 齐次通解 + 非齐次特解：

$$ x(t)=x_h(t)+x_p(t) $$

| 术语 | 对应 | 频率 | 是否衰减 | 角色 |
|---|---|---|---|---|
| 强迫响应 | 特解 $x_p(t)$ | 激励频率 $\omega$ | 不衰减（稳态） | 长期稳定存在 |
| 自由伴随振动 | 齐次解 $x_h(t)$ | 固有频率 $\omega_d$ | $e^{-\xi\omega_0 t}$ 衰减 | 伴随强迫响应、凑初始条件的瞬态部分 |
| 初始条件响应 | 齐次解中由 $x(0),\dot{x}(0)$ 定的部分 | $\omega_d$ | 衰减 | 自由伴随振动的特定取值 |

**要点：** 初始条件响应 ≈ 自由伴随振动（同一齐次解，命名角度不同）。

「伴随」的含义：齐次解的积分常数由「真实初始条件 − 特解在 $t=0$ 的值」确定，即 $x_h(0)=x(0)-x_p(0)$、$\dot{x}_h(0)=\dot{x}(0)-\dot{x}_p(0)$。强迫响应 $x_p$ 在 $t=0$ 通常不满足真实初始条件，系统叠加自由振动补差额。若初始条件恰与特解匹配，伴随振动不出现，直接进入稳态。

欠阻尼完整表达式（$\omega_d=\omega_0\sqrt{1-\xi^2}$）：

$$ x(t)=e^{-\xi\omega_0 t}\left[A\cos(\omega_d t)+B\sin(\omega_d t)\right]+X\cos(\omega t-\theta) $$

$$ A=x(0)-X\cos\theta,\qquad B=\frac{\dot{x}(0)+\xi\omega_0 A-X\omega\sin\theta}{\omega_d} $$

前一项为自由伴随振动（瞬态响应），后一项为强迫响应（稳态响应）。随时间推移瞬态部分衰减消失，只剩稳态强迫响应。

### [2026-10-13] 简谐惯性力激励的受迫振动是什么

**问题：** 教材里「简谐惯性力激励的受迫振动」是什么意思？它和前面讲的「简谐力激励」有何区别？

**解答：** 简谐惯性力激励是指：激励不是外加的直接力，而是**旋转偏心质量（不平衡转子）产生的离心惯性力**。典型场景是电机、旋转机械的转子偏心。

**模型：** 总质量 $M$ 的机器装在弹簧 $k$ + 阻尼 $c$ 上，转子偏心质量 $m$（偏心距 $e$）以角速度 $\omega$ 旋转。偏心质量的垂直位移为 $x+e\sin(\omega t)$。

**推导（达朗伯原理）：** 偏心质量垂直加速度为 $\ddot{x}-e\omega^2\sin(\omega t)$，垂直方向动力学方程：

$$ (M-m)\ddot{x}+m\left(\ddot{x}-e\omega^2\sin\omega t\right)+c\dot{x}+kx=0 $$

化简得：

$$ M\ddot{x}+c\dot{x}+kx=me\omega^2\sin(\omega t) $$

右端激励力幅 $F_0=me\omega^2$，**与转速 $\omega$ 的平方成正比**——这是与「简谐力激励」（力幅 $F_0$ 恒定）的本质区别。

**稳态响应：** 令 $s=\omega/\omega_0$、$\omega_0=\sqrt{k/M}$。因 $B=F_0/k=me\omega^2/k=\dfrac{me}{M}s^2$，故

$$ x(t)=\frac{me}{M}\cdot\frac{s^2}{\sqrt{(1-s^2)^2+(2\xi s)^2}}\cdot\sin(\omega t-\theta) $$

惯性力激励的放大因子（相对于 $me/M$）为 $\beta_1=\dfrac{s^2}{\sqrt{(1-s^2)^2+(2\xi s)^2}}$。

**对比简谐力激励：**

| 项目 | 简谐力激励（力幅 $F_0$ 恒定） | 简谐惯性力激励（力幅 $me\omega^2$） |
|---|---|---|
| 右端 | $F_0\sin\omega t$ | $me\omega^2\sin\omega t$ |
| 放大因子 | $\beta=\dfrac{1}{\sqrt{(1-s^2)^2+(2\xi s)^2}}$ | $\beta_1=\dfrac{s^2}{\sqrt{(1-s^2)^2+(2\xi s)^2}}$ |
| $s\to0$ | $X\to F_0/k$ | $X\to0$ |
| $s\to\infty$ | $X\to0$ | $X\to me/M$ |
| $s\approx1$ | 很大 | 很大 |

**物理意义：** 转速越高离心力越大，高速时即使远高于共振仍有 $me/M$ 的残余振动（不趋于 0）。$me$ 为「不平衡量」，动平衡即通过配重减小 $me$。

### [2026-10-13] 简谐惯性力激励（详细讲解，含例题）

**一、背景与模型。** 高速旋转机械中，转子偏心产生的离心惯性力是主要激励源，特点是**激振惯性力的幅值与转速平方成正比**。设总质量 $M$、偏心质量 $m$、偏心距 $e$、转速 $\omega$，偏心质量垂直位置为 $x+e\sin\omega t$。

**二、运动方程（达朗伯原理）。** 偏心质量绝对加速度 $\ddot{x}-e\omega^2\sin\omega t$，非偏心部分 $(M-m)$ 加速度 $\ddot{x}$：

$$ (M-m)\ddot{x}+m\left(\ddot{x}-e\omega^2\sin\omega t\right)+c\dot{x}+kx=0 $$

化简得

$$ M\ddot{x}+c\dot{x}+kx=me\omega^2\sin(\omega t) $$

**三、关键量。** $me$ 为不平衡量；$F_0=me\omega^2$ 为激振力幅（随 $\omega^2$ 增长）。

**四、稳态响应。** 方程与简谐力激励同形，$F_0=me\omega^2$。套用 $x=B\beta\sin(\omega t-\theta)$，其中 $B=\dfrac{F_0}{k}=\dfrac{me\omega^2}{k}=\dfrac{me}{M}s^2$，故

$$ x(t)=\frac{me}{M}\cdot\frac{s^2}{\sqrt{(1-s^2)^2+(2\xi s)^2}}\cdot\sin(\omega t-\theta) $$

惯性力激励放大因子 $\beta_1=\dfrac{s^2}{\sqrt{(1-s^2)^2+(2\xi s)^2}}$，比力激励多乘 $s^2$。

**五、幅频特性对比。**

| 区段 | 力激励 $\beta$ | 惯性力激励 $\beta_1=s^2\beta$ |
|---|---|---|
| $s\to0$ | $\to1$ | $\to0$（离心力太小） |
| $s=1$ | $1/(2\xi)$ | $1/(2\xi)$ |
| $s\to\infty$ | $\to0$ | $\to1$，即 $X\to me/M$ |

**六、例题。** 共振最大振幅 0.1 m，$\xi=0.05$，$m/M=10\%$。求 $e$ 及使共振振幅降到 0.01 m 需增加的质量。

(1) 共振 $\beta_1=1/(2\xi)=10$，$X_{\max}=\dfrac{me}{M}\times10=0.1$，得 $\dfrac{me}{M}=0.01$，$e=\dfrac{0.01}{0.1}=0.1$ m。

(2) $\dfrac{me}{M+\Delta M}\times10=0.01$，$\dfrac{me}{M+\Delta M}=0.001$；代入 $me=0.01M$ 得 $\dfrac{0.01M}{M+\Delta M}=0.001$，$M+\Delta M=10M$，$\Delta M=9M$。

**小结：** 高速残余振幅 $me/M$ 不为零；减振三途径：动平衡减小 $me$、增加质量 $M$、增大阻尼 $\xi$。

### [2026-10-13] 为什么一个暂态、一个稳态——暂态因阻尼衰减，总响应是叠加

**问题：**
全响应里为什么一个叫暂态响应、一个叫稳态响应？是因为暂态那一项会因阻尼最后衰减成 0 吗？二者是不是叠加关系？

**解答：**
理解完全正确。全响应是线性叠加：

$$ x(t)=x_h(t)+x_p(t) $$

其中 $x_h(t)$ 是齐次通解（自由伴随振动/暂态项），$x_p(t)$ 是非齐次特解（强迫响应/稳态项）。二者频率不同：暂态项以阻尼固有频率 $\omega_d$ 振动，稳态项以激励频率 $\omega$ 振动。

**一、暂态项为什么衰减到 0。** 暂态项本质是自由振动，形式为

$$ x_h(t)=e^{-\xi\omega_0 t}\left[A\cos(\omega_d t)+B\sin(\omega_d t)\right] $$

它按 $\omega_d$ 振动，但没有人按 $\omega_d$ 持续给它供能，而阻尼每个周期都在耗散它的能量，入不敷出，幅值随指数因子 $e^{-\xi\omega_0 t}$ 衰减，最终趋于 0。$\xi$ 越大衰减越快。

**二、稳态项为什么不衰减。** 稳态项由激励直接驱动，激励每个周期给它输入能量，阻尼每个周期耗散能量，二者达到平衡后幅值稳定在 $X=B\beta$，与时间无关，故长期存在。

**三、叠加的物理图像。** 启动阶段两个不同频率（$\omega_d$ 与 $\omega$）叠加，会出现短暂的不规则运动；待暂态项被阻尼耗尽，只剩频率 $\omega$ 的纯稳态振动。

**例子：**
推秋千。刚开始推的几下，秋千既以你推的频率 $\omega$ 摆动、又残留自己固有频率 $\omega_d$ 的晃动，看起来"乱晃"；推一段时间后，固有晃动被阻尼耗尽，秋千就只以你推的频率稳定摆动。前面的"乱晃"就是暂态项，后面的稳定摆动就是稳态项。

### [2026-10-13] 什么是受迫振动的过渡阶段

**问题：**
教材里说的「受迫振动的过渡阶段」是什么意思？它和稳态阶段是什么关系？

**解答：**
受迫振动从开始受激励到响应稳定之间，可分成两个阶段：**过渡阶段（瞬态/暂态阶段）** 和 **稳态阶段**。

**一、定义。** 全响应 $x(t)=x_h(t)+x_p(t)$ 中，暂态项 $x_h(t)$ 尚未衰减完的那段时间叫过渡阶段；暂态项消失、只剩稳态项 $x_p(t)$ 的阶段叫稳态阶段。所以「过渡阶段」就是暂态项从有到无、响应从启动到规则简谐运动的过渡过程。

**二、持续时间。** 暂态项包络为 $e^{-\xi\omega_0 t}$，定义时间常数

$$ \tau=\frac{1}{\xi\omega_0} $$

$t=4\tau$ 时暂态幅值剩 $e^{-4}\approx1.8\%$，$t=5\tau$ 剩 $e^{-5}\approx0.67\%$，工程上认为过渡阶段基本结束。**$\xi$ 越大，$\tau$ 越小，过渡阶段越短。**

**三、特点。** (1) 频率混合：过渡阶段同时含 $\omega_d$（暂态）与 $\omega$（稳态），波形不规则；(2) 可能产生「拍」：当 $\omega$ 接近 $\omega_d$ 时两相近频率叠加幅值忽大忽小；(3) 可避免：若初始条件恰好与特解匹配（$x(0)=x_p(0)$、$\dot{x}(0)=\dot{x}_p(0)$），暂态项不出现，直接进入稳态。

**例子：**
$m=1$ kg、$k=100$ N/m、$c=2$ N·s/m（$\omega_0=10$ rad/s、$\xi=0.1$），从静止受激励 $F=10\cos(5t)$ N。时间常数 $\tau=\dfrac{1}{0.1\times10}=1$ s，过渡阶段约 $4\tau=4$ s：前 4 秒波形因暂态叠加而不规则，4 秒后趋于稳态 $x(t)\approx0.132\cos(5t-7.6^{\circ})$ m。
