#  计算方法复习问题

---

## Q1：绝对误差限与"准确到小数点后 n 位"的关系

> 如果近似值的绝对误差限 $\varepsilon \leq \frac{1}{2} \times 10^{-n}$，则称近似值**准确到小数点后第 n 位**，并且从第一个非零数字到这一位的所有数字均称为**有效数字**。

### 理解要点

这个定义的本质是：**四舍五入的误差界限**。

小数点后第 n 位，其单位是 $10^{-n}$。当我们说一个数"精确到小数点后第 n 位"，意味着第 n 位是可靠的——即第 n 位上的误差不超过 **半个单位**（即 $\frac{1}{2} \times 10^{-n}$），也就是经过了四舍五入。

### 例题

已知 $e = 2.718281828\ldots$，分别判断以下近似值准确到小数点后第几位：

(1) $x_1 = 2.718$

(2) $x_2 = 2.7183$

### 解答

**(1)** $x_1 = 2.718$

计算绝对误差：
$$|e - x_1| = |2.718281828\ldots - 2.718| = 0.0002818\ldots \approx 2.818 \times 10^{-4}$$

检验条件 $\varepsilon \leq \frac{1}{2} \times 10^{-n}$：
- 试 $n = 3$：$\frac{1}{2} \times 10^{-3} = 0.0005$，而 $0.0002818 < 0.0005$ ✓
- 试 $n = 4$：$\frac{1}{2} \times 10^{-4} = 0.00005$，而 $0.0002818 > 0.00005$ ✗

答：$x_1 = 2.718$ 准确到小数点后第 3 位，具有 4 位有效数字（2, 7, 1, 8）。

---

**(2)** $x_2 = 2.7183$

计算绝对误差：
$$|e - x_2| = |2.718281828\ldots - 2.7183| = 0.00001817\ldots \approx 1.817 \times 10^{-5}$$

检验条件：
- 试 $n = 4$：$\frac{1}{2} \times 10^{-4} = 0.00005$，而 $0.00001817 < 0.00005$ ✓
- 试 $n = 5$：$\frac{1}{2} \times 10^{-5} = 0.000005$，而 $0.00001817 > 0.000005$ ✗

答：$x_2 = 2.7183$ 准确到小数点后第 4 位，具有 5 位有效数字（2, 7, 1, 8, 3）。

### 小结

| 条件 | 含义 |
|------|------|
| $\varepsilon \leq \frac{1}{2} \times 10^{-n}$ | 近似值准确到小数点后第 n 位 |
| 从第一个非零数字到第 n 位小数 | 这一段的所有数字都是有效数字 |

简单记：**半个末位单位**就是小数点精度的判定线。

---

## Q2：1.4 误差传播中 e 和 d 是什么意思？

### 符号含义

| 符号 | 含义 | 来源 |
|------|------|------|
| $e(x)$ | $x$ 的**绝对误差**，$e(x) = x - x^*$ | 1.2 节定义 |
| $d(x)$ | $x$ 的**微分**（高等数学里的 $dx$） | 微积分 |

### 为什么误差传播和微分混在一起？

1.4 节的核心思想：**误差传播的公式和全微分形式完全一致**。

以 $f(x) = x^n$ 为例，pdf 写了：

$$e(x^n) = d(x^n) = n \cdot x^{n-1} \cdot d(x) = n \cdot x^{n-1} \cdot e(x)$$

拆开理解这条等式：

1. **$d(x^n)$**：先用微积分知识求 $x^n$ 的微分 → $n \cdot x^{n-1} \cdot dx$
2. **把 $dx$ 换成 $e(x)$**：微分里 $dx$ 是无穷小变化量，在误差分析中对应 $x$ 的误差 $e(x)$
3. **$e(x^n)$**：就得到了 $x^n$ 这个量的绝对误差传播公式

### 相对误差同理

相对误差 $e_r(x) = \frac{x - x^*}{x^*}$，它和对数微分的规则一致：

$$e_r(x_1 + x_2) = d\big(\ln(x_1 + x_2)\big) = \frac{dx_1 + dx_2}{x_1 + x_2} = \frac{e(x_1) + e(x_2)}{x_1 + x_2}$$

### 一句话记住

> **误差传播 = 全微分，最后 $d$ 换成 $e$**

实际做题时，对函数求全微分（把各变量当 $d$），然后把每个 $d$(变量) 替换为该变量的绝对误差 $e$(变量)，就得到了误差传播公式。

### 例题

已知 $x = 2.00$, $y = 3.00$，函数 $f(x, y) = x^2 y$。设 $x$ 的绝对误差限 $\varepsilon_x = 1 \times 10^{-2}$，$y$ 的绝对误差限 $\varepsilon_y = 1 \times 10^{-2}$。

(1) 用误差传播公式求 $f(x, y)$ 的绝对误差限和相对误差限。

(2) 实际计算 $f$ 的近似值，并根据 (1) 判断结果准确到小数点后第几位。

### 解答

**(1) 误差传播**

**第一步：求全微分（用 d 符号）**

$$f = x^2 y$$

$$df = \frac{\partial f}{\partial x}dx + \frac{\partial f}{\partial y}dy = 2xy \cdot dx + x^2 \cdot dy$$

**第二步：d 换 e，得到绝对误差传播公式**

$$\varepsilon_f \approx \left| \frac{\partial f}{\partial x} \right| \varepsilon_x + \left| \frac{\partial f}{\partial y} \right| \varepsilon_y$$

代入数值 $x = 2.00$, $y = 3.00$, $\varepsilon_x = \varepsilon_y = 0.01$：

$$\varepsilon_f \approx |2 \times 2 \times 3| \times 0.01 + |2^2| \times 0.01 = 12 \times 0.01 + 4 \times 0.01 = 0.12 + 0.04 = 0.16$$

**第三步：求相对误差限**

近似值：$f^* \approx 2.00^2 \times 3.00 = 12.00$

$$e_r = \frac{\varepsilon_f}{f^*} = \frac{0.16}{12.00} \approx 1.33 \times 10^{-2} = 1.33\%$$

---

**(2) 判断准确位数**

$\varepsilon_f = 0.16$，检验 $\varepsilon_f \leq \frac{1}{2} \times 10^{-n}$：

- 试 $n = 0$：$\frac{1}{2} \times 10^0 = 0.5$，$0.16 < 0.5$ ✓
- 试 $n = 1$：$\frac{1}{2} \times 10^{-1} = 0.05$，$0.16 > 0.05$ ✗

答：$f(x,y) \approx 12.00$，绝对误差限 $0.16$，准确到**小数点后第 0 位**（即个位可靠），相对误差约 $1.33\%$。

---

### 小结

| 步骤 | 操作 |
|------|------|
| ① | 对函数求全微分（各变量写成 $dx$, $dy$, ...） |
| ② | 将 $dx$ 替换为 $\varepsilon_x$，$dy$ 替换为 $\varepsilon_y$，各项取绝对值相加 |
| ③ | 代入已知数值，算出绝对误差限 |
| ④ | 相对误差 = 绝对误差限 / 近似值 |

注意：和、差、积、商的误差传播公式本质上都是全微分取绝对值的结果，不必死记，现场微一下再换就行。

---

## 补充：避免有效数字损失的策略 ★★★（样卷新考点）

> 数值计算中，看似等价的公式可能产生截然不同的精度。关键是**避免相近数相减**——这是有效数字损失的头号原因。

### 策略 1：分子有理化（避免 $\sqrt{a} - \sqrt{b}$ 型相减）

**问题：** 求方程 $x^2 + 1000x - 1 = 0$ 的正根。

若直接用求根公式 $x = \frac{-1000 + \sqrt{1000^2 + 4}}{2}$，计算 $\sqrt{1000004} \approx 1000.002$，再与 $-1000$ 相加，两个近数量相减，有效数字大量丢失。

**策略：** 分子有理化：

$$x = \frac{-1000 + \sqrt{1000004}}{2} \cdot \frac{1000 + \sqrt{1000004}}{1000 + \sqrt{1000004}} = \frac{2}{1000 + \sqrt{1000004}} \approx 0.001000$$

分母为两个同号较大数之和，无相减，精度完好。

### 策略 2：Taylor 展开（避免 $\sin x$ 小角近似相减）

**问题：** 计算 $f(x) = \frac{1 - \cos x}{x^2}$ 当 $x \approx 0$ 时的值。

若直接代入：$\cos x \approx 1$，$1 - \cos x$ 是两个接近数相减，严重损失有效数字。

**策略：** 利用 $\cos x = 1 - \frac{x^2}{2} + \frac{x^4}{24} - \cdots$：

$$\frac{1 - \cos x}{x^2} = \frac{\frac{x^2}{2} - \frac{x^4}{24} + \cdots}{x^2} = \frac{1}{2} - \frac{x^2}{24} + \cdots$$

### 策略 3：调整计算顺序

**问题：** 大量数相加时，按绝对值**从小到大**累加可减少舍入误差。大的数先加会"淹没"小的数。

**策略 4：使用等价变形**

如 $\ln(x+1) - \ln x$ 在 $x$ 很大时改写为 $\ln\left(1 + \frac{1}{x}\right)$。

> **考试重点**：给定一个数值不稳的公式 → 识别"相近数相减"问题 → 改写为稳定形式。

---

# 二、直接求解 Ax = b

## 方法总览

| 方法 | 适用条件 | 关键思路 |
|------|----------|----------|
| 列主元 Gauss 消去法 | 小型稠密矩阵 | 每列选最大元素做主元，消元 |
| LU 分解（Doolittle） | A 非奇异 | A = LU，Ly = b 前代，Ux = y 回代 |
| 追赶法 | A 为三对角矩阵 | 特殊 LU 分解，O(n) 复杂度 |
| Cholesky 分解 | A 对称正定 | A = LLᵀ |
| 改进平方根法（LDLᵀ） | A 对称正定 | A = LDLᵀ，避免开方 |

---

## 2.1 列主元 Gauss 消去法

> 每次在第 i 列找到绝对值最大的元素，交换到主元位置，然后消元。

### 例题

用列主元 Gauss 消去法解方程组：

$$ 2x_1 + 3x_2 + 4x_3 = 6 $$
$$ 4x_1 + 7x_2 + 6x_3 = 12 $$
$$ 6x_1 + 9x_2 + 6x_3 = 15 $$

### 解答

**写出增广矩阵：**

$$ [A \mid b] = \left[\begin{array}{ccc|c} 2 & 3 & 4 & 6 \\\\ 4 & 7 & 6 & 12 \\\\ 6 & 9 & 6 & 15 \end{array}\right] $$

---

**第 1 列：选主元**

第 1 列元素：$|2|$, $|4|$, $|6|$ → 最大为 $6$，在第 3 行。

交换第 1 行和第 3 行：

$$ \xrightarrow{r_1 \leftrightarrow r_3} \left[\begin{array}{ccc|c} 6 & 9 & 6 & 15 \\\\ 4 & 7 & 6 & 12 \\\\ 2 & 3 & 4 & 6 \end{array}\right] $$

**消元：**

- $r_2 \leftarrow r_2 - \frac{4}{6}r_1$：$l_{21} = \frac{4}{6} = \frac{2}{3}$
- $r_3 \leftarrow r_3 - \frac{2}{6}r_1$：$l_{31} = \frac{2}{6} = \frac{1}{3}$

$$ r_2: [4,7,6,12] - \frac{2}{3}[6,9,6,15] = [4-4, 7-6, 6-4, 12-10] = [0,1,2,2] $$

$$ r_3: [2,3,4,6] - \frac{1}{3}[6,9,6,15] = [2-2, 3-3, 4-2, 6-5] = [0,0,2,1] $$

$$ \rightarrow \left[\begin{array}{ccc|c} 6 & 9 & 6 & 15 \\\\ 0 & 1 & 2 & 2 \\\\ 0 & 0 & 2 & 1 \end{array}\right] $$

---

**回代：**

从下往上求解：

- **r₃**：$2x_3 = 1 \Rightarrow x_3 = 0.5$
- **r₂**：$x_2 + 2 \times 0.5 = 2 \Rightarrow x_2 = 1$
- **r₁**：$6x_1 + 9 \times 1 + 6 \times 0.5 = 15 \Rightarrow 6x_1 + 9 + 3 = 15 \Rightarrow 6x_1 = 3 \Rightarrow x_1 = 0.5$

**答：** $x_1 = 0.5$, $x_2 = 1$, $x_3 = 0.5$。

---

## 2.2 LU 分解（Doolittle 分解）

> Doolittle：L 的对角线全为 1，U 的对角线为消元后的主元。
>
> 计算口诀：**减去左边乘以上面，然后除以本框最上面的那个**。

### 例题

对矩阵

$$A = \begin{bmatrix} 2 & 1 & 1 \\\\ 4 & 4 & 3 \\\\ 6 & 7 & 7 \end{bmatrix}$$

做 LU 分解，并用它解 $Ax = b$，其中

$$b = \begin{bmatrix} 4 \\\\ 11 \\\\ 21 \end{bmatrix}$$

### 解答

**第一步：紧凑格式求 LU 分解**

紧凑格式表格（L 和 U 放在同一张表里）：

| L\\U | $u_{11}$ | $u_{12}$ | $u_{13}$ |
|------|----------|----------|----------|
| $l_{21}$ | $u_{22}$ | $u_{23}$ | |
| $l_{31}$ | $l_{32}$ | $u_{33}$ | |

填充规则：
- U 的第 1 行 = A 的第 1 行
- L 的第 1 列 = A 的第 1 列 / $u_{11}$
- 内部元素：$u_{ij} = a_{ij} - \sum_{k=1}^{i-1} l_{ik}u_{kj}$（减去左边×上面）
- $l_{ij} = (a_{ij} - \sum_{k=1}^{j-1} l_{ik}u_{kj}) / u_{jj}$（减去左边×上面，再除以本框最上面）

**计算过程：**

① 第一行（U₁ⱼ）= A 第一行：

$$u_{11}=2,\; u_{12}=1,\; u_{13}=1$$

② 第一列（L）：$l_{21} = \frac{a_{21}}{u_{11}} = \frac{4}{2} = 2$，$l_{31} = \frac{a_{31}}{u_{11}} = \frac{6}{2} = 3$

③ $u_{22} = a_{22} - l_{21}u_{12} = 4 - 2 \times 1 = 2$

　$u_{23} = a_{23} - l_{21}u_{13} = 3 - 2 \times 1 = 1$

④ $l_{32} = (a_{32} - l_{31}u_{12}) / u_{22} = (7 - 3 \times 1) / 2 = 2$

⑤ $u_{33} = a_{33} - l_{31}u_{13} - l_{32}u_{23} = 7 - 3 \times 1 - 2 \times 1 = 2$

**结果：**

$$ L = \begin{bmatrix} 1 & 0 & 0 \\\\ 2 & 1 & 0 \\\\ 3 & 2 & 1 \end{bmatrix}, \quad U = \begin{bmatrix} 2 & 1 & 1 \\\\ 0 & 2 & 1 \\\\ 0 & 0 & 2 \end{bmatrix} $$

验证：

$$LU = \begin{bmatrix} 2 & 1 & 1 \\\\ 4 & 4 & 3 \\\\ 6 & 7 & 7 \end{bmatrix} = A \quad \checkmark$$

---

**第二步：前代 Ly = b（自上而下）**

$$ \begin{bmatrix} 1 & 0 & 0 \\\\ 2 & 1 & 0 \\\\ 3 & 2 & 1 \end{bmatrix} \begin{bmatrix} y_1 \\\\ y_2 \\\\ y_3 \end{bmatrix} = \begin{bmatrix} 4 \\\\ 11 \\\\ 21 \end{bmatrix} $$

- $y_1 = 4$
- $2y_1 + y_2 = 11 \Rightarrow 8 + y_2 = 11 \Rightarrow y_2 = 3$
- $3y_1 + 2y_2 + y_3 = 21 \Rightarrow 12 + 6 + y_3 = 21 \Rightarrow y_3 = 3$

**第三步：回代 Ux = y（自下而上）**

$$ \begin{bmatrix} 2 & 1 & 1 \\\\ 0 & 2 & 1 \\\\ 0 & 0 & 2 \end{bmatrix} \begin{bmatrix} x_1 \\\\ x_2 \\\\ x_3 \end{bmatrix} = \begin{bmatrix} 4 \\\\ 3 \\\\ 3 \end{bmatrix} $$

- $2x_3 = 3 \Rightarrow x_3 = 1.5$
- $2x_2 + 1.5 = 3 \Rightarrow x_2 = 0.75$
- $2x_1 + 0.75 + 1.5 = 4 \Rightarrow 2x_1 = 1.75 \Rightarrow x_1 = 0.875$

**答：** $x_1 = 0.875$, $x_2 = 0.75$, $x_3 = 1.5$。

---

## 补充：部分选主元与 PA = LU 分解 ★★（样卷新考点）

> 当矩阵的某个主元很小时，不选主元的 Gauss 消去会产生极大的乘子 $\left(\frac{a_{ik}}{a_{kk}}\right)$，放大舍入误差。**部分选主元**在每步消元前，从当前列中选出绝对值最大的元素交换到主元位置，将乘子控制在 $[-1, 1]$ 内。

### PA = LU 的含义

- $P$：排列矩阵（记录行交换），$PA$ 是行重排后的矩阵
- $PA = LU$：对行交换后的矩阵做标准 LU 分解
- 求解 $Ax = b$ 等价于 $PAx = Pb \Rightarrow LUx = Pb$，先解 $Ly = Pb$，再解 $Ux = y$

### 例题（选主元 vs 不选主元对比，样卷风格）

已知 $C = \begin{bmatrix} 10^{-4} & 1 \\\\ 1 & 1 \end{bmatrix}$，$g = \begin{bmatrix} 1 \\\\ 1.600 \end{bmatrix}$。保留 4 位有效数字。

**(1) 不选主元的 LU 分解并求解**

第一步主元 $a_{11} = 10^{-4}$，乘子 $m_{21} = \frac{1}{10^{-4}} = 10^4$（极大！）

$$L_0 = \begin{bmatrix} 1 & 0 \\\\ 10^4 & 1 \end{bmatrix}, \quad U_0 = \begin{bmatrix} 10^{-4} & 1 \\\\ 0 & 1 - 10^4 \end{bmatrix} = \begin{bmatrix} 10^{-4} & 1 \\\\ 0 & -9999 \end{bmatrix}$$

前代 $L_0 y = g$：$y_1 = 1$，$10^4 \cdot 1 + y_2 = 1.600 \Rightarrow y_2 \approx -9998$

回代：$x_2 = \frac{-9998}{-9999} \approx 0.9999$，$x_1 = \frac{1 - 0.9999}{10^{-4}} = 1.000$

结果：$x_{\text{np}} \approx (1.000, 0.9999)^T$。精确解 $x^* \approx (0.6001, 0.9999)^T$，$x_1$ 完全错误！

**(2) 部分选主元**

第 1 列 $|10^{-4}| < |1|$，交换两行：$P = \begin{bmatrix} 0 & 1 \\\\ 1 & 0 \end{bmatrix}$

$$PC = \begin{bmatrix} 1 & 1 \\\\ 10^{-4} & 1 \end{bmatrix}$$

此时乘子 $m_{21} = \frac{10^{-4}}{1} = 10^{-4}$（受控！）

$$L_1 = \begin{bmatrix} 1 & 0 \\\\ 10^{-4} & 1 \end{bmatrix}, \quad U_1 = \begin{bmatrix} 1 & 1 \\\\ 0 & 0.9999 \end{bmatrix}$$

$Pg = \begin{bmatrix} 1.600 \\\\ 1 \end{bmatrix}$，前代：$\tilde{y}_1 = 1.600$，$\tilde{y}_2 = 1 - 10^{-4} \times 1.600 = 0.9998$

回代：$x_2 = \frac{0.9998}{0.9999} \approx 0.9999$，$x_1 = 1.600 - 0.9999 = 0.6001$

结果：$x_{\text{p}} \approx (0.6001, 0.9999)^T$，与精确解一致。

**结论：** 部分选主元将乘子 $m_{21}$ 从 $10^4$ 降至 $10^{-4}$，避免了舍入误差被放大，数值稳定性大幅提升。

---

## 2.3 追赶法（三对角方程组）

> 追赶法 = 三对角矩阵的专用 LU 分解，复杂度 O(n)。
>
> 步骤：**追**（前代求 y）→ **赶**（回代求 x）。

### 例题

用追赶法解三对角方程组：

$$ \begin{bmatrix} 4 & 1 & 0 & 0 \\\\ 4 & 4 & -1 & 0 \\\\ 0 & 10 & 4 & -1 \\\\ 0 & 0 & 18 & 4 \end{bmatrix} \begin{bmatrix} x_1 \\\\ x_2 \\\\ x_3 \\\\ x_4 \end{bmatrix} = \begin{bmatrix} 1 \\\\ 0 \\\\ 1 \\\\ 0 \end{bmatrix} $$

### 解答

三对角矩阵形式：

$$ A = \begin{bmatrix} b_1 & c_1 & 0 & 0 \\\\ a_2 & b_2 & c_2 & 0 \\\\ 0 & a_3 & b_3 & c_3 \\\\ 0 & 0 & a_4 & b_4 \end{bmatrix} $$

提取三条对角线：
- **下对角线 a**：$a_2=4,\; a_3=10,\; a_4=18$
- **主对角线 b**：$b_1=4,\; b_2=4,\; b_3=4,\; b_4=4$
- **上对角线 c**：$c_1=1,\; c_2=-1,\; c_3=-1$

---

**第一步：追（前代）——求 Ly = d**

追赶法分解中，L 和 U 分别只有两条非零对角线：

$$ L = \begin{bmatrix} 1 & 0 & 0 & 0 \\\\ l_2 & 1 & 0 & 0 \\\\ 0 & l_3 & 1 & 0 \\\\ 0 & 0 & l_4 & 1 \end{bmatrix}, \quad U = \begin{bmatrix} u_1 & c_1 & 0 & 0 \\\\ 0 & u_2 & c_2 & 0 \\\\ 0 & 0 & u_3 & c_3 \\\\ 0 & 0 & 0 & u_4 \end{bmatrix} $$

递推公式：
- $u_1 = b_1$
- 对 $i = 2,3,4$：$l_i = a_i / u_{i-1}$，$u_i = b_i - l_i \cdot c_{i-1}$

计算：

| i | $l_i = a_i / u_{i-1}$ | $u_i = b_i - l_i \cdot c_{i-1}$ |
|---|------------------------|----------------------------------|
| 1 | — | $u_1 = 4$ |
| 2 | $l_2 = 4/4 = 1$ | $u_2 = 4 - 1 \times 1 = 3$ |
| 3 | $l_3 = 10/3 \approx 3.3333$ | $u_3 = 4 - 3.3333 \times (-1) = 7.3333$ |
| 4 | $l_4 = 18/7.3333 \approx 2.4545$ | $u_4 = 4 - 2.4545 \times (-1) = 6.4545$ |

前代 $Ly = d$：
- $y_1 = d_1 = 1$
- $y_2 = d_2 - l_2 y_1 = 0 - 1 \times 1 = -1$
- $y_3 = d_3 - l_3 y_2 = 1 - 3.3333 \times (-1) = 4.3333$
- $y_4 = d_4 - l_4 y_3 = 0 - 2.4545 \times 4.3333 = -10.6362$

---

**第二步：赶（回代）——求 Ux = y**

- $x_4 = y_4 / u_4 = -10.6362 / 6.4545 \approx -1.6477$
- $x_3 = (y_3 - c_3 x_4) / u_3 = (4.3333 - (-1)(-1.6477)) / 7.3333 \approx 0.3662$
- $x_2 = (y_2 - c_2 x_3) / u_2 = (-1 - (-1) \times 0.3662) / 3 \approx -0.2113$
- $x_1 = (y_1 - c_1 x_2) / u_1 = (1 - 1 \times (-0.2113)) / 4 \approx 0.3028$

**答：**

$$x \approx \begin{bmatrix} 0.3028 \\\\ -0.2113 \\\\ 0.3662 \\\\ -1.6477 \end{bmatrix}$$

---

## 2.4 平方根法（Cholesky 分解 LLᵀ）

> 条件：A 对称正定。
>
> 核心：$A = LL^T$，其中 L 是下三角矩阵。

### 例题

用平方根法解 $Ax = b$，其中：

$$ A = \begin{bmatrix} 4 & 2 & 2 \\\\ 2 & 5 & 1 \\\\ 2 & 1 & 6 \end{bmatrix}, \quad b = \begin{bmatrix} 10 \\\\ 8 \\\\ 9 \end{bmatrix} $$

### 解答

**第一步：Cholesky 分解 A = LLᵀ**

计算 L 的每个元素（按列计算）：
- $l_{jj} = \sqrt{a_{jj} - \sum_{k=1}^{j-1} l_{jk}^2}$
- $l_{ij} = (a_{ij} - \sum_{k=1}^{j-1} l_{ik}l_{jk}) / l_{jj}$（$i > j$）

**第 1 列：**

$$l_{11} = \sqrt{a_{11}} = \sqrt{4} = 2$$

$$l_{21} = a_{21} / l_{11} = 2 / 2 = 1$$

$$l_{31} = a_{31} / l_{11} = 2 / 2 = 1$$

**第 2 列：**

$$l_{22} = \sqrt{a_{22} - l_{21}^2} = \sqrt{5 - 1} = \sqrt{4} = 2$$

$$l_{32} = (a_{32} - l_{31}l_{21}) / l_{22} = (1 - 1 \times 1) / 2 = 0$$

**第 3 列：**

$$l_{33} = \sqrt{a_{33} - l_{31}^2 - l_{32}^2} = \sqrt{6 - 1 - 0} = \sqrt{5} \approx 2.2361$$

**结果：**

$$ L = \begin{bmatrix} 2 & 0 & 0 \\\\ 1 & 2 & 0 \\\\ 1 & 0 & 2.2361 \end{bmatrix}, \quad L^T = \begin{bmatrix} 2 & 1 & 1 \\\\ 0 & 2 & 0 \\\\ 0 & 0 & 2.2361 \end{bmatrix} $$

验证：$LL^T = \begin{bmatrix} 4 & 2 & 2 \\\\ 2 & 5 & 1 \\\\ 2 & 1 & 6 \end{bmatrix} = A \quad \checkmark$

---

**第二步：前代 Ly = b**

$$ \begin{bmatrix} 2 & 0 & 0 \\\\ 1 & 2 & 0 \\\\ 1 & 0 & 2.2361 \end{bmatrix} \begin{bmatrix} y_1 \\\\ y_2 \\\\ y_3 \end{bmatrix} = \begin{bmatrix} 10 \\\\ 8 \\\\ 9 \end{bmatrix} $$

- $2y_1 = 10 \Rightarrow y_1 = 5$
- $y_1 + 2y_2 = 8 \Rightarrow 5 + 2y_2 = 8 \Rightarrow y_2 = 1.5$
- $y_1 + 2.2361y_3 = 9 \Rightarrow 5 + 2.2361y_3 = 9 \Rightarrow y_3 = 1.7889$

---

**第三步：回代 Lᵀx = y**

$$ \begin{bmatrix} 2 & 1 & 1 \\\\ 0 & 2 & 0 \\\\ 0 & 0 & 2.2361 \end{bmatrix} \begin{bmatrix} x_1 \\\\ x_2 \\\\ x_3 \end{bmatrix} = \begin{bmatrix} 5 \\\\ 1.5 \\\\ 1.7889 \end{bmatrix} $$

- $2.2361x_3 = 1.7889 \Rightarrow x_3 \approx 0.8$
- $2x_2 = 1.5 \Rightarrow x_2 = 0.75$
- $2x_1 + x_2 + x_3 = 5 \Rightarrow 2x_1 + 0.75 + 0.8 = 5 \Rightarrow x_1 = 1.725$

**答：** $x_1 = 1.725$, $x_2 = 0.75$, $x_3 = 0.8$。

---

## 2.5 改进平方根法（LDLᵀ 分解）

> 避免开方运算。A = LDLᵀ，其中 D 是对角矩阵，L 是单位下三角矩阵。

### 例题

用改进平方根法解 $Ax = b$，其中：

$$ A = \begin{bmatrix} 4 & 2 & 2 \\\\ 2 & 5 & 1 \\\\ 2 & 1 & 6 \end{bmatrix}, \quad b = \begin{bmatrix} 10 \\\\ 8 \\\\ 9 \end{bmatrix} $$

（用同一道题对比 Cholesky 和 LDLᵀ）

### 解答

**第一步：LDLᵀ 分解**

逐列计算：对于 $j = 1, 2, \ldots, n$：
- $d_j = a_{jj} - \sum_{k=1}^{j-1} l_{jk}^2 d_k$
- $l_{ij} = (a_{ij} - \sum_{k=1}^{j-1} l_{ik} d_k l_{jk}) / d_j$（$i > j$）

**第 1 列：**

$$d_1 = a_{11} = 4$$

$$l_{21} = a_{21} / d_1 = 2 / 4 = 0.5$$

$$l_{31} = a_{31} / d_1 = 2 / 4 = 0.5$$

**第 2 列：**

$$d_2 = a_{22} - l_{21}^2 d_1 = 5 - 0.5^2 \times 4 = 5 - 1 = 4$$

$$l_{32} = (a_{32} - l_{31} d_1 l_{21}) / d_2 = (1 - 0.5 \times 4 \times 0.5) / 4 = (1 - 1) / 4 = 0$$

**第 3 列：**

$$d_3 = a_{33} - l_{31}^2 d_1 - l_{32}^2 d_2 = 6 - 0.5^2 \times 4 - 0^2 \times 4 = 6 - 1 - 0 = 5$$

**结果：**

$$ L = \begin{bmatrix} 1 & 0 & 0 \\\\ 0.5 & 1 & 0 \\\\ 0.5 & 0 & 1 \end{bmatrix}, \quad D = \begin{bmatrix} 4 & 0 & 0 \\\\ 0 & 4 & 0 \\\\ 0 & 0 & 5 \end{bmatrix} $$

---

**第二步：前代 Ly = b → y**

$$ \begin{bmatrix} 1 & 0 & 0 \\\\ 0.5 & 1 & 0 \\\\ 0.5 & 0 & 1 \end{bmatrix} \begin{bmatrix} y_1 \\\\ y_2 \\\\ y_3 \end{bmatrix} = \begin{bmatrix} 10 \\\\ 8 \\\\ 9 \end{bmatrix} $$

- $y_1 = 10$
- $0.5y_1 + y_2 = 8 \Rightarrow y_2 = 3$
- $0.5y_1 + y_3 = 9 \Rightarrow y_3 = 4$

---

**第三步：解 Dz = y → z = D⁻¹y**

$$z_1 = 10/4 = 2.5,\quad z_2 = 3/4 = 0.75,\quad z_3 = 4/5 = 0.8$$

---

**第四步：回代 Lᵀx = z**

$$ \begin{bmatrix} 1 & 0.5 & 0.5 \\\\ 0 & 1 & 0 \\\\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} x_1 \\\\ x_2 \\\\ x_3 \end{bmatrix} = \begin{bmatrix} 2.5 \\\\ 0.75 \\\\ 0.8 \end{bmatrix} $$

- $x_3 = 0.8$
- $x_2 = 0.75$
- $x_1 + 0.5x_2 + 0.5x_3 = 2.5 \Rightarrow x_1 + 0.375 + 0.4 = 2.5 \Rightarrow x_1 = 1.725$

**答：** $x_1 = 1.725$, $x_2 = 0.75$, $x_3 = 0.8$，与平方根法一致 ✓。

---

### 五种方法对比总结

| 方法 | 分解形式 | 是否选主元 | 适用矩阵 | 计算量 |
|------|----------|:--------:|----------|:------:|
| 列主元 Gauss | 消元为上三角 | ✓ | 小型稠密 | $O(n^3)$ |
| LU（Doolittle） | A = LU | 可结合列主元 | 非奇异 | $O(n^3)$ |
| 追赶法 | 特殊 LU | ✗ | 三对角 | $O(n)$ |
| Cholesky | A = LLᵀ | ✗ | 对称正定 | $O(n^3/6)$ |
| 改进平方根 | A = LDLᵀ | ✗ | 对称正定 | $O(n^3/6)$ |

---

# 三、迭代求解 Ax = b

## 方法总览

| 方法 | 类型 | 收敛速度 | 考点热度 |
|------|------|:--------:|:--------:|
| Jacobi 迭代 | 不动点迭代 | 慢 | ★★ |
| Gauss-Seidel 迭代 | 不动点迭代 | 中等 | ★★ |
| SOR 迭代 | 松弛加速 | 取决于 ω | ★ |
| 最速下降法 | 梯度类 | 线性 | ★★★★★ |
| 共轭梯度法 | 梯度类 | 超线性 | ★★★★ |

---

## 3.0 向量范数与矩阵范数

### 向量范数

**定义**：向量范数 $\|x\|$ 满足正定性、齐次性、三角不等式。

三种常用向量范数：

| 范数 | 公式 | 含义 |
|------|------|------|
| 1-范数 | $\|x\|_1 = \sum_{i=1}^n |x_i|$ | 分量绝对值之和 |
| 2-范数 | $\|x\|_2 = \sqrt{\sum_{i=1}^n x_i^2}$ | 欧氏距离 |
| ∞-范数 | $\|x\|_\infty = \max_{1 \le i \le n} |x_i|$ | 绝对值最大的分量 |

### 矩阵范数

| 范数 | 公式 | 含义 |
|------|------|------|
| 1-范数 | $\|A\|_1 = \max_{1 \le j \le n} \sum_{i=1}^n |a_{ij}|$ | 最大列和 |
| ∞-范数 | $\|A\|_\infty = \max_{1 \le i \le n} \sum_{j=1}^n |a_{ij}|$ | 最大行和 |
| 2-范数 | $\|A\|_2 = \sqrt{\lambda_{\max}(A^TA)}$ | 最大奇异值 |
| F-范数 | $\|A\|_F = \sqrt{\sum_{i=1}^n \sum_{j=1}^n a_{ij}^2}$ | 所有元素平方和开根 |

### 例题

已知 $x = (3, -4, 0)^T$，$A = \begin{bmatrix} 1 & 2 \\\\ 3 & 4 \end{bmatrix}$，求 $\|x\|_1$, $\|x\|_2$, $\|x\|_\infty$ 以及 $\|A\|_1$, $\|A\|_\infty$。

### 解答

**向量范数：**

$$\|x\|_1 = |3| + |-4| + |0| = 7$$

$$\|x\|_2 = \sqrt{3^2 + (-4)^2 + 0^2} = \sqrt{9 + 16} = 5$$

$$\|x\|_\infty = \max\{|3|, |-4|, |0|\} = 4$$

**矩阵范数：**

列和：第 1 列 $|1| + |3| = 4$，第 2 列 $|2| + |4| = 6$ → $\|A\|_1 = \max\{4, 6\} = 6$

行和：第 1 行 $|1| + |2| = 3$，第 2 行 $|3| + |4| = 7$ → $\|A\|_\infty = \max\{3, 7\} = 7$

---

## 3.1 Jacobi 迭代法

> 核心思想：把 $A$ 拆成 $D - L - U$（对角 - 严格下三角 - 严格上三角），迭代格式：
>
> $$x^{(k+1)} = D^{-1}(L + U)x^{(k)} + D^{-1}b$$

### 例题

用 Jacobi 迭代法解方程组（初始向量 $x^{(0)} = (0, 0, 0)^T$，迭代 3 步）：

$$ 10x_1 - x_2 - 2x_3 = 7.2 $$
$$ -x_1 + 10x_2 - 2x_3 = 8.3 $$
$$ -x_1 - x_2 + 5x_3 = 4.2 $$

### 解答

**第一步：写出分量迭代格式**

从每个方程解出对角变量：

$$x_1^{(k+1)} = \frac{1}{10}\big(7.2 + x_2^{(k)} + 2x_3^{(k)}\big)$$

$$x_2^{(k+1)} = \frac{1}{10}\big(8.3 + x_1^{(k)} + 2x_3^{(k)}\big)$$

$$x_3^{(k+1)} = \frac{1}{5}\big(4.2 + x_1^{(k)} + x_2^{(k)}\big)$$

**第二步：迭代计算**

**k = 0**（初始）：$x^{(0)} = (0, 0, 0)^T$

**k = 1：**

$$x_1^{(1)} = \frac{1}{10}(7.2 + 0 + 0) = 0.72$$

$$x_2^{(1)} = \frac{1}{10}(8.3 + 0 + 0) = 0.83$$

$$x_3^{(1)} = \frac{1}{5}(4.2 + 0 + 0) = 0.84$$

$$x^{(1)} = (0.72, 0.83, 0.84)^T$$

**k = 2：**

$$x_1^{(2)} = \frac{1}{10}(7.2 + 0.83 + 2 \times 0.84) = \frac{7.2 + 0.83 + 1.68}{10} = 0.971$$

$$x_2^{(2)} = \frac{1}{10}(8.3 + 0.72 + 2 \times 0.84) = \frac{8.3 + 0.72 + 1.68}{10} = 1.07$$

$$x_3^{(2)} = \frac{1}{5}(4.2 + 0.72 + 0.83) = \frac{5.75}{5} = 1.15$$

$$x^{(2)} = (0.971, 1.07, 1.15)^T$$

**k = 3：**

$$x_1^{(3)} = \frac{1}{10}(7.2 + 1.07 + 2 \times 1.15) = \frac{7.2 + 1.07 + 2.30}{10} = 1.057$$

$$x_2^{(3)} = \frac{1}{10}(8.3 + 0.971 + 2 \times 1.15) = \frac{8.3 + 0.971 + 2.30}{10} = 1.157$$

$$x_3^{(3)} = \frac{1}{5}(4.2 + 0.971 + 1.07) = \frac{6.241}{5} = 1.248$$

**答：** 3 步迭代后 $x^{(3)} \approx (1.057, 1.157, 1.248)^T$（精确解为 $x = (1.1, 1.2, 1.3)^T$，正在逼近）。

---

## 3.2 Gauss-Seidel 迭代法（GS）

> 与 Jacobi 的区别：**算完一个分量立刻用**，不等一轮结束。

### 例题

用 GS 迭代法解同一方程组（初始 $x^{(0)} = (0, 0, 0)^T$，迭代 3 步）：

$$ 10x_1 - x_2 - 2x_3 = 7.2 $$
$$ -x_1 + 10x_2 - 2x_3 = 8.3 $$
$$ -x_1 - x_2 + 5x_3 = 4.2 $$

### 解答

**第一步：GS 迭代格式（注意：新值立刻用）**

$$x_1^{(k+1)} = \frac{1}{10}\big(7.2 + x_2^{(k)} + 2x_3^{(k)}\big)$$

$$x_2^{(k+1)} = \frac{1}{10}\big(8.3 + x_1^{(k+1)} + 2x_3^{(k)}\big) \quad \text{← 用刚算出的 }x_1^{(k+1)}$$

$$x_3^{(k+1)} = \frac{1}{5}\big(4.2 + x_1^{(k+1)} + x_2^{(k+1)}\big) \quad \text{← 用最新的 }x_1^{(k+1)}, x_2^{(k+1)}$$

**第二步：迭代计算**

**k = 0 → 1：**

$$x_1^{(1)} = \frac{1}{10}(7.2 + 0 + 0) = 0.72$$

$$x_2^{(1)} = \frac{1}{10}(8.3 + \textbf{0.72} + 0) = 0.902$$

$$x_3^{(1)} = \frac{1}{5}(4.2 + 0.72 + 0.902) = 1.164$$

$$x^{(1)} = (0.720, 0.902, 1.164)^T$$

**k = 1 → 2：**

$$x_1^{(2)} = \frac{1}{10}(7.2 + 0.902 + 2 \times 1.164) = 1.043$$

$$x_2^{(2)} = \frac{1}{10}(8.3 + 1.043 + 2 \times 1.164) = 1.167$$

$$x_3^{(2)} = \frac{1}{5}(4.2 + 1.043 + 1.167) = 1.282$$

$$x^{(2)} = (1.043, 1.167, 1.282)^T$$

**k = 2 → 3：**

$$x_1^{(3)} = \frac{1}{10}(7.2 + 1.167 + 2 \times 1.282) = 1.093$$

$$x_2^{(3)} = \frac{1}{10}(8.3 + 1.093 + 2 \times 1.282) = 1.196$$

$$x_3^{(3)} = \frac{1}{5}(4.2 + 1.093 + 1.196) = 1.298$$

**答：** $x^{(3)} = (1.093, 1.196, 1.298)^T$。GS 比 Jacobi 收敛更快（对比 Jacobi 第 3 步 1.057/1.157/1.248，GS 更接近精确解 1.1/1.2/1.3）。

---

## 3.3 SOR 迭代法（逐次超松弛）

> **核心思想**：在 GS 的基础上"多走一步"——GS 算出一个中间值，然后不直接用它，而是以旧值为基点、向 GS 值方向多跨一点（超松弛）或少跨一点（低松弛）。
>
> **直观理解**：GS 每次走的方向大致是对的，但步长太保守。SOR 在 GS 方向上用参数 $\omega$ 放大（或缩小）步长。
>
> $$x_i^{(k+1)} = (1-\omega)x_i^{(k)} + \omega \cdot x_{i,\text{GS}}^{(k+1)}$$
>
> - $\omega = 1$：退化为 GS
> - $\omega \in (1, 2)$：超松弛（加速收敛）
> - $\omega \in (0, 1)$：低松弛（用于 GS 不收敛的情况）
> - $\omega \notin (0, 2)$：一定不收敛

### 例题

用 SOR 迭代法（取 $\omega = 1.25$）解同一方程组：

$$ 10x_1 - x_2 - 2x_3 = 7.2 $$
$$ -x_1 + 10x_2 - 2x_3 = 8.3 $$
$$ -x_1 - x_2 + 5x_3 = 4.2 $$

初始 $x^{(0)} = (0, 0, 0)^T$，迭代 2 步（保留 4 位有效数字）。

### 解答

**第一步：写出 SOR 迭代格式**

从每个方程解出对角变量作为 GS 中间值，再用 $\omega$ 加权：

**对于 $x_1$（第 1 个分量）：**

GS 中间值（用全旧值 $x_2^{(k)}, x_3^{(k)}$，因为此时还没有新值）：

$$x_{1,\text{GS}}^{(k+1)} = \frac{1}{10}\big(7.2 + x_2^{(k)} + 2x_3^{(k)}\big)$$

SOR 更新：

$$x_1^{(k+1)} = (1-\omega)x_1^{(k)} + \omega \cdot x_{1,\text{GS}}^{(k+1)}$$

**对于 $x_2$（第 2 个分量）：**

GS 中间值（用最新 $x_1^{(k+1)}$，旧 $x_3^{(k)}$）：

$$x_{2,\text{GS}}^{(k+1)} = \frac{1}{10}\big(8.3 + x_1^{(k+1)} + 2x_3^{(k)}\big)$$

SOR 更新：

$$x_2^{(k+1)} = (1-\omega)x_2^{(k)} + \omega \cdot x_{2,\text{GS}}^{(k+1)}$$

**对于 $x_3$（第 3 个分量）：**

GS 中间值（用最新 $x_1^{(k+1)}, x_2^{(k+1)}$）：

$$x_{3,\text{GS}}^{(k+1)} = \frac{1}{5}\big(4.2 + x_1^{(k+1)} + x_2^{(k+1)}\big)$$

SOR 更新：

$$x_3^{(k+1)} = (1-\omega)x_3^{(k)} + \omega \cdot x_{3,\text{GS}}^{(k+1)}$$

---

**第二步：迭代计算**

已知 $\omega = 1.25$，$1-\omega = -0.25$。

---

**第 1 步：$k = 0 \to 1$**（$x^{(0)} = (0, 0, 0)^T$）

① 算 $x_1^{(1)}$：

$$x_{1,\text{GS}} = \frac{1}{10}(7.2 + 0 + 0) = 0.72$$

$$x_1^{(1)} = -0.25 \times 0 + 1.25 \times 0.72 = 0.9$$

② 算 $x_2^{(1)}$（使用刚算出的 $x_1^{(1)} = 0.9$）：

$$x_{2,\text{GS}} = \frac{1}{10}(8.3 + 0.9 + 0) = 0.92$$

$$x_2^{(1)} = -0.25 \times 0 + 1.25 \times 0.92 = 1.15$$

③ 算 $x_3^{(1)}$（使用 $x_1^{(1)} = 0.9$，$x_2^{(1)} = 1.15$）：

$$x_{3,\text{GS}} = \frac{1}{5}(4.2 + 0.9 + 1.15) = \frac{6.25}{5} = 1.25$$

$$x_3^{(1)} = -0.25 \times 0 + 1.25 \times 1.25 = 1.5625 \approx 1.563$$

**第 1 步结果：**

$$x^{(1)} = (0.9,\; 1.15,\; 1.563)^T$$

---

**第 2 步：$k = 1 \to 2$**（$x^{(1)} = (0.9, 1.15, 1.563)^T$）

① 算 $x_1^{(2)}$：

$$x_{1,\text{GS}} = \frac{1}{10}(7.2 + 1.15 + 2 \times 1.563) = \frac{7.2 + 1.15 + 3.126}{10} = \frac{11.476}{10} = 1.1476$$

$$x_1^{(2)} = -0.25 \times 0.9 + 1.25 \times 1.1476 = -0.225 + 1.4345 = 1.2095 \approx 1.210$$

② 算 $x_2^{(2)}$（使用 $x_1^{(2)} = 1.210$）：

$$x_{2,\text{GS}} = \frac{1}{10}(8.3 + 1.210 + 2 \times 1.563) = \frac{8.3 + 1.210 + 3.126}{10} = \frac{12.636}{10} = 1.2636$$

$$x_2^{(2)} = -0.25 \times 1.15 + 1.25 \times 1.2636 = -0.2875 + 1.5795 = 1.292 \approx 1.292$$

③ 算 $x_3^{(2)}$（使用 $x_1^{(2)} = 1.210$，$x_2^{(2)} = 1.292$）：

$$x_{3,\text{GS}} = \frac{1}{5}(4.2 + 1.210 + 1.292) = \frac{6.702}{5} = 1.3404$$

$$x_3^{(2)} = -0.25 \times 1.563 + 1.25 \times 1.3404 = -0.3908 + 1.6755 = 1.2847 \approx 1.285$$

**第 2 步结果：**

$$x^{(2)} = (1.210,\; 1.292,\; 1.285)^T$$

---

**第三步：对比与分析**

| 迭代步 | 方法 | $x_1$ | $x_2$ | $x_3$ |
|:------:|------|:-----:|:-----:|:-----:|
| 2 | Jacobi | 0.971 | 1.07 | 1.15 |
| 2 | GS | 1.043 | 1.167 | 1.282 |
| 2 | SOR ($\omega$=1.25) | **1.210** | **1.292** | **1.285** |
| — | 精确解 | 1.2 | 1.3 | 1.3 |

**分析：**

- 精确解是 $x = (1.2, 1.3, 1.3)^T$（可通过直接代入原方程组验证）
- SOR 第 2 步的 $x_3$ 已经非常接近 1.285（精确值 1.3），比 Jacobi 和 GS 都快得多
- SOR 的加速效果取决于 $\omega$ 的选取，$\omega=1.25$ 恰好对这个矩阵效果很好

**答：** 2 步 SOR 迭代后 $x^{(2)} \approx (1.210,\; 1.292,\; 1.285)^T$，明显比 Jacobi 和 GS 收敛更快。注意 $\omega$ 的选取很关键——选得不好可能比 GS 还慢，甚至发散。

---

### 三种不动点迭代法对比

| 对比项 | Jacobi | GS | SOR |
|--------|--------|----|-----|
| 更新策略 | 全用旧值 | 新值立刻用 | GS + 超松弛 |
| 收敛速度 | 最慢 | 中等 | **最快**（$\omega$ 调优时） |
| 额外参数 | 无 | 无 | $\omega$（需调试） |
| 存储 | 需存两套 x | 一套 x 原地更新 | 一套 x 原地更新 |
| 适用场景 | 并行计算 | 一般用途 | 调参加速 |

---

## Q3：SOR 的松弛因子 $\omega$ 如何确定？

### 理论范围

$\omega$ 必须在 $(0, 2)$ 内，否则 SOR **一定发散**（这是必要条件）。

| $\omega$ | 含义 | 效果 |
|:--------:|------|------|
| $0 < \omega < 1$ | 低松弛 | 减速，用于 GS 不收敛时强行收敛 |
| $\omega = 1$ | 退化为 GS | — |
| $1 < \omega < 2$ | 超松弛 | **加速收敛**（考试/实际场景） |

### 最优 $\omega$ 公式（考试重点）

如果矩阵 $A$ 是**对称正定**的，且具有**相容次序**（也称 Property A，常见于三对角矩阵和五点差分矩阵），最优松弛因子为：

$$\omega_{\text{opt}} = \frac{2}{1 + \sqrt{1 - \rho(J)^2}}$$

其中 $\rho(J)$ 是 **Jacobi 迭代矩阵的谱半径**（= Jacobi 迭代矩阵 $J = D^{-1}(L+U)$ 的特征值绝对值的最大值）。

### 例题

求 SOR 求解下面方程组的最优 $\omega$：

$$ A = \begin{bmatrix} 2 & 1 & 0 \\\\ 1 & 2 & 1 \\\\ 0 & 1 & 2 \end{bmatrix} $$

### 解答

**第一步：写出 Jacobi 迭代矩阵**

$$ D = \begin{bmatrix} 2 & 0 & 0 \\\\ 0 & 2 & 0 \\\\ 0 & 0 & 2 \end{bmatrix}, \quad L+U = \begin{bmatrix} 0 & -1 & 0 \\\\ -1 & 0 & -1 \\\\ 0 & -1 & 0 \end{bmatrix} $$

$$ J = D^{-1}(L+U) $$

$$ J = \begin{bmatrix} \frac{1}{2} & 0 & 0 \\\\ 0 & \frac{1}{2} & 0 \\\\ 0 & 0 & \frac{1}{2} \end{bmatrix} \begin{bmatrix} 0 & -1 & 0 \\\\ -1 & 0 & -1 \\\\ 0 & -1 & 0 \end{bmatrix} $$

$$ J = \begin{bmatrix} 0 & -\frac{1}{2} & 0 \\\\ -\frac{1}{2} & 0 & -\frac{1}{2} \\\\ 0 & -\frac{1}{2} & 0 \end{bmatrix} $$

**第二步：求 J 的特征值 → 谱半径**

$$ \det(\lambda I - J) = \left|\begin{array}{ccc} \lambda & \frac{1}{2} & 0 \\\\ \frac{1}{2} & \lambda & \frac{1}{2} \\\\ 0 & \frac{1}{2} & \lambda \end{array}\right| = \lambda\Big(\lambda^2 - \frac{1}{2}\Big) = 0 $$

特征值：$\lambda_1 = 0,\; \lambda_2 = \frac{1}{\sqrt{2}},\; \lambda_3 = -\frac{1}{\sqrt{2}}$

$$\rho(J) = \max|\lambda_i| = \frac{1}{\sqrt{2}} \approx 0.7071$$

**第三步：代入公式求 $\omega_{\text{opt}}$**

$$\omega_{\text{opt}} = \frac{2}{1 + \sqrt{1 - \rho(J)^2}} = \frac{2}{1 + \sqrt{1 - \frac{1}{2}}} = \frac{2}{1 + \sqrt{\frac{1}{2}}} = \frac{2}{1 + 0.7071} \approx 1.172$$

**答：** $\omega_{\text{opt}} \approx 1.17$ 时 SOR 收敛最快。

### 实际考试中

- 考题不太可能让你去求 $\omega_{\text{opt}}$（计算量太大），更可能**直接给一个 $\omega$ 值**让你按格式迭代
- 需要记住的理论点：$\omega \in (0,2)$、$\omega=1$ 退化为 GS、$\omega>1$ 加速
- 简记公式：$\omega_{\text{opt}} = \dfrac{2}{1 + \sqrt{1 - \rho(J)^2}}$

---

## 3.4 最速下降法（Steepest Descent）★★★ 考试重点

> 回忆卷原题考点。核心思路：从 $x^{(k)}$ 出发，沿**负梯度方向** $r^{(k)} = b - Ax^{(k)}$ 走最优步长 $\alpha_k$。
>
> 关键公式：
>
> $$r^{(k)} = b - Ax^{(k)} \quad \text{（残差 = 负梯度方向）}$$
>
> $$\alpha_k = \frac{\langle r^{(k)}, r^{(k)} \rangle}{\langle r^{(k)}, A r^{(k)} \rangle} \quad \text{（最优步长）}$$
>
> $$x^{(k+1)} = x^{(k)} + \alpha_k r^{(k)}$$

### 例题（模拟回忆卷 Q3）

已知方程组 $Ax = b$，其中：

$$ A = \begin{bmatrix} 1 & 2 \\\\ 2 & 1 \end{bmatrix}, \quad b = \begin{bmatrix} 3 \\\\ 3 \end{bmatrix} $$

(1) 写出最速下降法的迭代格式：$r^{(k)}$, $\alpha_k$, $x^{(k+1)}$ 的表达式。

(2) 取 $x^{(0)} = (0, 0)^T$，写出**前两步**最速下降法的计算过程（保留 4 位有效数字）。

### 解答

**(1) 迭代格式**

残差（= 负梯度方向 $-\nabla f$，其中 $f(x) = \frac{1}{2}x^T Ax - b^T x$）：

$$r^{(k)} = b - Ax^{(k)} = \begin{bmatrix} 3 \\\\ 3 \end{bmatrix} - \begin{bmatrix} 1 & 2 \\\\ 2 & 1 \end{bmatrix} \begin{bmatrix} x_1^{(k)} \\\\ x_2^{(k)} \end{bmatrix}$$

步长：

$$\alpha_k = \frac{\langle r^{(k)}, r^{(k)} \rangle}{\langle r^{(k)}, A r^{(k)} \rangle}$$

更新：

$$x^{(k+1)} = x^{(k)} + \alpha_k r^{(k)}$$

---

**(2) 前两步计算**

**第 1 步（k = 0）：**

$r^{(0)} = b - Ax^{(0)} = \begin{bmatrix} 3 \\\\ 3 \end{bmatrix} - \begin{bmatrix} 1 & 2 \\\\ 2 & 1 \end{bmatrix} \begin{bmatrix} 0 \\\\ 0 \end{bmatrix} = \begin{bmatrix} 3 \\\\ 3 \end{bmatrix}$

内积 $\langle r^{(0)}, r^{(0)} \rangle$：

$$\langle r^{(0)}, r^{(0)} \rangle = 3^2 + 3^2 = 18$$

$Ar^{(0)} = \begin{bmatrix} 1 & 2 \\\\ 2 & 1 \end{bmatrix} \begin{bmatrix} 3 \\\\ 3 \end{bmatrix} = \begin{bmatrix} 9 \\\\ 9 \end{bmatrix}$

内积 $\langle r^{(0)}, Ar^{(0)} \rangle$：

$$\langle r^{(0)}, Ar^{(0)} \rangle = 3 \times 9 + 3 \times 9 = 54$$

步长：

$$\alpha_0 = \frac{18}{54} = \frac{1}{3}$$

更新：

$$x^{(1)} = x^{(0)} + \alpha_0 r^{(0)} = \begin{bmatrix} 0 \\\\ 0 \end{bmatrix} + \frac{1}{3}\begin{bmatrix} 3 \\\\ 3 \end{bmatrix} = \begin{bmatrix} 1 \\\\ 1 \end{bmatrix}$$

**第 1 步结果：** $x^{(1)} = (1, 1)^T$

---

**第 2 步（k = 1）：**

$r^{(1)} = b - Ax^{(1)} = \begin{bmatrix} 3 \\\\ 3 \end{bmatrix} - \begin{bmatrix} 1 & 2 \\\\ 2 & 1 \end{bmatrix} \begin{bmatrix} 1 \\\\ 1 \end{bmatrix} = \begin{bmatrix} 3 \\\\ 3 \end{bmatrix} - \begin{bmatrix} 3 \\\\ 3 \end{bmatrix} = \begin{bmatrix} 0 \\\\ 0 \end{bmatrix}$

残差为零，已收敛到精确解！

**答：** $x^{(1)} = (1, 1)^T$，恰好是精确解（因为这是 2×2 对称矩阵，且初始残差恰好是最优方向）。一步就收敛了。

---

## 3.5 共轭梯度法（Conjugate Gradient）★★★ 样卷考点

> 样卷复习标注的考点。与最速下降法的关键区别：下降方向**不再是负梯度**，而是与**之前所有方向 A-共轭**的新方向。
>
> 核心流程（一步到位版）：
>
> 1. $r^{(0)} = d^{(0)} = b - Ax^{(0)}$（第一步与最速下降相同）
> 2. 之后：$\beta_{k-1} = \dfrac{\langle r^{(k)}, r^{(k)} \rangle}{\langle r^{(k-1)}, r^{(k-1)} \rangle}$（转动系数）
> 3. $d^{(k)} = r^{(k)} + \beta_{k-1} d^{(k-1)}$（新方向 = 残差 + 旧方向修正）
> 4. $\lambda_k = \dfrac{\langle r^{(k)}, r^{(k)} \rangle}{\langle d^{(k)}, A d^{(k)} \rangle}$（步长）
> 5. $x^{(k+1)} = x^{(k)} + \lambda_k d^{(k)}$

### 例题

用共轭梯度法解 $Ax = b$，其中：

$$ A = \begin{bmatrix} 4 & 1 \\\\ 1 & 3 \end{bmatrix}, \quad b = \begin{bmatrix} 1 \\\\ 2 \end{bmatrix}, \quad x^{(0)} = \begin{bmatrix} 0 \\\\ 0 \end{bmatrix} $$

### 解答

**第 1 步（k = 0）—— 与最速下降法相同**

$r^{(0)} = b - Ax^{(0)} = \begin{bmatrix} 1 \\\\ 2 \end{bmatrix}$

$d^{(0)} = r^{(0)} = \begin{bmatrix} 1 \\\\ 2 \end{bmatrix}$

$Ad^{(0)} = \begin{bmatrix} 4 & 1 \\\\ 1 & 3 \end{bmatrix} \begin{bmatrix} 1 \\\\ 2 \end{bmatrix} = \begin{bmatrix} 6 \\\\ 7 \end{bmatrix}$

步长：

$$\lambda_0 = \frac{\langle r^{(0)}, r^{(0)} \rangle}{\langle d^{(0)}, Ad^{(0)} \rangle} = \frac{1^2 + 2^2}{1 \times 6 + 2 \times 7} = \frac{5}{20} = 0.25$$

更新：

$$x^{(1)} = \begin{bmatrix} 0 \\\\ 0 \end{bmatrix} + 0.25\begin{bmatrix} 1 \\\\ 2 \end{bmatrix} = \begin{bmatrix} 0.25 \\\\ 0.5 \end{bmatrix}$$

**第 1 步结果：** $x^{(1)} = (0.25, 0.5)^T$

---

**第 2 步（k = 1）—— 共轭修正**

$r^{(1)} = b - Ax^{(1)} = \begin{bmatrix} 1 \\\\ 2 \end{bmatrix} - \begin{bmatrix} 4 & 1 \\\\ 1 & 3 \end{bmatrix} \begin{bmatrix} 0.25 \\\\ 0.5 \end{bmatrix}$

$$= \begin{bmatrix} 1 \\\\ 2 \end{bmatrix} - \begin{bmatrix} 4 \times 0.25 + 1 \times 0.5 \\\\ 1 \times 0.25 + 3 \times 0.5 \end{bmatrix} = \begin{bmatrix} 1 \\\\ 2 \end{bmatrix} - \begin{bmatrix} 1.5 \\\\ 1.75 \end{bmatrix} = \begin{bmatrix} -0.5 \\\\ 0.25 \end{bmatrix}$$

转动系数：

$$\beta_0 = \frac{\langle r^{(1)}, r^{(1)} \rangle}{\langle r^{(0)}, r^{(0)} \rangle} = \frac{(-0.5)^2 + 0.25^2}{5} = \frac{0.25 + 0.0625}{5} = \frac{0.3125}{5} = 0.0625$$

新方向（A-共轭于 $d^{(0)}$）：

$$d^{(1)} = r^{(1)} + \beta_0 d^{(0)} = \begin{bmatrix} -0.5 \\\\ 0.25 \end{bmatrix} + 0.0625\begin{bmatrix} 1 \\\\ 2 \end{bmatrix} = \begin{bmatrix} -0.4375 \\\\ 0.375 \end{bmatrix}$$

验证 A-共轭性：

$$\langle d^{(1)}, Ad^{(0)} \rangle = -0.4375 \times 6 + 0.375 \times 7 = -2.625 + 2.625 = 0 \quad \checkmark$$

$Ad^{(1)} = \begin{bmatrix} 4 & 1 \\\\ 1 & 3 \end{bmatrix} \begin{bmatrix} -0.4375 \\\\ 0.375 \end{bmatrix} = \begin{bmatrix} -1.375 \\\\ 0.6875 \end{bmatrix}$

步长：

$$\lambda_1 = \frac{\langle r^{(1)}, r^{(1)} \rangle}{\langle d^{(1)}, Ad^{(1)} \rangle} = \frac{0.3125}{(-0.4375)(-1.375) + 0.375 \times 0.6875} = \frac{0.3125}{0.6016 + 0.2578} = \frac{0.3125}{0.8594} \approx 0.3636$$

更新：

$$x^{(2)} = \begin{bmatrix} 0.25 \\\\ 0.5 \end{bmatrix} + 0.3636\begin{bmatrix} -0.4375 \\\\ 0.375 \end{bmatrix} = \begin{bmatrix} 0.0909 \\\\ 0.6364 \end{bmatrix}$$

**第 2 步结果：** $x^{(2)} \approx (0.0909, 0.6364)^T$

验证残差：$Ax^{(2)} = \begin{bmatrix} 4 \times 0.0909 + 1 \times 0.6364 \\\\ 1 \times 0.0909 + 3 \times 0.6364 \end{bmatrix} = \begin{bmatrix} 1.0000 \\\\ 2.0000 \end{bmatrix} \approx b \quad \checkmark$

**答：** 共轭梯度法 2 步精确收敛到 $x \approx (0.0909, 0.6364)^T$（理论保证：n 步内必精确收敛）。

---

### 最速下降 vs 共轭梯度 对比

| 对比项 | 最速下降法 | 共轭梯度法 |
|--------|-----------|-----------|
| 方向选择 | $r^{(k)}$（负梯度） | $r^{(k)} + \beta_{k-1}d^{(k-1)}$（A-共轭修正） |
| 方向关系 | 相邻方向正交 | 所有方向两两 A-共轭 |
| 收敛保证 | 线性收敛 | 最多 n 步精确收敛 |
| 计算量/步 | 一次矩阵-向量乘 + 两次内积 | 一次矩阵-向量乘 + 两次内积 + 方向更新 |
| 实际使用 | 少用 | **标准方法**（效果好得多） |
| 关键公式 | $\alpha_k = \frac{\langle r, r\rangle}{\langle r, Ar\rangle}$ | $\beta_k = \frac{\langle r^{(k+1)}, r^{(k+1)}\rangle}{\langle r^{(k)}, r^{(k)}\rangle}$，$d^{(k+1)} = r^{(k+1)} + \beta_k d^{(k)}$ |

---

# 四、矩阵特征值与特征向量的计算

## 方法总览

| 方法 | 求什么 | 考试热度 |
|------|--------|:--------:|
| 幂法 | 模最大特征值 + 对应特征向量 | ★★★ |
| 反幂法 | 模最小特征值 + 对应特征向量 | ★★★ |
| 原点移位法 | 靠近某值 $\mu$ 的特征值 | ★★ |
| QR 分解（Schmidt） | 全部特征值 | ★★ |
| Givens 变换 + QR | 上三角化 + QR 分解 | ★★★★★ |

---

## 4.1 幂法（Power Method）

> **用途**：求矩阵**模最大**的特征值（主特征值）及对应特征向量。
>
> **核心迭代**：$y^{(k)} = x^{(k)} / \alpha_k$（归一化），$x^{(k+1)} = A y^{(k)}$。
>
> 其中 $\alpha_k$ 取 $x^{(k)}$ 中**绝对值最大**的分量。$\alpha_k$ 收敛到主特征值 $\lambda_1$，$y^{(k)}$ 收敛到对应特征向量。

### 例题

用幂法求 $A = \begin{bmatrix} 2 & 3 \\\\ 4 & 1 \end{bmatrix}$ 的模最大特征值及特征向量。取 $x^{(0)} = (1, 1)^T$，迭代 3 步（保留 4 位有效数字）。

### 解答

**迭代格式：**
1. $\alpha_k = x^{(k)}$ 中绝对值最大的分量
2. $y^{(k)} = x^{(k)} / \alpha_k$（归一化）
3. $x^{(k+1)} = A y^{(k)}$

---

**k = 0：** $x^{(0)} = (1, 1)^T$

$\alpha_0 = \max(|1|, |1|) = 1$

$$y^{(0)} = \frac{x^{(0)}}{\alpha_0} = \begin{bmatrix} 1 \\\\ 1 \end{bmatrix}$$

$$x^{(1)} = A y^{(0)} = \begin{bmatrix} 2 & 3 \\\\ 4 & 1 \end{bmatrix} \begin{bmatrix} 1 \\\\ 1 \end{bmatrix} = \begin{bmatrix} 5 \\\\ 5 \end{bmatrix}$$

$\lambda^{(1)} \approx \alpha_0 = 1$，$v^{(1)} \approx y^{(0)} = (1, 1)^T$

---

**k = 1：** $x^{(1)} = (5, 5)^T$

$\alpha_1 = \max(|5|, |5|) = 5$

$$y^{(1)} = \frac{x^{(1)}}{5} = \begin{bmatrix} 1 \\\\ 1 \end{bmatrix}$$

$$x^{(2)} = A y^{(1)} = \begin{bmatrix} 2 & 3 \\\\ 4 & 1 \end{bmatrix} \begin{bmatrix} 1 \\\\ 1 \end{bmatrix} = \begin{bmatrix} 5 \\\\ 5 \end{bmatrix}$$

$\lambda^{(2)} \approx \alpha_1 = 5$，$v^{(2)} \approx y^{(1)} = (1, 1)^T$

**已经收敛**（$x^{(2)} = x^{(1)}$）。验证：$A(1,1)^T = (5,5)^T = 5 \cdot (1,1)^T$。主特征值 $\lambda_1 = 5$，特征向量 $v_1 = (1, 1)^T$ ✓。

---

**答：** 模最大特征值 $\lambda = 5$，对应特征向量 $v = (1, 1)^T$。

**小结：** 幂法不断用 $A$ 乘向量，使结果向主特征向量方向"旋转"，$\alpha_k$ 就是特征值的估计。原点移位法可用来加速或求其他特征值。

---

## 4.2 反幂法（Inverse Power Method）

> **用途**：求矩阵**模最小**的特征值，或**最接近某值 $\mu$** 的特征值。
>
> **核心思路**：用 $A^{-1}$ 代替 $A$ 做幂法迭代。$A^{-1}$ 的最大特征值 = $A$ 的最小特征值的倒数。
>
> **实际计算**（避免求逆）：每步解 $A x^{(k+1)} = y^{(k)}$（通常先做 LU 分解，然后每次前代回代）。

### 例题

用反幂法求 $A = \begin{bmatrix} 2 & 1 \\\\ 1 & 3 \end{bmatrix}$ 的模最小特征值。取 $x^{(0)} = (1, 0)^T$，迭代 2 步（保留 4 位有效数字）。

### 解答

先对 $A$ 做 LU 分解（后续每步都要解 $Ax = y$，一次分解反复用）：

$$A = \begin{bmatrix} 2 & 1 \\\\ 1 & 3 \end{bmatrix} = LU = \begin{bmatrix} 1 & 0 \\\\ 0.5 & 1 \end{bmatrix} \begin{bmatrix} 2 & 1 \\\\ 0 & 2.5 \end{bmatrix}$$

---

**迭代步骤（每步都一样）：**
1. $\alpha_k = x^{(k)}$ 中绝对值最大的分量
2. $y^{(k)} = x^{(k)} / \alpha_k$（归一化）
3. 解 $A x^{(k+1)} = y^{(k)}$（用 LU 分解）

---

**k = 0：** $x^{(0)} = (1, 0)^T$

$\alpha_0 = \max(|1|, |0|) = 1$

$$y^{(0)} = \begin{bmatrix} 1 \\\\ 0 \end{bmatrix}$$

解 $A x^{(1)} = y^{(0)}$（用 LU）：

$Ly = y^{(0)}$ → $\begin{bmatrix} 1 & 0 \\\\ 0.5 & 1 \end{bmatrix} \begin{bmatrix} z_1 \\\\ z_2 \end{bmatrix} = \begin{bmatrix} 1 \\\\ 0 \end{bmatrix}$ → $z_1 = 1$，$0.5 \times 1 + z_2 = 0$ → $z_2 = -0.5$

$U x^{(1)} = z$ → $\begin{bmatrix} 2 & 1 \\\\ 0 & 2.5 \end{bmatrix} \begin{bmatrix} x_1 \\\\ x_2 \end{bmatrix} = \begin{bmatrix} 1 \\\\ -0.5 \end{bmatrix}$ → $x_2 = -0.2$，$2x_1 + (-0.2) = 1$ → $x_1 = 0.6$

$$x^{(1)} = \begin{bmatrix} 0.6 \\\\ -0.2 \end{bmatrix}$$

---

**k = 1：** $x^{(1)} = (0.6, -0.2)^T$

$\alpha_1 = \max(|0.6|, |-0.2|) = 0.6$

$$y^{(1)} = \frac{x^{(1)}}{0.6} = \begin{bmatrix} 1 \\\\ -0.3333 \end{bmatrix}$$

解 $A x^{(2)} = y^{(1)}$：

$Ly = y^{(1)}$ → $z_1 = 1$，$z_2 = -0.3333 - 0.5 = -0.8333$

$U x^{(2)} = z$ → $x_2 = -0.3333$，$2x_1 + (-0.3333) = 1$ → $x_1 = 0.6667$

$$x^{(2)} = \begin{bmatrix} 0.6667 \\\\ -0.3333 \end{bmatrix}$$

---

**结果：** $\lambda_{\min} \approx 1 / \alpha_1$（因为反幂法求的是 $A^{-1}$ 的模最大特征值）

实际精确特征值：$\lambda_1 \approx 3.618$，$\lambda_2 \approx 1.382$。模最小为 $\lambda_2 \approx 1.382$。

近似：$\lambda_{\min} \approx \frac{1}{0.6} = 1.667$（第 1 步），$\approx \frac{1}{0.6667} = 1.5$（第 2 步），正在向 1.382 收敛。

**答：** 模最小特征值估值约 $1.5$（2 步），向 $1.382$ 收敛中。越接近收敛时，$\lambda_{\min} \approx 1 / \alpha_k$ 越准。

---

---

## 4.3 Jacobi 方法（求实对称矩阵全部特征值）★★★★

> **适用范围**：实对称矩阵 $A$（$A^T = A$），可同时求出**全部特征值和特征向量**。
>
> **核心思想**：通过一系列 **Givens 旋转变换**（也称 Jacobi 旋转），逐步将 $A$ 的非对角元素消为零，最终 $A^{(k)} \to \Lambda$（对角阵），对角元即为特征值。每次旋转消去当前**模最大的非对角元素**。
>
> **本质**：$A^{(k+1)} = J^T A^{(k)} J$，其中 $J$ 是 Givens 旋转矩阵。不断做**正交相似变换**，保持特征值不变。
>
> **Jacobi 旋转矩阵**（消 $a_{pq}$）：
>
> 设要消去 $a_{pq}$（$p < q$），令：
>
> $$\theta = \frac{1}{2}\arctan\left(\frac{2a_{pq}}{a_{pp} - a_{qq}}\right)$$
>
> 旋转矩阵 $J$ 在 $(p,p),(p,q),(q,p),(q,q)$ 四个位置与单位矩阵不同：
>
> $$J = \begin{bmatrix} 1 & & & & \\\\ & \ddots & & & \\\\ & & \cos\theta & \cdots & \sin\theta \\\\ & & \vdots & \ddots & \vdots \\\\ & & -\sin\theta & \cdots & \cos\theta \\\\ & & & & & \ddots \\\\ & & & & & & 1 \end{bmatrix}$$
>
> 实际计算中，直接算 $\sin\theta$ 和 $\cos\theta$：
>
> 令 $\tau = \frac{a_{qq} - a_{pp}}{2a_{pq}}$，$t = \frac{\text{sign}(\tau)}{|\tau| + \sqrt{1 + \tau^2}}$（$t = \tan\theta$），
>
> 则 $\cos\theta = \frac{1}{\sqrt{1 + t^2}}$，$\sin\theta = t \cdot \cos\theta$。
>
> **更新公式**（只影响 $p,q$ 两行两列）：
>
> $a_{pp}^{(new)} = a_{pp} - t \cdot a_{pq}$
>
> $a_{qq}^{(new)} = a_{qq} + t \cdot a_{pq}$
>
> $a_{pq}^{(new)} = a_{qp}^{(new)} = 0$
>
> 对 $i \neq p, q$：
>
> $a_{ip}^{(new)} = a_{pi}^{(new)} = a_{ip} \cdot \cos\theta + a_{iq} \cdot \sin\theta$
>
> $a_{iq}^{(new)} = a_{qi}^{(new)} = -a_{ip} \cdot \sin\theta + a_{iq} \cdot \cos\theta$

### 例题

用 Jacobi 方法求 $A = \begin{bmatrix} 2 & 1 \\\\ 1 & 2 \end{bmatrix}$ 的全部特征值和特征向量。执行 1 次 Jacobi 旋转（消去 $a_{12} = 1$）。

### 解答

**第一步：确定旋转参数（消 $a_{12}$）**

$p = 1$, $q = 2$，$a_{pp} = a_{11} = 2$，$a_{qq} = a_{22} = 2$，$a_{pq} = a_{12} = 1$

$a_{pp} = a_{qq} = 2$ → 分母 $a_{pp} - a_{qq} = 0$ → $\theta = 45^\circ$（$\frac{\pi}{4}$）

$\cos\theta = \sin\theta = \frac{1}{\sqrt{2}} \approx 0.7071$

**第二步：构造旋转矩阵**

$$J = \begin{bmatrix} \cos\theta & \sin\theta \\\\ -\sin\theta & \cos\theta \end{bmatrix} = \begin{bmatrix} \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} \\\\ -\frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} \end{bmatrix}$$

**第三步：正交相似变换 $A^{(1)} = J^T A J$**

先算 $J^T A = \begin{bmatrix} \frac{1}{\sqrt{2}} & -\frac{1}{\sqrt{2}} \\\\ \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} \end{bmatrix} \begin{bmatrix} 2 & 1 \\\\ 1 & 2 \end{bmatrix}$

$$= \begin{bmatrix} \frac{2}{\sqrt{2}} - \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} - \frac{2}{\sqrt{2}} \\\\ \frac{2}{\sqrt{2}} + \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} + \frac{2}{\sqrt{2}} \end{bmatrix} = \begin{bmatrix} \frac{1}{\sqrt{2}} & -\frac{1}{\sqrt{2}} \\\\ \frac{3}{\sqrt{2}} & \frac{3}{\sqrt{2}} \end{bmatrix}$$

再算 $A^{(1)} = (J^T A) \cdot J = \begin{bmatrix} \frac{1}{\sqrt{2}} & -\frac{1}{\sqrt{2}} \\\\ \frac{3}{\sqrt{2}} & \frac{3}{\sqrt{2}} \end{bmatrix} \begin{bmatrix} \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} \\\\ -\frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} \end{bmatrix}$

$$= \begin{bmatrix} \frac{1}{2} + \frac{1}{2} & \frac{1}{2} - \frac{1}{2} \\\\ \frac{3}{2} - \frac{3}{2} & \frac{3}{2} + \frac{3}{2} \end{bmatrix} = \begin{bmatrix} 1 & 0 \\\\ 0 & 3 \end{bmatrix}$$

**第四步：读取特征值和特征向量**

$$A^{(1)} = \begin{bmatrix} 1 & 0 \\\\ 0 & 3 \end{bmatrix}$$

已对角化！特征值为 $\lambda_1 = 1$，$\lambda_2 = 3$。

特征向量矩阵 $Q = J$（旋转矩阵的乘积，这里只旋转了一次）：

$$Q = \begin{bmatrix} \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} \\\\ -\frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} \end{bmatrix}$$

第一列对应 $\lambda_1 = 1$：$v_1 = \left(\frac{1}{\sqrt{2}}, -\frac{1}{\sqrt{2}}\right)^T$

第二列对应 $\lambda_2 = 3$：$v_2 = \left(\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}}\right)^T$

**验证：**

$A v_1 = \begin{bmatrix} 2 & 1 \\\\ 1 & 2 \end{bmatrix} \begin{bmatrix} \frac{1}{\sqrt{2}} \\\\ -\frac{1}{\sqrt{2}} \end{bmatrix} = \begin{bmatrix} \frac{2}{\sqrt{2}} - \frac{1}{\sqrt{2}} \\\\ \frac{1}{\sqrt{2}} - \frac{2}{\sqrt{2}} \end{bmatrix} = \begin{bmatrix} \frac{1}{\sqrt{2}} \\\\ -\frac{1}{\sqrt{2}} \end{bmatrix} = 1 \cdot v_1$ ✓

$A v_2 = \begin{bmatrix} 2 & 1 \\\\ 1 & 2 \end{bmatrix} \begin{bmatrix} \frac{1}{\sqrt{2}} \\\\ \frac{1}{\sqrt{2}} \end{bmatrix} = \begin{bmatrix} \frac{3}{\sqrt{2}} \\\\ \frac{3}{\sqrt{2}} \end{bmatrix} = 3 \cdot v_2$ ✓

**答：** 一次旋转即得精确解：$\lambda_1 = 1$，$\lambda_2 = 3$。特征向量如上。

---

### Jacobi 法与幂法/QR 法对比

| 方法 | 求什么 | 适用矩阵 | 收敛速度 |
|------|--------|----------|----------|
| 幂法 | 模最大特征值 + 向量 | 任意（可对角化） | 线性 |
| 反幂法 | 模最小 / 靠近 $\mu$ 的特征值 | 任意 | 线性 |
| **Jacobi** | **全部特征值 + 特征向量** | **实对称** | **二次收敛** |
| QR 迭代 | 全部特征值 | 任意 | 立方收敛（带原点移位） |

> Jacobi 方法对**实对称矩阵**特别有效——每次旋转消去最大非对角元，非对角元素的平方和单调递减。虽然实际计算中每步都要搜索最大非对角元，但对小矩阵手算非常直观。

---
## 4.4 QR 分解（Givens 变换 + QR）★★★ 考试重点

> 回忆卷 Q4 原题！关键步骤：
> 1. **Givens 旋转**——通过旋转矩阵 $V$ 逐个消去下三角元素，得 $R$（上三角）
> 2. **QR 分解**——$Q = V_1^T V_2^T \ldots$，满足 $A = QR$
> 3. **QR 迭代**——$A^{(k+1)} = RQ$，不断迭代收敛到特征值

### Givens 旋转矩阵

消去位置 $(i, j)$ 的元素 $h_{ij}$ 时，旋转矩阵取：

$$ V = \begin{bmatrix} \cos\theta & \sin\theta \\\\ -\sin\theta & \cos\theta \end{bmatrix}, \quad \cos\theta = \frac{h_{jj}}{r}, \quad \sin\theta = \frac{h_{ij}}{r}, \quad r = \sqrt{h_{jj}^2 + h_{ij}^2} $$

左乘 $V$ 的效果：把第 $j$ 列的第 $i$ 行元素消为零。

### 例题（模拟回忆卷 Q4）

给定矩阵：

$$ A = \begin{bmatrix} 1 & 1 & 0 \\\\ 1 & 1 & 1 \\\\ 0 & 1 & 1 \end{bmatrix} $$

(1) 用 Givens 变换将 $A$ 化为上三角矩阵，写出每个 Givens 旋转矩阵 $G$。

(2) 写出 $A$ 的 QR 分解，并求 QR 算法的下一步迭代矩阵 $A^{(1)} = RQ$。

### 解答 (1)

目标是消去下三角元素 $a_{21}$ 和 $a_{32}$。

---

**第 1 次 Givens 旋转：消去 $a_{21} = 1$**

作用于第 1 列，旋转行 1 和行 2：

$$r = \sqrt{a_{11}^2 + a_{21}^2} = \sqrt{1^2 + 1^2} = \sqrt{2}$$

$$\cos\theta_1 = \frac{a_{11}}{r} = \frac{1}{\sqrt{2}},\quad \sin\theta_1 = \frac{a_{21}}{r} = \frac{1}{\sqrt{2}}$$

旋转矩阵（嵌入 3×3 单位阵，作用在行 1、行 2）：

$$ G_1 = \begin{bmatrix} \cos\theta_1 & \sin\theta_1 & 0 \\\\ -\sin\theta_1 & \cos\theta_1 & 0 \\\\ 0 & 0 & 1 \end{bmatrix} = \begin{bmatrix} \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} & 0 \\\\ -\frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} & 0 \\\\ 0 & 0 & 1 \end{bmatrix} $$

计算 $A_1 = G_1 A$：

第一行：$\frac{1}{\sqrt{2}}[1,1,0] + \frac{1}{\sqrt{2}}[1,1,1] = [\frac{2}{\sqrt{2}}, \frac{2}{\sqrt{2}}, \frac{1}{\sqrt{2}}] = [\sqrt{2}, \sqrt{2}, \frac{1}{\sqrt{2}}]$

第二行：$-\frac{1}{\sqrt{2}}[1,1,0] + \frac{1}{\sqrt{2}}[1,1,1] = [0, 0, \frac{1}{\sqrt{2}}]$

第三行不变：$[0, 1, 1]$

$$ A_1 = \begin{bmatrix} \sqrt{2} & \sqrt{2} & \frac{1}{\sqrt{2}} \\\\ 0 & 0 & \frac{1}{\sqrt{2}} \\\\ 0 & 1 & 1 \end{bmatrix} $$

---

**第 2 次 Givens 旋转：消去 $a_{32}^{(1)} = 1$**

作用于第 2 列，旋转行 2 和行 3：

$$r = \sqrt{(a_{22}^{(1)})^2 + (a_{32}^{(1)})^2} = \sqrt{0^2 + 1^2} = 1$$

$$\cos\theta_2 = \frac{0}{1} = 0,\quad \sin\theta_2 = \frac{1}{1} = 1$$

$$ G_2 = \begin{bmatrix} 1 & 0 & 0 \\\\ 0 & \cos\theta_2 & \sin\theta_2 \\\\ 0 & -\sin\theta_2 & \cos\theta_2 \end{bmatrix} = \begin{bmatrix} 1 & 0 & 0 \\\\ 0 & 0 & 1 \\\\ 0 & -1 & 0 \end{bmatrix} $$

计算 $R = G_2 A_1$：

$$R = \begin{bmatrix} \sqrt{2} & \sqrt{2} & \frac{1}{\sqrt{2}} \\\\ 0 & 1 & 1 \\\\ 0 & 0 & -\frac{1}{\sqrt{2}} \end{bmatrix}$$

**第 (1) 问完成：** 上三角矩阵 $R$ 如上，使用的 Givens 矩阵为 $G_1$ 和 $G_2$。

---

### 解答 (2)

QR 分解：$R = G_2 G_1 A$，且 $Q = G_1^T G_2^T$（因为 Givens 矩阵正交，$G^{-1} = G^T$）。

$$Q = G_1^T G_2^T = \begin{bmatrix} \frac{1}{\sqrt{2}} & -\frac{1}{\sqrt{2}} & 0 \\\\ \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} & 0 \\\\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} 1 & 0 & 0 \\\\ 0 & 0 & -1 \\\\ 0 & 1 & 0 \end{bmatrix} = \begin{bmatrix} \frac{1}{\sqrt{2}} & -\frac{1}{\sqrt{2}} \cdot 0 & -\frac{1}{\sqrt{2}} \cdot (-1) = \frac{1}{\sqrt{2}} \\\\ \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} \cdot 0 & \frac{1}{\sqrt{2}} \cdot (-1) = -\frac{1}{\sqrt{2}} \\\\ 0 & 1 & 0 \end{bmatrix}$$

即：

$$ Q = \begin{bmatrix} \frac{1}{\sqrt{2}} & 0 & \frac{1}{\sqrt{2}} \\\\ \frac{1}{\sqrt{2}} & 0 & -\frac{1}{\sqrt{2}} \\\\ 0 & 1 & 0 \end{bmatrix} $$

QR 迭代下一步（回忆卷考点）：

$$A^{(1)} = RQ$$

$$A^{(1)} = \begin{bmatrix} \sqrt{2} & \sqrt{2} & \frac{1}{\sqrt{2}} \\\\ 0 & 1 & 1 \\\\ 0 & 0 & -\frac{1}{\sqrt{2}} \end{bmatrix} \begin{bmatrix} \frac{1}{\sqrt{2}} & 0 & \frac{1}{\sqrt{2}} \\\\ \frac{1}{\sqrt{2}} & 0 & -\frac{1}{\sqrt{2}} \\\\ 0 & 1 & 0 \end{bmatrix}$$

计算矩阵乘法：

第一行第一列：$\sqrt{2} \cdot \frac{1}{\sqrt{2}} + \sqrt{2} \cdot \frac{1}{\sqrt{2}} + \frac{1}{\sqrt{2}} \cdot 0 = 1 + 1 + 0 = 2$

第一行第二列：$\sqrt{2} \cdot 0 + \sqrt{2} \cdot 0 + \frac{1}{\sqrt{2}} \cdot 1 = \frac{1}{\sqrt{2}}$

第一行第三列：$\sqrt{2} \cdot \frac{1}{\sqrt{2}} + \sqrt{2} \cdot (-\frac{1}{\sqrt{2}}) + \frac{1}{\sqrt{2}} \cdot 0 = 1 - 1 + 0 = 0$

第二行第一列：$0 \cdot \frac{1}{\sqrt{2}} + 1 \cdot \frac{1}{\sqrt{2}} + 1 \cdot 0 = \frac{1}{\sqrt{2}}$

第二行第二列：$0 \cdot 0 + 1 \cdot 0 + 1 \cdot 1 = 1$

第二行第三列：$0 \cdot \frac{1}{\sqrt{2}} + 1 \cdot (-\frac{1}{\sqrt{2}}) + 1 \cdot 0 = -\frac{1}{\sqrt{2}}$

第三行第一列：$0 + 0 + (-\frac{1}{\sqrt{2}}) \cdot 0 = 0$

第三行第二列：$0 + 0 + (-\frac{1}{\sqrt{2}}) \cdot 1 = -\frac{1}{\sqrt{2}}$

第三行第三列：$0 + 0 + (-\frac{1}{\sqrt{2}}) \cdot 0 = 0$

$$ A^{(1)} = \begin{bmatrix} 2 & \frac{1}{\sqrt{2}} & 0 \\\\ \frac{1}{\sqrt{2}} & 1 & -\frac{1}{\sqrt{2}} \\\\ 0 & -\frac{1}{\sqrt{2}} & 0 \end{bmatrix} $$

**答：** QR 分解为 $A = QR$，$A^{(1)} = RQ$ 如上。随着迭代 $A^{(k)} \to$ 对角特征值矩阵。

---

### Schmidt 正交化求 QR 分解 ★★★★

> **核心思想**：对矩阵 $A$ 的列向量做 Gram-Schmidt 正交化，正交化后的向量组成 $Q$，正交化系数组成 $R$。
>
> 设 $A = [a_1 \ a_2 \ \cdots \ a_n]$，步骤：
>
> 1. **正交化**（不归一）：
>    $u_1 = a_1$
>    $u_k = a_k - \sum_{j=1}^{k-1} \frac{\langle a_k, u_j \rangle}{\langle u_j, u_j \rangle} u_j$（$k = 2, \ldots, n$）
>
> 2. **归一化**：$q_k = \dfrac{u_k}{\|u_k\|}$ → $Q = [q_1 \ q_2 \ \cdots \ q_n]$
>
> 3. **$R$ 的计算**：$r_{ij} = \langle q_i, a_j \rangle$（$i \le j$），$r_{ij} = 0$（$i > j$）。即 $R$ 上三角，$A = QR$。
>
>   简便算法：$r_{jj} = \|u_j\|$，$r_{ij} = \langle q_i, a_j \rangle$（$i < j$）。

### 例题

用 **Schmidt 正交化** 求 $A = \begin{bmatrix} 1 & 1 & 0 \\\\ 1 & 1 & 1 \\\\ 0 & 1 & 1 \end{bmatrix}$ 的 QR 分解。

### 解答

**第一步：提取列向量**

$$a_1 = \begin{bmatrix} 1 \\\\ 1 \\\\ 0 \end{bmatrix},\quad a_2 = \begin{bmatrix} 1 \\\\ 1 \\\\ 1 \end{bmatrix},\quad a_3 = \begin{bmatrix} 0 \\\\ 1 \\\\ 1 \end{bmatrix}$$

---

**第二步：正交化（逐列减去投影）**

**$u_1 = a_1$**

$$u_1 = \begin{bmatrix} 1 \\\\ 1 \\\\ 0 \end{bmatrix}$$

---

**$u_2 = a_2 - \dfrac{\langle a_2, u_1 \rangle}{\langle u_1, u_1 \rangle} u_1$**

内积：$\langle a_2, u_1 \rangle = 1 \cdot 1 + 1 \cdot 1 + 1 \cdot 0 = 2$

$\langle u_1, u_1 \rangle = 1^2 + 1^2 + 0^2 = 2$

$$u_2 = \begin{bmatrix} 1 \\\\ 1 \\\\ 1 \end{bmatrix} - \frac{2}{2}\begin{bmatrix} 1 \\\\ 1 \\\\ 0 \end{bmatrix} = \begin{bmatrix} 1 \\\\ 1 \\\\ 1 \end{bmatrix} - \begin{bmatrix} 1 \\\\ 1 \\\\ 0 \end{bmatrix} = \begin{bmatrix} 0 \\\\ 0 \\\\ 1 \end{bmatrix}$$

---

**$u_3 = a_3 - \dfrac{\langle a_3, u_1 \rangle}{\langle u_1, u_1 \rangle} u_1 - \dfrac{\langle a_3, u_2 \rangle}{\langle u_2, u_2 \rangle} u_2$**

$\langle a_3, u_1 \rangle = 0 \cdot 1 + 1 \cdot 1 + 1 \cdot 0 = 1$

$\langle a_3, u_2 \rangle = 0 \cdot 0 + 1 \cdot 0 + 1 \cdot 1 = 1$

$\langle u_2, u_2 \rangle = 0^2 + 0^2 + 1^2 = 1$

$$u_3 = \begin{bmatrix} 0 \\\\ 1 \\\\ 1 \end{bmatrix} - \frac{1}{2}\begin{bmatrix} 1 \\\\ 1 \\\\ 0 \end{bmatrix} - \frac{1}{1}\begin{bmatrix} 0 \\\\ 0 \\\\ 1 \end{bmatrix} = \begin{bmatrix} 0 \\\\ 1 \\\\ 1 \end{bmatrix} - \begin{bmatrix} 0.5 \\\\ 0.5 \\\\ 0 \end{bmatrix} - \begin{bmatrix} 0 \\\\ 0 \\\\ 1 \end{bmatrix} = \begin{bmatrix} -0.5 \\\\ 0.5 \\\\ 0 \end{bmatrix}$$

---

**第三步：归一化**

$\|u_1\| = \sqrt{2}$，$\|u_2\| = 1$，$\|u_3\| = \sqrt{0.25 + 0.25 + 0} = \sqrt{0.5} = \frac{1}{\sqrt{2}}$

$$q_1 = \frac{u_1}{\sqrt{2}} = \begin{bmatrix} \frac{1}{\sqrt{2}} \\\\ \frac{1}{\sqrt{2}} \\\\ 0 \end{bmatrix}$$

$$q_2 = u_2 = \begin{bmatrix} 0 \\\\ 0 \\\\ 1 \end{bmatrix}$$

$$q_3 = \frac{u_3}{1/\sqrt{2}} = \sqrt{2}\begin{bmatrix} -0.5 \\\\ 0.5 \\\\ 0 \end{bmatrix} = \begin{bmatrix} -\frac{1}{\sqrt{2}} \\\\ \frac{1}{\sqrt{2}} \\\\ 0 \end{bmatrix}$$

---

**第四步：计算 $R$**

$r_{11} = \|u_1\| = \sqrt{2}$

$r_{22} = \|u_2\| = 1$

$r_{33} = \|u_3\| = \frac{1}{\sqrt{2}}$

$r_{12} = \langle q_1, a_2 \rangle = \frac{1}{\sqrt{2}} \cdot 1 + \frac{1}{\sqrt{2}} \cdot 1 + 0 \cdot 1 = \frac{2}{\sqrt{2}} = \sqrt{2}$

$r_{13} = \langle q_1, a_3 \rangle = \frac{1}{\sqrt{2}} \cdot 0 + \frac{1}{\sqrt{2}} \cdot 1 + 0 \cdot 1 = \frac{1}{\sqrt{2}}$

$r_{23} = \langle q_2, a_3 \rangle = 0 \cdot 0 + 0 \cdot 1 + 1 \cdot 1 = 1$

其余 $r_{21} = r_{31} = r_{32} = 0$（下三角全零）。

---

**第五步：写出 QR 分解**

$$Q = \begin{bmatrix} \frac{1}{\sqrt{2}} & 0 & -\frac{1}{\sqrt{2}} \\\\ \frac{1}{\sqrt{2}} & 0 & \frac{1}{\sqrt{2}} \\\\ 0 & 1 & 0 \end{bmatrix},\quad R = \begin{bmatrix} \sqrt{2} & \sqrt{2} & \frac{1}{\sqrt{2}} \\\\ 0 & 1 & 1 \\\\ 0 & 0 & \frac{1}{\sqrt{2}} \end{bmatrix}$$

**验证 $Q^T Q = I$：**

$q_1^T q_1 = \frac{1}{2} + \frac{1}{2} + 0 = 1$ ✓

$q_1^T q_2 = 0 + 0 + 0 = 0$ ✓

$q_1^T q_3 = -\frac{1}{2} + \frac{1}{2} + 0 = 0$ ✓

$q_2^T q_3 = 0 + 0 + 0 = 0$ ✓

**验证 $A = QR$**（以第一列为例）：

$Q r_1 = \sqrt{2} \cdot \begin{bmatrix} \frac{1}{\sqrt{2}} \\\\ \frac{1}{\sqrt{2}} \\\\ 0 \end{bmatrix} = \begin{bmatrix} 1 \\\\ 1 \\\\ 0 \end{bmatrix} = a_1$ ✓

**答：** $A = QR$ 如上。注意与前面 Givens 法得到的 $Q$ 的第三列符号相反（$-\frac{1}{\sqrt{2}}$ vs $+\frac{1}{\sqrt{2}}$），这在 QR 分解中是允许的——$Q$ 的列只差一个符号时仍满足 $Q^T Q = I$。

---
### Householder 变换求 QR 分解 ★★★

> **核心思想**：Householder 变换 = 镜像反射。用一个正交对称矩阵 $H = I - 2\frac{v v^T}{v^T v}$，将矩阵**整列**消去对角线以下元素。
>
> $H$ 的性质：$H^T = H$，$H^T H = I$（正交 + 对称 = 自身的逆）。
>
> **对单个向量** $x$，构造 $H$ 使其反射到 $e_1$ 方向：
>
> 1. $\sigma = \|x\|$（2-范数）
> 2. $v = x + \text{sign}(x_1) \cdot \sigma \cdot e_1$
> 3. $H = I - 2\frac{v v^T}{v^T v}$，则 $Hx = -\text{sign}(x_1) \cdot \sigma \cdot e_1$
>
> **对矩阵** $A_{m \times n}$ 逐列做：$H_n \cdots H_2 H_1 A = R$（上三角），$Q = H_1 H_2 \cdots H_n$。

### 例题

用 **Householder 变换** 求 $A = \begin{bmatrix} 1 & 1 & 0 \\\\ 1 & 1 & 1 \\\\ 0 & 1 & 1 \end{bmatrix}$ 的 QR 分解（与前文 Givens/Schmidt 同一矩阵，便于对比）。

### 解答

---

**第 1 次反射：处理第 1 列 $a_1 = (1, 1, 0)^T$**

$\sigma_1 = \|a_1\| = \sqrt{1^2 + 1^2 + 0^2} = \sqrt{2}$

$v_1 = a_1 + \sigma_1 e_1$（$a_1$ 第一分量 $> 0$，取正号）：

$$v_1 = \begin{bmatrix} 1 \\\\ 1 \\\\ 0 \end{bmatrix} + \sqrt{2}\begin{bmatrix} 1 \\\\ 0 \\\\ 0 \end{bmatrix} = \begin{bmatrix} 1 + \sqrt{2} \\\\ 1 \\\\ 0 \end{bmatrix}$$

计算 $v_1^T v_1 = (1 + \sqrt{2})^2 + 1^2 + 0^2 = 3 + 2\sqrt{2} + 1 = 4 + 2\sqrt{2}$

$\beta_1 = \frac{2}{v_1^T v_1} = \frac{2}{4 + 2\sqrt{2}} = \frac{2(4 - 2\sqrt{2})}{16 - 8} = 1 - \frac{1}{\sqrt{2}}$

$H_1 = I - \beta_1 v_1 v_1^T$。先算 $v_1 v_1^T$：

$$v_1 v_1^T = \begin{bmatrix} (1+\sqrt{2})^2 & 1+\sqrt{2} & 0 \\\\ 1+\sqrt{2} & 1 & 0 \\\\ 0 & 0 & 0 \end{bmatrix} = \begin{bmatrix} 3 + 2\sqrt{2} & 1 + \sqrt{2} & 0 \\\\ 1 + \sqrt{2} & 1 & 0 \\\\ 0 & 0 & 0 \end{bmatrix}$$

$\beta_1 v_1 v_1^T$ 各元素（结合 $\beta_1 = 1 - \frac{1}{\sqrt{2}}$ 化简）：

$(1,1)$ 位置：$(1 - \frac{1}{\sqrt{2}})(3 + 2\sqrt{2}) = 3 + 2\sqrt{2} - \frac{3}{\sqrt{2}} - 2 = 1 + 2\sqrt{2} - \frac{3}{\sqrt{2}}$

$\frac{3}{\sqrt{2}}$ 可写为 $\frac{3\sqrt{2}}{2}$，较为繁琐。改用**不求 $H$ 显式，直接用向量公式更新**的方法（更适合手算）。

---

**向量更新法（推荐手算用）：**

对矩阵每一列 $a_j$，$H a_j = a_j - \beta (v^T a_j) v$。

先算三个内积 $v_1^T a_j$：

$v_1^T a_1 = (1+\sqrt{2}) \cdot 1 + 1 \cdot 1 + 0 \cdot 0 = 2 + \sqrt{2}$

$v_1^T a_2 = (1+\sqrt{2}) \cdot 1 + 1 \cdot 1 + 0 \cdot 1 = 2 + \sqrt{2}$

$v_1^T a_3 = (1+\sqrt{2}) \cdot 0 + 1 \cdot 1 + 0 \cdot 1 = 1$

系数：$\beta_1 v_1^T a_1 = \big(1 - \frac{1}{\sqrt{2}}\big)(2 + \sqrt{2}) = (2 + \sqrt{2}) - \frac{2 + \sqrt{2}}{\sqrt{2}} = 2 + \sqrt{2} - \sqrt{2} - 1 = 1$

$\beta_1 v_1^T a_3 = \big(1 - \frac{1}{\sqrt{2}}\big) \times 1 = 1 - \frac{1}{\sqrt{2}}$

更新各列（$H_1 a_j = a_j - \beta_1(v_1^T a_j) v_1$）：

**$j = 1$：** $H_1 a_1 = \begin{bmatrix} 1 \\\\ 1 \\\\ 0 \end{bmatrix} - 1 \cdot \begin{bmatrix} 1 + \sqrt{2} \\\\ 1 \\\\ 0 \end{bmatrix} = \begin{bmatrix} -\sqrt{2} \\\\ 0 \\\\ 0 \end{bmatrix}$（消为只剩第一分量 √）

**$j = 2$：** $H_1 a_2 = \begin{bmatrix} 1 \\\\ 1 \\\\ 1 \end{bmatrix} - 1 \cdot \begin{bmatrix} 1 + \sqrt{2} \\\\ 1 \\\\ 0 \end{bmatrix} = \begin{bmatrix} -\sqrt{2} \\\\ 0 \\\\ 1 \end{bmatrix}$

**$j = 3$：** $H_1 a_3 = \begin{bmatrix} 0 \\\\ 1 \\\\ 1 \end{bmatrix} - \big(1 - \frac{1}{\sqrt{2}}\big)\begin{bmatrix} 1 + \sqrt{2} \\\\ 1 \\\\ 0 \end{bmatrix}$

第一分量：$0 - \big(1 - \frac{1}{\sqrt{2}}\big)(1 + \sqrt{2}) = -\big(1 + \sqrt{2} - \frac{1}{\sqrt{2}} - 1\big) = -\big(\sqrt{2} - \frac{1}{\sqrt{2}}\big) = -\frac{1}{\sqrt{2}}$

第二分量：$1 - \big(1 - \frac{1}{\sqrt{2}}\big) \times 1 = \frac{1}{\sqrt{2}}$

第三分量：$1 - 0 = 1$

$$H_1 a_3 = \begin{bmatrix} -\frac{1}{\sqrt{2}} \\\\ \frac{1}{\sqrt{2}} \\\\ 1 \end{bmatrix}$$

**第 1 次反射后：**

$$A_1 = H_1 A = \begin{bmatrix} -\sqrt{2} & -\sqrt{2} & -\frac{1}{\sqrt{2}} \\\\ 0 & 0 & \frac{1}{\sqrt{2}} \\\\ 0 & 1 & 1 \end{bmatrix}$$

---

**第 2 次反射：处理第 2 列的子块**

取 $A_1$ 右下 $2 \times 2$ 部分的第 2 列：$\tilde{a}_2 = \begin{bmatrix} a_{22}^{(1)} \\\\ a_{32}^{(1)} \end{bmatrix} = \begin{bmatrix} 0 \\\\ 1 \end{bmatrix}$

$\sigma_2 = \|\tilde{a}_2\| = 1$

$v_2 = \tilde{a}_2 + \sigma_2 e_1 = \begin{bmatrix} 0 \\\\ 1 \end{bmatrix} + \begin{bmatrix} 1 \\\\ 0 \end{bmatrix} = \begin{bmatrix} 1 \\\\ 1 \end{bmatrix}$，$v_2^T v_2 = 2$，$\beta_2 = 1$

$\tilde{H}_2 = I_2 - \frac{2}{2} \begin{bmatrix} 1 \\\\ 1 \end{bmatrix}\begin{bmatrix} 1 & 1 \end{bmatrix} = \begin{bmatrix} 0 & -1 \\\\ -1 & 0 \end{bmatrix}$

嵌入 $3 \times 3$：

$$H_2 = \begin{bmatrix} 1 & 0 & 0 \\\\ 0 & 0 & -1 \\\\ 0 & -1 & 0 \end{bmatrix}$$

---

**计算 $R = H_2 A_1$：**

第一行：$[1, 0, 0] \cdot A_1 = [-\sqrt{2}, -\sqrt{2}, -\frac{1}{\sqrt{2}}]$

第二行：$[0, 0, -1] \cdot A_1 = -[0, 1, 1] = [0, -1, -1]$

第三行：$[0, -1, 0] \cdot A_1 = -[0, 0, \frac{1}{\sqrt{2}}] = [0, 0, -\frac{1}{\sqrt{2}}]$

$$R = \begin{bmatrix} -\sqrt{2} & -\sqrt{2} & -\frac{1}{\sqrt{2}} \\\\ 0 & -1 & -1 \\\\ 0 & 0 & -\frac{1}{\sqrt{2}} \end{bmatrix}$$

---

**计算 $Q = H_1 H_2$**

先用 $\beta_1 v_1 v_1^T$ 化简求 $H_1$ 的显式形式。将 $\beta_1 v_1 v_1^T$ 各元素有理化后：

$$\beta_1 v_1 v_1^T = \begin{bmatrix} 1 + \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} & 0 \\\\ \frac{1}{\sqrt{2}} & 1 - \frac{1}{\sqrt{2}} & 0 \\\\ 0 & 0 & 0 \end{bmatrix}$$

于是：

$$H_1 = I - \beta_1 v_1 v_1^T = \begin{bmatrix} -\frac{1}{\sqrt{2}} & -\frac{1}{\sqrt{2}} & 0 \\\\ -\frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} & 0 \\\\ 0 & 0 & 1 \end{bmatrix}$$

验证 $H_1 a_1 = [-\frac{1}{\sqrt{2}} - \frac{1}{\sqrt{2}}, -\frac{1}{\sqrt{2}} + \frac{1}{\sqrt{2}}, 0]^T = [-\sqrt{2}, 0, 0]^T$ ✓

---

$Q = H_1 H_2 = \begin{bmatrix} -\frac{1}{\sqrt{2}} & -\frac{1}{\sqrt{2}} & 0 \\\\ -\frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} & 0 \\\\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} 1 & 0 & 0 \\\\ 0 & 0 & -1 \\\\ 0 & -1 & 0 \end{bmatrix}$

逐列计算：

第 1 列：$H_1 \begin{bmatrix} 1 \\\\ 0 \\\\ 0 \end{bmatrix} = \begin{bmatrix} -\frac{1}{\sqrt{2}} \\\\ -\frac{1}{\sqrt{2}} \\\\ 0 \end{bmatrix}$

第 2 列：$H_1 \begin{bmatrix} 0 \\\\ 0 \\\\ -1 \end{bmatrix} = -H_1 e_3 = \begin{bmatrix} 0 \\\\ 0 \\\\ -1 \end{bmatrix}$

第 3 列：$H_1 \begin{bmatrix} 0 \\\\ -1 \\\\ 0 \end{bmatrix} = -H_1 e_2 = -\begin{bmatrix} -\frac{1}{\sqrt{2}} \\\\ \frac{1}{\sqrt{2}} \\\\ 0 \end{bmatrix} = \begin{bmatrix} \frac{1}{\sqrt{2}} \\\\ -\frac{1}{\sqrt{2}} \\\\ 0 \end{bmatrix}$

$$Q = \begin{bmatrix} -\frac{1}{\sqrt{2}} & 0 & \frac{1}{\sqrt{2}} \\\\ -\frac{1}{\sqrt{2}} & 0 & -\frac{1}{\sqrt{2}} \\\\ 0 & -1 & 0 \end{bmatrix}$$

---

**验证 $Q^T Q = I$：**

各列模长均为 $1$（$\frac{1}{2} + \frac{1}{2} + 0 = 1$），两两正交（第 1、3 列：$-\frac{1}{2} + \frac{1}{2} + 0 = 0$）✓

**验证 $A = QR$**（以第 2 列为例）：

$Q \cdot r_2 = (-\sqrt{2})\begin{bmatrix} -1/\sqrt{2} \\\\ -1/\sqrt{2} \\\\ 0 \end{bmatrix} + (-1)\begin{bmatrix} 0 \\\\ 0 \\\\ -1 \end{bmatrix} + 0 \cdot q_3 = \begin{bmatrix} 1 \\\\ 1 \\\\ 0 \end{bmatrix} + \begin{bmatrix} 0 \\\\ 0 \\\\ 1 \end{bmatrix} = \begin{bmatrix} 1 \\\\ 1 \\\\ 1 \end{bmatrix} = a_2$ ✓

---

**答：** 

$$Q = \begin{bmatrix} -\frac{1}{\sqrt{2}} & 0 & \frac{1}{\sqrt{2}} \\\\ -\frac{1}{\sqrt{2}} & 0 & -\frac{1}{\sqrt{2}} \\\\ 0 & -1 & 0 \end{bmatrix}, \quad R = \begin{bmatrix} -\sqrt{2} & -\sqrt{2} & -\frac{1}{\sqrt{2}} \\\\ 0 & -1 & -1 \\\\ 0 & 0 & -\frac{1}{\sqrt{2}} \end{bmatrix}$$

与前文 Schmidt/Givens 的结果相比，$Q$ 各列的符号可能不同（$R$ 中 $r_{ii}$ 为负时对应 $q_i$ 反号），但 $A = QR$ 均成立。Householder 法的核心优势是**数值稳定性最好**——舍入误差累积最小，是实际工程中的首选方法。


### QR 分解方法对比

| 方法 | 关键操作 | 优点 | 缺点 |
|------|----------|------|------|
| Schmidt 正交化 | 逐列正交化 + 归一化 | 直观、易手算 | 数值不稳定 |
| Givens 变换 | 逐个消下三角元素 | 适合稀疏/三对角 | 手算较繁 |
| Householder | 整列镜像消去 | 数值最稳定 | 不适合手算小矩阵 |


# 五、插值法

## 方法总览

| 方法 | 适用节点 | 核心工具 | 考试频率 |
|------|----------|----------|----------|
| Lagrange 插值 | 任意 | 基函数 $l_i(x)$ | ★★★★★ |
| Newton 插值 | 任意 | 差商表 | ★★★★★ |
| 等距 Newton 前插 | 等距 | 向前差分 $\Delta^k$ | ★★★ |
| 等距 Newton 后插 | 等距 | 向后差分 $\nabla^k$ | ★★★ |
| Hermite 插值 | 任意+导数 | 带导数基函数 | ★★★ |

---

## 5.1 Lagrange 插值 ★★★★★

> **核心思想**：构造一组基函数 $l_i(x)$，满足 $l_i(x_j) = \delta_{ij}$（自己的点 = 1，别人的点 = 0），则 $L_n(x) = \sum y_i \cdot l_i(x)$。

> **基函数公式**（n+1 个节点）：
>
> $$l_i(x) = \prod_{j \neq i} \frac{x - x_j}{x_i - x_j}$$
>
> **插值多项式**：
>
> $$L_n(x) = \sum_{i=0}^{n} y_i \cdot l_i(x)$$

### 例题

已知函数 $f(x)$ 的三个点：

| $x_i$ | 0 | 1 | 3 |
|-------|---|---|---|
| $f(x_i)$ | 1 | 3 | 2 |

(1) 写出 Lagrange 插值多项式 $L_2(x)$ 的表达式。

(2) 计算 $f(2)$ 的近似值（保留 4 位有效数字）。

### 解答

**(1) 构造基函数**

三个节点：$x_0 = 0$, $x_1 = 1$, $x_2 = 3$，对应 $y_0 = 1$, $y_1 = 3$, $y_2 = 2$。

每个基函数 $l_i(x)$ 覆盖除 $i$ 外的所有节点：

$$l_0(x) = \frac{(x - x_1)(x - x_2)}{(x_0 - x_1)(x_0 - x_2)} = \frac{(x - 1)(x - 3)}{(0 - 1)(0 - 3)} = \frac{(x - 1)(x - 3)}{3}$$

$$l_1(x) = \frac{(x - x_0)(x - x_2)}{(x_1 - x_0)(x_1 - x_2)} = \frac{(x - 0)(x - 3)}{(1 - 0)(1 - 3)} = \frac{x(x - 3)}{-2}$$

$$l_2(x) = \frac{(x - x_0)(x - x_1)}{(x_2 - x_0)(x_2 - x_1)} = \frac{(x - 0)(x - 1)}{(3 - 0)(3 - 1)} = \frac{x(x - 1)}{6}$$

**插值多项式：** $L_2(x) = y_0 l_0(x) + y_1 l_1(x) + y_2 l_2(x)$

$$L_2(x) = 1 \cdot \frac{(x - 1)(x - 3)}{3} + 3 \cdot \frac{x(x - 3)}{-2} + 2 \cdot \frac{x(x - 1)}{6}$$

展开化简：

第一项：$\frac{(x - 1)(x - 3)}{3} = \frac{x^2 - 4x + 3}{3}$

第二项：$-\frac{3x(x - 3)}{2} = -\frac{3x^2 - 9x}{2}$

第三项：$\frac{2x(x - 1)}{6} = \frac{2x^2 - 2x}{6} = \frac{x^2 - x}{3}$

通分（分母 6）：

$$L_2(x) = \frac{2(x^2 - 4x + 3)}{6} - \frac{3(3x^2 - 9x)}{6} + \frac{2(x^2 - x)}{6}$$

$$= \frac{2x^2 - 8x + 6 - 9x^2 + 27x + 2x^2 - 2x}{6}$$

$$= \frac{-5x^2 + 17x + 6}{6}$$

**答(1)：** $L_2(x) = -\frac{5}{6}x^2 + \frac{17}{6}x + 1$

---

**(2) 计算 $f(2)$ 的近似值**

直接代入 $x = 2$：

$$L_2(2) = \frac{(2 - 1)(2 - 3)}{3} + 3 \cdot \frac{2(2 - 3)}{-2} + 2 \cdot \frac{2(2 - 1)}{6}$$

$$= \frac{1 \cdot (-1)}{3} + 3 \cdot \frac{2 \cdot (-1)}{-2} + 2 \cdot \frac{2 \cdot 1}{6}$$

$$= -\frac{1}{3} + 3 \cdot 1 + 2 \cdot \frac{2}{6}$$

$$= -\frac{1}{3} + 3 + \frac{2}{3}$$

$$= 3 + \frac{1}{3} = 3.333$$

或用化简后的多项式：$L_2(2) = -\frac{5}{6} \cdot 4 + \frac{17}{6} \cdot 2 + 1 = -\frac{20}{6} + \frac{34}{6} + 1 = \frac{14}{6} + 1 = 3.333$

**答(2)：** $f(2) \approx 3.333$

---
## 差商与差分预备 ★★★★

> 进入 Newton 插值之前，先练习**差商表**（divided difference table）和**差分表**（finite difference table）的构造。差商对角线就是 Newton 插值的系数；差分是等距节点下差商的简化形式（见 5.3 节）。

### 例题 1（三点差商表 + Newton 插值）

给定三个点 $(0, 2)$, $(1, 5)$, $(3, 17)$，构造差商表并写出 Newton 二次插值多项式。

### 解答

**第一步：写出一阶差商**

$$f[x_0, x_1] = \frac{5 - 2}{1 - 0} = 3$$

$$f[x_1, x_2] = \frac{17 - 5}{3 - 1} = \frac{12}{2} = 6$$

**第二步：写出二阶差商**

$$f[x_0, x_1, x_2] = \frac{f[x_1, x_2] - f[x_0, x_1]}{x_2 - x_0} = \frac{6 - 3}{3 - 0} = 1$$

**差商表：**

| $x_i$ | $f(x_i)$ | 一阶差商 | 二阶差商 |
|-------|----------|----------|----------|
| 0 | 2 | | |
| | | 3 | |
| 1 | 5 | | 1 |
| | | 6 | |
| 3 | 17 | | |

> **读表技巧**：沿**对角线**取系数 $\longrightarrow$ $f[x_0] = 2$，$f[x_0, x_1] = 3$，$f[x_0, x_1, x_2] = 1$

**第三步：写出 Newton 插值多项式**

$$N_2(x) = f[x_0] + f[x_0, x_1](x - x_0) + f[x_0, x_1, x_2](x - x_0)(x - x_1)$$

$$N_2(x) = 2 + 3(x - 0) + 1 \cdot (x - 0)(x - 1)$$

化简：

$$N_2(x) = 2 + 3x + x(x - 1) = 2 + 3x + x^2 - x = x^2 + 2x + 2$$

**验证**：$N_2(0) = 2$ ✓，$N_2(1) = 1 + 2 + 2 = 5$ ✓，$N_2(3) = 9 + 6 + 2 = 17$ ✓

**答：** $N_2(x) = x^2 + 2x + 2$

---

### 例题 2（四点差商表 + 差分表对比）

给定等距节点（$h = 1$）：

| $x_i$ | 0 | 1 | 2 | 3 |
|-------|---|---|---|---|
| $f(x_i)$ | 1 | 3 | 9 | 22 |

(1) 构造差商表，写出 Newton 插值多项式的前三项。
(2) 构造向前差分表。
(3) 验证 $f[x_0, \ldots, x_k] = \frac{\Delta^k f_0}{k! h^k}$。

### 解答

**(1) 差商表**

一阶差商：

$$f[x_0, x_1] = \frac{3 - 1}{1 - 0} = 2$$

$$f[x_1, x_2] = \frac{9 - 3}{2 - 1} = 6$$

$$f[x_2, x_3] = \frac{22 - 9}{3 - 2} = 13$$

二阶差商：

$$f[x_0, x_1, x_2] = \frac{6 - 2}{2 - 0} = 2$$

$$f[x_1, x_2, x_3] = \frac{13 - 6}{3 - 1} = \frac{7}{2}$$

三阶差商：

$$f[x_0, x_1, x_2, x_3] = \frac{7/2 - 2}{3 - 0} = \frac{3/2}{3} = \frac{1}{2}$$

**差商表：**

| $x_i$ | $f(x_i)$ | 一阶 | 二阶 | 三阶 |
|-------|----------|------|------|------|
| 0 | 1 | | | |
| | | 2 | | |
| 1 | 3 | | 2 | |
| | | 6 | | $1/2$ |
| 2 | 9 | | $7/2$ | |
| | | 13 | | |
| 3 | 22 | | | |

对角线系数：$f[x_0]=1$, $f[x_0,x_1]=2$, $f[x_0,x_1,x_2]=2$, $f[x_0,x_1,x_2,x_3]=\frac{1}{2}$

Newton 插值多项式：

$$N_3(x) = 1 + 2(x - 0) + 2(x - 0)(x - 1) + \frac{1}{2}(x - 0)(x - 1)(x - 2)$$

**(2) 向前差分表**

| $x_i$ | $f_i$ | $\Delta f_i$ | $\Delta^2 f_i$ | $\Delta^3 f_i$ |
|-------|-------|-------------|---------------|---------------|
| 0 | 1 | | | |
| | | 2 | | |
| 1 | 3 | | 4 | |
| | | 6 | | 3 |
| 2 | 9 | | 7 | |
| | | 13 | | |
| 3 | 22 | | | |

计算过程：
$\Delta f_0 = 3-1 = 2$，$\Delta f_1 = 9-3 = 6$，$\Delta f_2 = 22-9 = 13$
$\Delta^2 f_0 = 6-2 = 4$，$\Delta^2 f_1 = 13-6 = 7$
$\Delta^3 f_0 = 7-4 = 3$

> **读表技巧**：前插公式取差分表的**第一行**（顶行）$\Delta f_0 = 2$，$\Delta^2 f_0 = 4$，$\Delta^3 f_0 = 3$

**(3) 验证差商与差分的关系**

| $k$ | $f[x_0, \ldots, x_k]$ | $\Delta^k f_0$ | $\frac{\Delta^k f_0}{k! h^k}$ |
|-----|------------------------|----------------|-------------------------------|
| 1 | 2 | 2 | $\frac{2}{1! \cdot 1^1} = 2$ ✓ |
| 2 | 2 | 4 | $\frac{4}{2! \cdot 1^2} = 2$ ✓ |
| 3 | $\frac{1}{2}$ | 3 | $\frac{3}{3! \cdot 1^3} = \frac{1}{2}$ ✓ |

**答：** 在等距节点下 $f[x_0, \ldots, x_k] = \frac{\Delta^k f_0}{k! h^k}$ 精确成立。差商表对角线 $\{1, 2, 2, \frac{1}{2}\}$ 与差分表顶行 $\{1, 2, 4, 3\}$ 通过该关系互相转换。**掌握这两个表的构造，5.2 和 5.3 节的计算就水到渠成。**

---


## 5.2 Newton 插值（差商）★★★★★

> **核心思想**：$N_n(x) = f[x_0] + f[x_0, x_1](x - x_0) + f[x_0, x_1, x_2](x - x_0)(x - x_1) + \cdots$
>
> **差商公式**（递归定义）：
>
> 一阶差商：$f[x_i, x_j] = \frac{f(x_j) - f(x_i)}{x_j - x_i}$
>
> k 阶差商：$f[x_0, x_1, \ldots, x_k] = \frac{f[x_1, \ldots, x_k] - f[x_0, \ldots, x_{k-1}]}{x_k - x_0}$

### 例题

用 **Lagrange** 和 **Newton** 两种方法求过点 $(-1, 2)$, $(0, 1)$, $(2, 3)$ 的二次插值多项式，并验证结果一致。

### 解答

**(A) Lagrange 法**

三个节点：$x_0 = -1$, $x_1 = 0$, $x_2 = 2$，对应 $y_0 = 2$, $y_1 = 1$, $y_2 = 3$

基函数：

$$l_0(x) = \frac{(x - 0)(x - 2)}{(-1 - 0)(-1 - 2)} = \frac{x(x - 2)}{3}$$

$$l_1(x) = \frac{(x + 1)(x - 2)}{(0 + 1)(0 - 2)} = \frac{(x + 1)(x - 2)}{-2}$$

$$l_2(x) = \frac{(x + 1)(x - 0)}{(2 + 1)(2 - 0)} = \frac{x(x + 1)}{6}$$

$$L_2(x) = 2 \cdot \frac{x(x - 2)}{3} + 1 \cdot \frac{(x + 1)(x - 2)}{-2} + 3 \cdot \frac{x(x + 1)}{6}$$

$$= \frac{2x^2 - 4x}{3} - \frac{x^2 - x - 2}{2} + \frac{3x^2 + 3x}{6}$$

通分 6：

$$= \frac{4x^2 - 8x}{6} - \frac{3x^2 - 3x - 6}{6} + \frac{3x^2 + 3x}{6}$$

$$= \frac{4x^2 - 8x - 3x^2 + 3x + 6 + 3x^2 + 3x}{6}$$

$$= \frac{4x^2 - 2x + 6}{6} = \frac{2}{3}x^2 - \frac{1}{3}x + 1$$

---

**(B) Newton 法**

**第一步：列差商表**

| $x_i$ | $f(x_i)$ | 一阶差商 | 二阶差商 |
|-------|----------|----------|----------|
| $-1$ | $2$ | | |
| | | $\frac{1 - 2}{0 - (-1)} = -1$ | |
| $0$ | $1$ | | $\frac{1 - (-1)}{2 - (-1)} = \frac{2}{3}$ |
| | | $\frac{3 - 1}{2 - 0} = 1$ | |
| $2$ | $3$ | | |

**第二步：写出 Newton 插值多项式**

差商表对角线上即为系数：

$f[x_0] = 2$（第 0 阶）

$f[x_0, x_1] = -1$（一阶差商）

$f[x_0, x_1, x_2] = \frac{2}{3}$（二阶差商）

代入公式 $N_2(x) = f[x_0] + f[x_0, x_1](x - x_0) + f[x_0, x_1, x_2](x - x_0)(x - x_1)$：

$$N_2(x) = 2 + (-1)(x + 1) + \frac{2}{3}(x + 1)(x - 0)$$

$$= 2 - x - 1 + \frac{2}{3}x(x + 1)$$

$$= 1 - x + \frac{2}{3}x^2 + \frac{2}{3}x$$

$$= \frac{2}{3}x^2 - \frac{1}{3}x + 1$$

**验证一致：** $L_2(x) = N_2(x) = \frac{2}{3}x^2 - \frac{1}{3}x + 1$ ✓

---

## 5.3 等距节点 Newton 差分公式 ★★★

> **适用条件**：节点等距，步长 $h = x_{i+1} - x_i$。
>
> **向前差分**：$\Delta f_i = f_{i+1} - f_i$，$\Delta^k f_i = \Delta^{k-1}f_{i+1} - \Delta^{k-1}f_i$
>
> **Newton 前插公式**（求靠近表头的值）：
>
> 令 $t = \frac{x - x_0}{h}$，则：
>
> $$N_n(x_0 + th) = f_0 + t\Delta f_0 + \frac{t(t-1)}{2!}\Delta^2 f_0 + \frac{t(t-1)(t-2)}{3!}\Delta^3 f_0 + \cdots$$
>
> **Newton 后插公式**（求靠近表尾的值）：
>
> 令 $t = \frac{x - x_n}{h}$（$t$ 为负），则：
>
> $$N_n(x_n + th) = f_n + t\nabla f_n + \frac{t(t+1)}{2!}\nabla^2 f_n + \frac{t(t+1)(t+2)}{3!}\nabla^3 f_n + \cdots$$

### 例题

已知 $f(x) = \sin x$ 的函数表（$h = 0.1$）：

| $x$ | 0.5 | 0.6 | 0.7 | 0.8 |
|-----|-----|-----|-----|-----|
| $\sin x$ | 0.4794 | 0.5646 | 0.6442 | 0.7174 |

(1) 用 **前插公式** 计算 $\sin 0.52$（保留 4 位有效数字）。

(2) 用 **后插公式** 计算 $\sin 0.78$（保留 4 位有效数字）。

### 解答

**(1) 前插公式求 $\sin 0.52$**

**第一步：构造向前差分表**

| $x_i$ | $f_i$ | $\Delta f_i$ | $\Delta^2 f_i$ | $\Delta^3 f_i$ |
|-------|-------|-------------|---------------|---------------|
| 0.5 | 0.4794 | | | |
| | | 0.5646 − 0.4794 = 0.0852 | | |
| 0.6 | 0.5646 | | 0.0796 − 0.0852 = −0.0056 | |
| | | 0.6442 − 0.5646 = 0.0796 | | 0.0732 − (−0.0056) 不对，重算 |
| 0.7 | 0.6442 | | 0.0732 − 0.0796 = −0.0064 | |
| | | 0.7174 − 0.6442 = 0.0732 | | |
| 0.8 | 0.7174 | | | |

等等，差分表要按列算：

$\Delta f_0 = f_1 - f_0 = 0.5646 - 0.4794 = 0.0852$

$\Delta f_1 = f_2 - f_1 = 0.6442 - 0.5646 = 0.0796$

$\Delta f_2 = f_3 - f_2 = 0.7174 - 0.6442 = 0.0732$

$\Delta^2 f_0 = \Delta f_1 - \Delta f_0 = 0.0796 - 0.0852 = -0.0056$

$\Delta^2 f_1 = \Delta f_2 - \Delta f_1 = 0.0732 - 0.0796 = -0.0064$

$\Delta^3 f_0 = \Delta^2 f_1 - \Delta^2 f_0 = -0.0064 - (-0.0056) = -0.0008$

**第二步：计算 $t$**

$x = 0.52$，$x_0 = 0.5$，$h = 0.1$，所以：

$$t = \frac{x - x_0}{h} = \frac{0.52 - 0.5}{0.1} = 0.2$$

**第三步：代入前插公式**

$$N_3(0.52) = f_0 + t\Delta f_0 + \frac{t(t-1)}{2!}\Delta^2 f_0 + \frac{t(t-1)(t-2)}{3!}\Delta^3 f_0$$

逐项计算：

$f_0 = 0.4794$

$t\Delta f_0 = 0.2 \times 0.0852 = 0.01704$

$\frac{t(t-1)}{2!}\Delta^2 f_0 = \frac{0.2 \times (-0.8)}{2} \times (-0.0056) = -0.08 \times (-0.0056) = 0.000448$

$\frac{t(t-1)(t-2)}{3!}\Delta^3 f_0 = \frac{0.2 \times (-0.8) \times (-1.8)}{6} \times (-0.0008) = \frac{0.288}{6} \times (-0.0008) = 0.048 \times (-0.0008) = -0.0000384$

$$N_3(0.52) = 0.4794 + 0.01704 + 0.000448 - 0.0000384 = 0.4968$$

精确值 $\sin 0.52 \approx 0.4969$，误差很小。

**答(1)：** $\sin 0.52 \approx 0.4968$

---

**(2) 后插公式求 $\sin 0.78$**

**第一步：构造向后差分表**

| $x_i$ | $f_i$ | $\nabla f_i$ | $\nabla^2 f_i$ | $\nabla^3 f_i$ |
|-------|-------|-------------|---------------|---------------|
| 0.5 | 0.4794 | | | |
| 0.6 | 0.5646 | 0.0852 | | |
| 0.7 | 0.6442 | 0.0796 | −0.0056 | |
| 0.8 | 0.7174 | 0.0732 | −0.0064 | −0.0008 |

注：向后差分表读取方式不同。以 $x_3 = 0.8$ 为基准点：

$\nabla f_3(0.8) = f_3 - f_2 = 0.7174 - 0.6442 = 0.0732$（即 $f(0.8) - f(0.7)$，对应表最后一行的 $\nabla f_3 = \nabla f_3 = 0.0732$）... 

实际上，后插公式使用 $x_n = 0.8$ 为展开点，需要 $\nabla f_n, \nabla^2 f_n, \nabla^3 f_n$：

从差分表（从后往前看）：

$\nabla f_3 = f_3 - f_2 = 0.7174 - 0.6442 = 0.0732$

$\nabla f_2 = f_2 - f_1 = 0.6442 - 0.5646 = 0.0796$

$\nabla f_1 = f_1 - f_0 = 0.5646 - 0.4794 = 0.0852$

$\nabla^2 f_3 = \nabla f_3 - \nabla f_2 = 0.0732 - 0.0796 = -0.0064$

$\nabla^2 f_2 = \nabla f_2 - \nabla f_1 = 0.0796 - 0.0852 = -0.0056$

$\nabla^3 f_3 = \nabla^2 f_3 - \nabla^2 f_2 = -0.0064 - (-0.0056) = -0.0008$

所以：$\nabla f_3 = 0.0732$, $\nabla^2 f_3 = -0.0064$, $\nabla^3 f_3 = -0.0008$

**第二步：计算 $t$**

$x = 0.78$，$x_n = 0.8$，$h = 0.1$，所以：

$$t = \frac{x - x_n}{h} = \frac{0.78 - 0.8}{0.1} = -0.2$$

**第三步：代入后插公式**

$$N_3(0.78) = f_3 + t\nabla f_3 + \frac{t(t+1)}{2!}\nabla^2 f_3 + \frac{t(t+1)(t+2)}{3!}\nabla^3 f_3$$

逐项计算：

$f_3 = 0.7174$

$t\nabla f_3 = (-0.2) \times 0.0732 = -0.01464$

$\frac{t(t+1)}{2!}\nabla^2 f_3 = \frac{(-0.2) \times 0.8}{2} \times (-0.0064) = -0.08 \times (-0.0064) = 0.000512$

$\frac{t(t+1)(t+2)}{3!}\nabla^3 f_3 = \frac{(-0.2) \times 0.8 \times 1.8}{6} \times (-0.0008) = \frac{-0.288}{6} \times (-0.0008) = -0.048 \times (-0.0008) = 0.0000384$

$$N_3(0.78) = 0.7174 - 0.01464 + 0.000512 + 0.0000384 = 0.7033$$

精确值 $\sin 0.78 \approx 0.7033$。

**答(2)：** $\sin 0.78 \approx 0.7033$

---

## 5.4 Hermite 插值 ★★★

> **背景**：Lagrange/Newton 只要求插值多项式在节点处等于函数值。Hermite 插值额外要求**一阶导数值也相等**。
>
> 给定 $n+1$ 个节点 $(x_i, f(x_i), f'(x_i))$，求次数 $\leq 2n+1$ 的多项式 $H(x)$，满足：
>
> $$H(x_i) = f(x_i), \quad H'(x_i) = f'(x_i) \quad (i = 0, 1, \ldots, n)$$
>
> **两点三次 Hermite** 是最常见的情况（$n=1$，共 4 个条件，三次多项式）：
>
> $$H_3(x) = f_0 \cdot \alpha_0(x) + f_1 \cdot \alpha_1(x) + f_0' \cdot \beta_0(x) + f_1' \cdot \beta_1(x)$$
>
> 其中 $x \in [x_0, x_1]$，$h = x_1 - x_0$，$t = \frac{x - x_0}{h}$：
>
> $\alpha_0(t) = (1 + 2t)(1 - t)^2$，$\alpha_1(t) = t^2(3 - 2t)$
>
> $\beta_0(t) = h \cdot t(1 - t)^2$，$\beta_1(t) = -h \cdot t^2(1 - t)$

### 例题

已知 $f(0) = 1$，$f(1) = 2$，$f'(0) = 0$，$f'(1) = 1$。求 Hermite 插值多项式 $H_3(x)$，并计算 $f(0.5)$ 的近似值。

### 解答

**第一步：确定参数**

$x_0 = 0$, $x_1 = 1$, $h = 1$, $f_0 = 1$, $f_1 = 2$, $f_0' = 0$, $f_1' = 1$

**第二步：直接用待定系数法（更直观，适合手算）**

设 $H_3(x) = a_0 + a_1 x + a_2 x^2 + a_3 x^3$

4 个条件：

$H_3(0) = 1$ → $a_0 = 1$

$H_3(1) = 2$ → $a_0 + a_1 + a_2 + a_3 = 2$

$H_3'(x) = a_1 + 2a_2 x + 3a_3 x^2$

$H_3'(0) = 0$ → $a_1 = 0$

$H_3'(1) = 1$ → $a_1 + 2a_2 + 3a_3 = 1$

代入 $a_0 = 1$, $a_1 = 0$：

$a_0 + a_1 + a_2 + a_3 = 2$ → $1 + 0 + a_2 + a_3 = 2$ → $a_2 + a_3 = 1$

$a_1 + 2a_2 + 3a_3 = 1$ → $0 + 2a_2 + 3a_3 = 1$ → $2a_2 + 3a_3 = 1$

解方程组：

由 $a_2 = 1 - a_3$ 代入：$2(1 - a_3) + 3a_3 = 1$ → $2 - 2a_3 + 3a_3 = 1$ → $a_3 = -1$

$a_2 = 1 - (-1) = 2$

所以 $H_3(x) = 1 + 0 \cdot x + 2x^2 - x^3 = 1 + 2x^2 - x^3$

**第三步：验证条件**

$H_3(0) = 1$ ✓

$H_3(1) = 1 + 2 - 1 = 2$ ✓

$H_3'(x) = 4x - 3x^2$

$H_3'(0) = 0$ ✓

$H_3'(1) = 4 - 3 = 1$ ✓

**第四步：计算 $f(0.5)$**

$$H_3(0.5) = 1 + 2 \times 0.5^2 - 0.5^3 = 1 + 2 \times 0.25 - 0.125 = 1 + 0.5 - 0.125 = 1.375$$

**答：** $H_3(x) = 1 + 2x^2 - x^3$，$f(0.5) \approx 1.375$

---
## 5.5 三次样条插值 ★★★

> **核心思想**：分段多项式插值。将区间分成若干段，每段用三次多项式插值，在节点处保证函数值、一阶导数、二阶导数均连续。
>
> **动机**：Lagrange/Newton 用单一高次多项式过所有节点，节点多时会出现 Runge 现象（两端剧烈振荡）。样条用**低次分段**多项式避免了这个问题——是实际工程绘图中最常用的插值方法。

### 三次样条的定义

给定 $n+1$ 个节点 $a = x_0 < x_1 < \cdots < x_n = b$ 及函数值 $f_i = f(x_i)$。三次样条函数 $S(x)$ 满足：

1. 在每个子区间 $[x_{i-1}, x_i]$ 上，$S(x)$ 是**三次多项式**
2. $S(x_i) = f_i$（过所有节点）
3. 在内节点处 $S$, $S'$, $S''$ 均连续
4. **边界条件**（二选一）：
   - 自然边界：$S''(x_0) = S''(x_n) = 0$（最常用）
   - 固定边界：$S'(x_0) = f'(x_0)$，$S'(x_n) = f'(x_n)$

> 共 $4n$ 个未知系数，$4n$ 个约束（$n+1$ 插值 + $3(n-1)$ 连续性 + 2 边界），解唯一。

### 三弯矩法（考试核心）

设 $M_i = S''(x_i)$（弯矩），记 $h_i = x_i - x_{i-1}$。在 $[x_{i-1}, x_i]$ 上：

$$S_i(x) = M_{i-1}\frac{(x_i - x)^3}{6h_i} + M_i\frac{(x - x_{i-1})^3}{6h_i} + \left(f_{i-1} - \frac{M_{i-1}h_i^2}{6}\right)\frac{x_i - x}{h_i} + \left(f_i - \frac{M_i h_i^2}{6}\right)\frac{x - x_{i-1}}{h_i}$$

由一阶导数连续性 $S'(x_i^-) = S'(x_i^+)$ 导出**三弯矩方程组**（$i = 1, 2, \ldots, n-1$）：

$$\mu_i M_{i-1} + 2M_i + \lambda_i M_{i+1} = d_i$$

其中：
- $\mu_i = \frac{h_i}{h_i + h_{i+1}}$，$\lambda_i = 1 - \mu_i$
- $d_i = \frac{6}{h_i + h_{i+1}}\left(\frac{f_{i+1} - f_i}{h_{i+1}} - \frac{f_i - f_{i-1}}{h_i}\right)$

加上边界条件 $M_0 = M_n = 0$（自然边界），方程组为 **$n-1$ 阶三对角方程组**，可用追赶法求解。

### 例题（三点自然三次样条）

给定三个节点：

| $x_i$ | 0 | 1 | 2 |
|-------|---|---|---|
| $f(x_i)$ | 1 | 2 | 5 |

求满足自然边界条件 $S''(0) = S''(2) = 0$ 的三次样条 $S(x)$。

### 解答

$n = 2$（两个子区间），$h_0 = h_1 = 1$（等距）。

**第一步：建立三弯矩方程**

自然边界 $\Rightarrow$ $M_0 = 0$，$M_2 = 0$。只需求 $M_1$。

$i = 1$：$\mu_1 = \frac{h_0}{h_0 + h_1} = \frac{1}{2}$，$\lambda_1 = \frac{1}{2}$

$$d_1 = \frac{6}{h_0 + h_1}\left(\frac{f_2 - f_1}{h_1} - \frac{f_1 - f_0}{h_0}\right) = \frac{6}{2}\left(\frac{5 - 2}{1} - \frac{2 - 1}{1}\right) = 3 \times (3 - 1) = 6$$

方程：$\frac{1}{2} \cdot 0 + 2M_1 + \frac{1}{2} \cdot 0 = 6$ $\Rightarrow$ $2M_1 = 6$ $\Rightarrow$ $M_1 = 3$

**第二步：写出 $[0, 1]$ 上的 $S_0(x)$**

代入 $M_0 = 0$, $M_1 = 3$, $h_0 = 1$, $f_0 = 1$, $f_1 = 2$：

$$S_0(x) = 0 + 3 \cdot \frac{x^3}{6} + \left(1 - 0\right)(1 - x) + \left(2 - \frac{3 \cdot 1^2}{6}\right)x$$

$$S_0(x) = \frac{x^3}{2} + (1 - x) + \frac{3}{2}x = \frac{x^3}{2} + 1 + \frac{x}{2}$$

**第三步：写出 $[1, 2]$ 上的 $S_1(x)$**

代入 $M_1 = 3$, $M_2 = 0$, $h_1 = 1$, $f_1 = 2$, $f_2 = 5$：

$$S_1(x) = 3 \cdot \frac{(2 - x)^3}{6} + 0 + \left(2 - \frac{3 \cdot 1^2}{6}\right)(2 - x) + (5 - 0)(x - 1)$$

$$S_1(x) = \frac{(2 - x)^3}{2} + \frac{3}{2}(2 - x) + 5(x - 1)$$

**第四步：验证**

插值值：$S_0(0) = 1 \checkmark$，$S_0(1) = \frac{1}{2} + 1 + \frac{1}{2} = 2 \checkmark$，$S_1(1) = \frac{1}{2} + \frac{3}{2} + 0 = 2 \checkmark$，$S_1(2) = 0 + 0 + 5 = 5 \checkmark$

自然边界：$S_0''(0) = M_0 = 0 \checkmark$，$S_1''(2) = M_2 = 0 \checkmark$

一阶导数连续：$S_0'(x) = \frac{3x^2}{2} + \frac{1}{2}$，$S_0'(1) = 2$；$S_1'(x) = -\frac{3(2-x)^2}{2} - \frac{3}{2} + 5$，$S_1'(1) = 2 \checkmark$

二阶导数连续：$S_0''(x) = 3x$，$S_0''(1) = 3$；$S_1''(x) = 3(2-x)$，$S_1''(1) = 3$，且 $S_0''(1) = S_1''(1) = M_1 = 3 \checkmark$

**答：**

$$S_0(x) = \frac{x^3}{2} + \frac{x}{2} + 1, \quad x \in [0, 1]$$

$$S_1(x) = \frac{(2 - x)^3}{2} + \frac{3}{2}(2 - x) + 5(x - 1), \quad x \in [1, 2]$$

> **考试提示**：考题通常为 3~4 个等距节点，用三弯矩法化为三对角方程组求解。自然边界最常见。$n = 2$ 时只需求一个未知数 $M_1$，计算量最小。

---


## 补充：插值余项误差估计与 Runge 现象 ★★★（样卷新考点）

### 插值余项公式

设 $P_n(x)$ 为过 $n+1$ 个节点 $\{x_i\}$ 的 $n$ 次插值多项式，$f \in C^{n+1}[a, b]$，则：

$$R_n(x) = f(x) - P_n(x) = \frac{f^{(n+1)}(\xi)}{(n+1)!}\prod_{i=0}^n (x - x_i), \quad \xi \in (a, b)$$

### 误差上界估计（考试重点）

$$|R_n(x)| \leq \frac{\max_{[a,b]} |f^{(n+1)}(x)|}{(n+1)!} \cdot \left|\prod_{i=0}^n (x - x_i)\right|$$

### 例题

给定 $f(-1) = 2$，$f(0) = 1$，$f(2) = 5$，用二次 Lagrange 插值。若 $|f^{(3)}(x)| \leq 12$，估计 $x = 1$ 处插值误差的上界。

### 解答

$$\left|\prod_{i=0}^2 (1 - x_i)\right| = |(1 - (-1))(1 - 0)(1 - 2)| = |2 \times 1 \times (-1)| = 2$$

$$|R_2(1)| \leq \frac{12}{3!} \times 2 = \frac{12}{6} \times 2 = 4$$

**答：** $|R_2(1)| \leq 4$

---

### Runge 现象（必考概念题）

> **Runge 现象**：在等距节点上作高次多项式插值时，插值多项式可能在区间端点附近出现**剧烈振荡**。增加节点数不仅不改善逼近，反而使振荡更严重。

**经典例子**：$f(x) = \frac{1}{1 + 25x^2}$ 在 $[-1, 1]$ 上等距插值，$n > 10$ 时端点振荡严重。

**避免方法**：
- 采用**分段低次插值**（如三次样条）
- 使用非等距节点（如 Chebyshev 节点，集中于区间两端）
- 避免盲目使用高次（$n > 7$）等距插值

---

# 六、函数逼近

## 方法总览

| 方法 | 适用场景 | 核心工具 | 考试频率 |
|------|----------|----------|----------|
| 最佳平方逼近 | 连续函数 $f(x)$ 在区间上 | Legendre 多项式 | ★★★★★ |
| 最小二乘法 | 离散数据点 | 法方程（正规方程） | ★★★★★ |

---

## 6.1 最佳平方逼近（Legendre 多项式）★★★★★

> **问题**：给定 $f(x)$ 在 $[-1, 1]$ 上，求 $n$ 次多项式 $S_n(x)$ 使 $\int_{-1}^{1}[f(x) - S_n(x)]^2 dx$ 最小。
>
> **核心工具——Legendre 多项式**（$[-1, 1]$ 上的正交多项式）：
>
> $P_0(x) = 1$
>
> $P_1(x) = x$
>
> $P_2(x) = \frac{1}{2}(3x^2 - 1)$
>
> $P_3(x) = \frac{1}{2}(5x^3 - 3x)$
>
> **正交性**：$\int_{-1}^{1} P_m(x) P_n(x) dx = 0$（$m \neq n$），$\int_{-1}^{1} P_n^2(x) dx = \frac{2}{2n+1}$
>
> **系数公式**（法方程因正交性退化为对角阵，直接得）：
>
> $$c_k = \frac{\int_{-1}^{1} f(x) P_k(x) dx}{\int_{-1}^{1} P_k^2(x) dx} = \frac{2k+1}{2} \int_{-1}^{1} f(x) P_k(x) dx$$
>
> **最佳平方逼近多项式**：$S_n(x) = c_0 P_0(x) + c_1 P_1(x) + \cdots + c_n P_n(x)$
>
> **区间变换**：若区间为 $[a, b]$，先做变量代换 $x = \frac{a+b}{2} + \frac{b-a}{2}t$ 将 $t \in [-1, 1]$ 映射到 $x \in [a, b]$。

### 例题

求 $f(x) = e^x$ 在 $[-1, 1]$ 上的**二次**最佳平方逼近多项式 $S_2(x)$（保留 4 位有效数字）。

### 解答

**第一步：计算系数 $c_0, c_1, c_2$**

$$c_k = \frac{2k+1}{2} \int_{-1}^{1} e^x P_k(x) dx$$

---

**求 $c_0$（$k = 0$，$P_0(x) = 1$）**：

$$c_0 = \frac{1}{2} \int_{-1}^{1} e^x \cdot 1 \, dx = \frac{1}{2} \left[e^x\right]_{-1}^{1} = \frac{1}{2}(e - e^{-1})$$

$e \approx 2.7183$，$e^{-1} \approx 0.3679$

$$c_0 = \frac{1}{2}(2.7183 - 0.3679) = \frac{2.3504}{2} = 1.1752$$

---

**求 $c_1$（$k = 1$，$P_1(x) = x$）**：

$$c_1 = \frac{3}{2} \int_{-1}^{1} e^x \cdot x \, dx$$

分部积分：$\int x e^x dx = (x-1)e^x$

$$\int_{-1}^{1} x e^x dx = \left[(x-1)e^x\right]_{-1}^{1} = (0 \cdot e) - (-2 \cdot e^{-1}) = 2e^{-1}$$

$$c_1 = \frac{3}{2} \times 2e^{-1} = 3e^{-1} = 3 \times 0.3679 = 1.1037$$

---

**求 $c_2$（$k = 2$，$P_2(x) = \frac{1}{2}(3x^2 - 1)$）**：

$$c_2 = \frac{5}{2} \int_{-1}^{1} e^x \cdot \frac{1}{2}(3x^2 - 1) \, dx = \frac{5}{4} \int_{-1}^{1} e^x (3x^2 - 1) \, dx$$

分别计算 $\int_{-1}^{1} x^2 e^x dx$ 和 $\int_{-1}^{1} e^x dx$：

已知 $\int_{-1}^{1} e^x dx = e - e^{-1} = 2.3504$

对 $\int x^2 e^x dx$，分部积分两次：

$\int x^2 e^x dx = x^2 e^x - 2\int x e^x dx = x^2 e^x - 2(x-1)e^x = (x^2 - 2x + 2)e^x$

$$\int_{-1}^{1} x^2 e^x dx = [(x^2 - 2x + 2)e^x]_{-1}^{1} = (1 - 2 + 2)e - ((-1)^2 + 2 + 2)e^{-1}$$

$$= 1 \cdot e - 5 \cdot e^{-1} = 2.7183 - 5 \times 0.3679 = 2.7183 - 1.8395 = 0.8788$$

于是：

$$\int_{-1}^{1} e^x (3x^2 - 1) dx = 3 \times 0.8788 - 2.3504 = 2.6364 - 2.3504 = 0.2860$$

$$c_2 = \frac{5}{4} \times 0.2860 = 0.3575$$

---

**第二步：写出 $S_2(x)$**

$$S_2(x) = c_0 P_0(x) + c_1 P_1(x) + c_2 P_2(x)$$

$$= 1.1752 \cdot 1 + 1.1037 \cdot x + 0.3575 \cdot \frac{1}{2}(3x^2 - 1)$$

$$= 1.1752 + 1.1037x + 0.17875(3x^2 - 1)$$

$$= 1.1752 + 1.1037x + 0.5363x^2 - 0.1788$$

$$= 0.9964 + 1.1037x + 0.5363x^2$$

**答：** $S_2(x) = 0.9964 + 1.1037x + 0.5363x^2$

验证：$x = 0$ 时 $S_2(0) = 0.9964 \approx e^0 = 1$。$x = 1$ 时 $S_2(1) = 0.9964 + 1.1037 + 0.5363 = 2.6364 \approx e^1 = 2.7183$。

---

## 6.2 最小二乘法 ★★★★★

> **问题**：给定 $m$ 个数据点 $(x_i, y_i)$（$m$ 远大于多项式次数 $n$），求 $n$ 次多项式 $\varphi(x) = a_0 + a_1 x + \cdots + a_n x^n$ 使 $\sum_{i=1}^{m}[y_i - \varphi(x_i)]^2$ 最小。
>
> **法方程（正规方程）**：
>
> 设 $\varphi(x) = a_0 + a_1 x + \cdots + a_n x^n$，则系数满足：
>
> $$\begin{bmatrix} > m & \sum x_i & \cdots & \sum x_i^n \\\\ > \sum x_i & \sum x_i^2 & \cdots & \sum x_i^{n+1} \\\\ > \vdots & \vdots & \ddots & \vdots \\\\ > \sum x_i^n & \sum x_i^{n+1} & \cdots & \sum x_i^{2n} > \end{bmatrix} > \begin{bmatrix} a_0 \\\\ a_1 \\\\ \vdots \\\\ a_n \end{bmatrix} > = > \begin{bmatrix} \sum y_i \\\\ \sum x_i y_i \\\\ \vdots \\\\ \sum x_i^n y_i \end{bmatrix}$$
>
> 即 $G^T G \mathbf{a} = G^T \mathbf{y}$，其中 $G$ 是 Vandermonde 型矩阵。

### 例题

给定数据：

| $x_i$ | $-2$ | $-1$ | $0$ | $1$ | $2$ |
|-------|------|------|-----|-----|-----|
| $y_i$ | $0$ | $1$ | $2$ | $1$ | $0$ |

(1) 用最小二乘法拟合一次多项式 $y = a_0 + a_1 x$。

(2) 拟合二次多项式 $y = a_0 + a_1 x + a_2 x^2$。

(3) 比较两种拟合的优劣。

### 解答

**(1) 一次拟合 $y = a_0 + a_1 x$**

**第一步：计算所需的和**

$m = 5$

$\sum x_i = -2 + (-1) + 0 + 1 + 2 = 0$

$\sum x_i^2 = 4 + 1 + 0 + 1 + 4 = 10$

$\sum y_i = 0 + 1 + 2 + 1 + 0 = 4$

$\sum x_i y_i = (-2)(0) + (-1)(1) + (0)(2) + (1)(1) + (2)(0) = -1 + 1 = 0$

**第二步：建立并解法方程**

一次拟合的法方程（$n = 1$）：

$$\begin{bmatrix} m & \sum x_i \\\\ \sum x_i & \sum x_i^2 \end{bmatrix} \begin{bmatrix} a_0 \\\\ a_1 \end{bmatrix} = \begin{bmatrix} \sum y_i \\\\ \sum x_i y_i \end{bmatrix}$$

代入数据：

$$\begin{bmatrix} 5 & 0 \\\\ 0 & 10 \end{bmatrix} \begin{bmatrix} a_0 \\\\ a_1 \end{bmatrix} = \begin{bmatrix} 4 \\\\ 0 \end{bmatrix}$$

由于 $\sum x_i = 0$，法方程已对角化：

$5a_0 = 4$ → $a_0 = 0.8$

$10a_1 = 0$ → $a_1 = 0$

**答(1)：** $y = 0.8$（一条水平线）

---

**(2) 二次拟合 $y = a_0 + a_1 x + a_2 x^2$**

**第一步：计算额外需要的和**

$\sum x_i^3 = (-8) + (-1) + 0 + 1 + 8 = 0$

$\sum x_i^4 = 16 + 1 + 0 + 1 + 16 = 34$

$\sum x_i^2 y_i = 4 \cdot 0 + 1 \cdot 1 + 0 \cdot 2 + 1 \cdot 1 + 4 \cdot 0 = 2$

**第二步：建立法方程（$n = 2$）**

$$\begin{bmatrix} 5 & 0 & 10 \\\\ 0 & 10 & 0 \\\\ 10 & 0 & 34 \end{bmatrix} \begin{bmatrix} a_0 \\\\ a_1 \\\\ a_2 \end{bmatrix} = \begin{bmatrix} 4 \\\\ 0 \\\\ 2 \end{bmatrix}$$

**第三步：解法方程**

由第 2 行：$10a_1 = 0$ → $a_1 = 0$

第 1 行和第 3 行联立：

$5a_0 + 10a_2 = 4$

$10a_0 + 34a_2 = 2$

由第 1 式：$a_0 = \frac{4 - 10a_2}{5} = 0.8 - 2a_2$

代入第 3 式：

$10(0.8 - 2a_2) + 34a_2 = 2$

$8 - 20a_2 + 34a_2 = 2$

$8 + 14a_2 = 2$

$14a_2 = -6$

$a_2 = -\frac{3}{7} \approx -0.4286$

$a_0 = 0.8 - 2 \times (-0.4286) = 0.8 + 0.8572 = 1.6572$

**答(2)：** $y = 1.6572 - 0.4286x^2$

---

**(3) 比较拟合优劣**

计算残差平方和 $RSS = \sum (y_i - \hat{y}_i)^2$：

| $x_i$ | $y_i$ | 一次拟合 $\hat{y} = 0.8$ | 二次拟合 $\hat{y} = 1.6572 - 0.4286x^2$ |
|-------|-------|--------------------------|----------------------------------------|
| $-2$ | $0$ | $0.8$（残差 $-0.8$，平方 $0.64$） | $1.6572 - 1.7144 = -0.0572$（平方 $0.0033$） |
| $-1$ | $1$ | $0.8$（残差 $0.2$，平方 $0.04$） | $1.6572 - 0.4286 = 1.2286$（平方 $0.0523$） |
| $0$ | $2$ | $0.8$（残差 $1.2$，平方 $1.44$） | $1.6572$（残差 $-0.3428$，平方 $0.1175$） |
| $1$ | $1$ | $0.8$（残差 $0.2$，平方 $0.04$） | $1.2286$（平方 $0.0523$） |
| $2$ | $0$ | $0.8$（残差 $-0.8$，平方 $0.64$） | $-0.0572$（平方 $0.0033$） |

一次：$RSS = 0.64 + 0.04 + 1.44 + 0.04 + 0.64 = 2.80$

二次：$RSS = 0.0033 + 0.0523 + 0.1175 + 0.0523 + 0.0033 = 0.2287$

二次拟合的残差平方和远小于一次拟合，说明这组数据有明显的二次抛物线趋势（实际上数据对称，$y = 2 - 0.5x^2$ 更接近精确描述，我们的拟合 $y = 1.6572 - 0.4286x^2$ 对它做了最小二乘逼近）。

**答(3)：** 二次拟合（$RSS = 0.2287$）远优于一次拟合（$RSS = 2.80$）。

---

# 七、数值积分

## 方法总览

| 方法 | 节点选择 | 代数精度 | 考试频率 |
|------|----------|----------|----------|
| 梯形公式 | 等距 | 1 | ★★ |
| Simpson 公式 | 等距 | 3 | ★★ |
| Gauss-Legendre | **非等距**（Legendre 多项式的根） | $2n+1$（最优） | ★★★★★ |

> **代数精度**：求积公式对 $f(x) = 1, x, x^2, \ldots, x^m$ 精确成立，但对 $x^{m+1}$ 不精确，则称公式具有 $m$ 次代数精度。

---

## 补充：数值微分（差商公式）★★★（样卷新考点）

> 用差商近似导数。三种常见公式（$h > 0$）：

| 类型 | 公式 | 截断误差阶 |
|------|------|-----------|
| 向前差商 | $f'(x) \approx \frac{f(x+h) - f(x)}{h}$ | $O(h)$ |
| 向后差商 | $f'(x) \approx \frac{f(x) - f(x-h)}{h}$ | $O(h)$ |
| 中心差商 | $f'(x) \approx \frac{f(x+h) - f(x-h)}{2h}$ | $O(h^2)$ |

> 中心差商精度高一阶（$O(h^2)$ vs $O(h)$），且对称性好，是实际计算的首选。

### 例题（样卷风格）

已知 $\ln 0.9 = -0.1053605$，$\ln 1 = 0$，$\ln 1.1 = 0.0953102$，取 $h = 0.1$。

(1) 分别用向前、向后、中心差商估计 $(\ln x)'|_{x=1}$。
(2) 精确值为 $1$，比较三种公式的误差。

### 解答

**向前差商：** $(\ln x)'|_{x=1} \approx \frac{\ln 1.1 - \ln 1}{0.1} = \frac{0.0953102}{0.1} = 0.953102$，误差约 $0.0469$

**向后差商：** $(\ln x)'|_{x=1} \approx \frac{\ln 1 - \ln 0.9}{0.1} = \frac{0.1053605}{0.1} = 1.053605$，误差约 $0.0536$

**中心差商：** $(\ln x)'|_{x=1} \approx \frac{0.0953102 - (-0.1053605)}{0.2} = \frac{0.2006707}{0.2} = 1.003354$，误差仅 $0.00335$

> 中心差商误差显著小于单边差商（约小一个数量级），体现了 $O(h^2)$ vs $O(h)$ 的优势。

---

## 7.1 代数精度 ★★★

### 例题

验证梯形公式 $\int_{-1}^{1} f(x)dx \approx f(-1) + f(1)$ 的代数精度，并举例说明。

### 解答

依次检验 $f(x) = 1, x, x^2, \ldots$：

**检验 $f(x) = 1$：**

精确值：$\int_{-1}^{1} 1 dx = 2$

近似值：$f(-1) + f(1) = 1 + 1 = 2$ ✓

**检验 $f(x) = x$：**

精确值：$\int_{-1}^{1} x dx = 0$

近似值：$f(-1) + f(1) = (-1) + 1 = 0$ ✓

**检验 $f(x) = x^2$：**

精确值：$\int_{-1}^{1} x^2 dx = \left[\frac{x^3}{3}\right]_{-1}^{1} = \frac{2}{3}$

近似值：$f(-1) + f(1) = 1 + 1 = 2$

$2 \neq \frac{2}{3}$ ✗

**结论：** 梯形公式的代数精度为 **1 次**（对 $1$ 和 $x$ 精确成立，对 $x^2$ 不成立）。

---

## 补充：复合梯形公式 ★★★（样卷新考点）

> 将 $[a, b]$ 等分为 $n$ 个子区间，$h = \frac{b-a}{n}$，$x_i = a + ih$。

### 公式

$$T_n = \frac{h}{2}\left[f(a) + 2\sum_{i=1}^{n-1} f(x_i) + f(b)\right]$$

### 误差估计

$$I - T_n = -\frac{b-a}{12}h^2 f''(\xi), \quad \xi \in (a, b)$$

由此可得：**$T_n$ 为二阶收敛**（$O(h^2)$），即 $n$ 加倍 → 误差约减小为 $\frac{1}{4}$。

### 例题（样卷风格）

确定计算 $I = \int_0^1 \sqrt{1+x}\,dx$ 时至少需要多少等分，才能保证复合梯形公式误差不超过 $10^{-3}$。

### 解答

$f(x) = \sqrt{1+x}$，$f''(x) = -\frac{1}{4(1+x)^{3/2}}$

在 $[0, 1]$ 上，$\max |f''(x)| = \frac{1}{4}$（最大值在 $x = 0$ 处）。

$$|I - T_n| \leq \frac{1-0}{12} h^2 \cdot \frac{1}{4} = \frac{1}{48} h^2 = \frac{1}{48n^2}$$

要求 $\frac{1}{48n^2} \leq 10^{-3}$，即 $n^2 \geq \frac{1000}{48} \approx 20.83$，$n \geq 4.56$

取 $n = 5$ 即可保证误差不超过 $10^{-3}$。

**答：** 至少需要 $n = 5$ 等分。

---

## 补充：一点/两点 Gauss-Legendre 公式的推导 ★★（样卷新考点）

### 一点 Gauss 公式

设 $\int_{-1}^1 f(x)dx \approx A f(\xi)$，求 $A$ 和 $\xi$。

要求对 $f(x) = 1$ 精确：$A \cdot 1 = \int_{-1}^1 1\,dx = 2 \Rightarrow A = 2$

要求对 $f(x) = x$ 精确：$2 \cdot \xi = \int_{-1}^1 x\,dx = 0 \Rightarrow \xi = 0$

**一点 Gauss-Legendre 公式：** $\int_{-1}^1 f(x)dx \approx 2f(0)$，代数精度 $= 1$

### 两点 Gauss 公式

设 $\int_{-1}^1 f(x)dx \approx A_1 f(\xi_1) + A_2 f(\xi_2)$，利用对称性 $A_1 = A_2 = A$，$\xi_2 = -\xi_1 = t$。

要求对 $f(x) = 1, x, x^2, x^3$ 均精确（四个未知数 $A, t$，需四个方程）：

$f=1$：$2A = 2 \Rightarrow A = 1$

$f=x^2$：$2 \cdot 1 \cdot t^2 = \frac{2}{3} \Rightarrow t^2 = \frac{1}{3} \Rightarrow t = \frac{1}{\sqrt{3}}$

（$f=x$ 和 $f=x^3$ 因奇函数自动满足。）

**两点 Gauss-Legendre 公式：**

$$\int_{-1}^1 f(x)dx \approx f\!\left(-\frac{1}{\sqrt{3}}\right) + f\!\left(\frac{1}{\sqrt{3}}\right)$$

节点 $\pm \frac{1}{\sqrt{3}} \approx \pm 0.577350$，权重均为 $1$，代数精度 $= 3$。

> **核心结论**：$n$ 点 Gauss 公式代数精度为 $2n - 1$（比 Newton-Cotes 公式高一倍）。

---

## 7.2 Gauss-Legendre 求积公式 ★★★★★ 考试重点

> **Gauss 求积公式**：$\int_{-1}^{1} f(x)dx \approx \sum_{k=0}^{n} A_k f(x_k)$
>
> 其中 $x_k$ 是 Legendre 多项式 $P_{n+1}(x)$ 的根（Gauss 节点），$A_k$ 为对应的求积系数。
>
> **关键性质**：$n+1$ 个 Gauss 节点的求积公式具有 $2n+1$ **次代数精度**，是所有同节点数公式中的最优值。
>
> **常用 Gauss-Legendre 节点与系数表**：
>
> | $n+1$ | 节点 $x_k$ | 系数 $A_k$ |
> |-------|-----------|-----------|
> | 2 | $\pm \frac{1}{\sqrt{3}} = \pm 0.5773502692$ | $1$ |
> | 3 | $0$, $\pm \sqrt{\frac{3}{5}} = \pm 0.7745966692$ | $\frac{8}{9}$, $\frac{5}{9}$ |
> | 4 | $\pm 0.3399810436$, $\pm 0.8611363116$ | $0.6521451549$, $0.3478548451$ |
>
> **区间变换**（$[a, b] \to [-1, 1]$）：
>
> $$x = \frac{b-a}{2}t + \frac{a+b}{2}, \quad dx = \frac{b-a}{2}dt$$
>
> $$\int_{a}^{b} f(x)dx = \frac{b-a}{2} \int_{-1}^{1} f\!\left(\frac{b-a}{2}t + \frac{a+b}{2}\right) dt$$
>
> 然后对 $t$ 在 $[-1, 1]$ 上用 Gauss-Legendre 公式。

### 例题

用 **2 点** 和 **3 点** Gauss-Legendre 求积公式计算：

$$I = \int_{0}^{1} e^x dx$$

比较两种结果的精度（精确值 $I = e - 1 \approx 1.718282$，保留 6 位有效数字）。

### 解答

**第一步：区间变换 $[0, 1] \to [-1, 1]$**

令 $x = \frac{1-0}{2}t + \frac{0+1}{2} = \frac{1}{2}t + \frac{1}{2}$，$dx = \frac{1}{2}dt$

$$I = \int_{0}^{1} e^x dx = \frac{1}{2} \int_{-1}^{1} e^{\frac{1}{2}t + \frac{1}{2}} dt = \frac{1}{2} \int_{-1}^{1} e^{0.5t + 0.5} dt$$

记 $g(t) = e^{0.5t + 0.5}$。

---

**(A) 2 点 Gauss-Legendre（$n+1 = 2$）**

查表：$t_0 = -\frac{1}{\sqrt{3}} \approx -0.5773503$，$t_1 = \frac{1}{\sqrt{3}} \approx 0.5773503$，$A_0 = A_1 = 1$

$$I \approx \frac{1}{2} \big[A_0 g(t_0) + A_1 g(t_1)\big] = \frac{1}{2} \big[g(-0.5773503) + g(0.5773503)\big]$$

计算 $g(t)$：

$g(-0.57735) = e^{0.5 \times (-0.57735) + 0.5} = e^{-0.28868 + 0.5} = e^{0.21132}$

$e^{0.21132} \approx 1.23530$（查表或用 $e^x$ 展开）

$g(0.57735) = e^{0.5 \times 0.57735 + 0.5} = e^{0.28868 + 0.5} = e^{0.78868}$

$e^{0.78868} \approx 2.20053$

$$I_{G2} = \frac{1}{2}(1.23530 + 2.20053) = \frac{3.43583}{2} = 1.71792$$

误差：$|1.718282 - 1.71792| = 0.00037$，约 $0.02\%$

---

**(B) 3 点 Gauss-Legendre（$n+1 = 3$）**

查表：$t_0 = 0$，$A_0 = \frac{8}{9}$；$t_{1,2} = \pm \sqrt{\frac{3}{5}} \approx \pm 0.7745967$，$A_1 = A_2 = \frac{5}{9}$

$$I \approx \frac{1}{2}\big[A_0 g(t_0) + A_1 g(t_1) + A_2 g(t_2)\big]$$

计算：

$g(0) = e^{0.5 \times 0 + 0.5} = e^{0.5} \approx 1.648721$

$g(0.77460) = e^{0.5 \times 0.77460 + 0.5} = e^{0.38730 + 0.5} = e^{0.88730} \approx 2.42857$

$g(-0.77460) = e^{-0.38730 + 0.5} = e^{0.11270} \approx 1.11930$

$$I_{G3} = \frac{1}{2}\left(\frac{8}{9} \times 1.648721 + \frac{5}{9} \times 2.42857 + \frac{5}{9} \times 1.11930\right)$$

$$= \frac{1}{2}\left(1.46553 + \frac{5}{9} \times 3.54787\right)$$

$$= \frac{1}{2}(1.46553 + 1.97104) = \frac{3.43657}{2} = 1.71828_5$$

误差：$|1.718282 - 1.718285| = 0.000003$，约 $0.0002\%$

---

**对比：**

| 方法 | 结果 | 误差 | 节点数 | 代数精度 |
|------|------|------|--------|----------|
| 2 点 Gauss | 1.71792 | $3.7 \times 10^{-4}$ | 2 | 3 |
| 3 点 Gauss | 1.71828 | $3 \times 10^{-6}$ | 3 | 5 |
| 精确值 | 1.718282 | — | — | — |

**答：** 2 点 Gauss 得 $1.7179$（4 位有效数字为 $1.718$），3 点 Gauss 得 $1.7183$（4 位有效数字也为 $1.718$），3 点精度高约 100 倍。

---

# 八、非线性方程求根

## 方法总览

| 方法 | 收敛阶 | 需要信息 | 特点 | 考试频率 |
|------|--------|----------|------|----------|
| 二分法 | 1（线性） | 两端函数值异号 | 必收敛但慢 | ★★ |
| 不动点迭代 | 1（一般） | 等价变换 $\varphi(x)$ | 取决于 $|\varphi'(x)| < 1$ | ★★★ |
| **Newton 法** | 2（平方） | $f(x)$ 和 $f'(x)$ | 最快的单点法 | ★★★★★ |
| **弦截法** | 1.618 | 两个初始点 | 不需求导 | ★★★★ |

---

## 补充：二分法 ★★（复习提纲新增考点）

> **适用条件**：$f \in C[a, b]$ 且 $f(a)f(b) < 0$（两端异号）。

### 算法过程

取中点 $c = \frac{a+b}{2}$，若 $f(c) = 0$ 则找到根；若 $f(a)f(c) < 0$，则根在 $[a, c]$；否则根在 $[c, b]$。每步区间减半。

### 误差估计

$n$ 次二分后，区间长度为 $\frac{b-a}{2^n}$，误差 $|x^* - c_n| \leq \frac{b-a}{2^{n+1}}$

### 收敛阶

二分法收敛阶 $p = 1$（**线性收敛**），每次误差约减半。不受光滑性限制，但收敛慢。

### 例题

证明方程 $x^3 + x - 1 = 0$ 在 $[0, 1]$ 内有唯一实根。用二分法需要多少次迭代才能将误差控制在 $10^{-4}$ 以内？

### 解答

$f(0) = -1 < 0$，$f(1) = 1 > 0$，$f'(x) = 3x^2 + 1 > 0$（严格单调），故有唯一实根。

$$\frac{1-0}{2^{n+1}} \leq 10^{-4} \Rightarrow 2^{n+1} \geq 10^4 \Rightarrow n+1 \geq \frac{4}{\log_{10}2} \approx 13.29$$

$n \geq 13$，即至少 13 次迭代。

**答：** 需 13 次二分迭代。

---

## 8.1 Newton 迭代法 ★★★★★ 样卷考点

> **迭代格式**：
>
> $$x_{k+1} = x_k - \frac{f(x_k)}{f'(x_k)}$$
>
> **几何意义**（考试常考简述）：
>
> 过曲线 $y = f(x)$ 上一点 $(x_k, f(x_k))$ 作切线，切线与 $x$ 轴的交点即为 $x_{k+1}$。切线方程 $y - f(x_k) = f'(x_k)(x - x_k)$，令 $y = 0$ 得 $x = x_k - \frac{f(x_k)}{f'(x_k)}$。
>
> !!! note "几何解释简述"
>     Newton 法的每一步，是通过在 $(x_k, f(x_k))$ 处作切线，以该切线的零点作为下一步迭代值 $x_{k+1}$。图形上就是「用切线近似曲线，找切线与 $x$ 轴交点」的过程。因此 Newton 法也称作**切线法**。
>
> **收敛条件**：$f(x)$ 在根附近二阶连续可微，$f'(x^*) \neq 0$，且初值 $x_0$ 充分接近根 $x^*$，则**平方收敛**（每步有效数字翻倍）。
>
> **Newton 法求 $\sqrt{c}$**（经典特例）：
>
> 令 $f(x) = x^2 - c$，求正根。迭代格式：
>
> $$x_{k+1} = x_k - \frac{x_k^2 - c}{2x_k} = \frac{x_k + c/x_k}{2}$$

### 例题 1（Newton 法基本计算 + 几何意义）

用 Newton 法求方程 $f(x) = x^3 - 2x - 5 = 0$ 在 $x_0 = 2$ 附近的根。迭代 3 步（保留 4 位有效数字）。

**简述 Newton 法的几何意义。**

### 解答

**几何意义简述：**

Newton 法的每一步迭代，在曲线 $y = f(x)$ 的当前点 $(x_k, f(x_k))$ 处作切线，以该切线与 $x$ 轴的交点作为下一步近似值 $x_{k+1}$。切线方程 $y - f(x_k) = f'(x_k)(x - x_k)$，令 $y = 0$ 解得 $x_{k+1} = x_k - f(x_k)/f'(x_k)$。它实质是用切线（线性化）近似原曲线，故也称**切线法**。

---

**迭代计算：**

$f(x) = x^3 - 2x - 5$，$f'(x) = 3x^2 - 2$

Newton 迭代格式：

$$x_{k+1} = x_k - \frac{x_k^3 - 2x_k - 5}{3x_k^2 - 2}$$

**第 1 步（$k = 0$）：**

$f(2) = 8 - 4 - 5 = -1$

$f'(2) = 3 \times 4 - 2 = 10$

$$x_1 = 2 - \frac{-1}{10} = 2 + 0.1 = 2.1000$$

---

**第 2 步（$k = 1$）：**

$f(2.1) = 2.1^3 - 2 \times 2.1 - 5 = 9.261 - 4.2 - 5 = 0.061$

$f'(2.1) = 3 \times 2.1^2 - 2 = 3 \times 4.41 - 2 = 13.23 - 2 = 11.23$

$$x_2 = 2.1 - \frac{0.061}{11.23} = 2.1 - 0.005432 = 2.0946$$

---

**第 3 步（$k = 2$）：**

$f(2.0946) = 2.0946^3 - 2 \times 2.0946 - 5$

$2.0946^2 \approx 4.3873$，$2.0946^3 \approx 4.3873 \times 2.0946 \approx 9.1893$

$f(2.0946) \approx 9.1893 - 4.1892 - 5 = 0.0001$

$f'(2.0946) = 3 \times 4.3873 - 2 = 13.1619 - 2 = 11.1619$

$$x_3 = 2.0946 - \frac{0.0001}{11.1619} \approx 2.0946 - 0.000009 = 2.0946$$

---

**答：** 3 步后 $x_3 \approx 2.0946$（精确值为 $x^* \approx 2.094551$，已收敛至 4 位有效数字）。

可以看到误差从 $|x_1 - x^*| \approx 0.005$ → $|x_2 - x^*| \approx 0.00005$ → $|x_3 - x^*| \approx 0.000005$，平方收敛特征明显。

---

### 例题 2（Newton 法求平方根）

用 Newton 法求 $\sqrt{7}$，取 $x_0 = 3$，迭代 3 步（保留 4 位有效数字）。

### 解答

令 $f(x) = x^2 - 7 = 0$，$f'(x) = 2x$

Newton 格式：

$$x_{k+1} = x_k - \frac{x_k^2 - 7}{2x_k} = \frac{2x_k^2 - x_k^2 + 7}{2x_k} = \frac{x_k + 7/x_k}{2}$$

这个经典格式本质是「$x_k$ 和 $7/x_k$ 的算术平均」。

---

**第 1 步（$k = 0$）：**

$$x_1 = \frac{3 + 7/3}{2} = \frac{3 + 2.333}{2} = \frac{5.333}{2} = 2.667$$

---

**第 2 步（$k = 1$）：**

$$x_2 = \frac{2.667 + 7/2.667}{2} = \frac{2.667 + 2.625}{2} = \frac{5.292}{2} = 2.646$$

---

**第 3 步（$k = 2$）：**

$$x_3 = \frac{2.646 + 7/2.646}{2} = \frac{2.646 + 2.6455}{2} = \frac{5.2915}{2} = 2.646$$

---

**答：** $\sqrt{7} \approx 2.646$（4 位有效数字）。精确值 $\sqrt{7} \approx 2.64575$，误差约 $0.0001$。

---

## 8.2 弦截法（割线法）★★★★

> **动机**：Newton 法需要求导 $f'(x)$。弦截法用**差商**替代导数：
>
> $$f'(x_k) \approx \frac{f(x_k) - f(x_{k-1})}{x_k - x_{k-1}}$$
>
> **弦截法迭代格式**：
>
> $$x_{k+1} = x_k - \frac{f(x_k)(x_k - x_{k-1})}{f(x_k) - f(x_{k-1})}$$
>
> **几何意义**：用经过 $(x_{k-1}, f(x_{k-1}))$ 和 $(x_k, f(x_k))$ 的**割线**（弦）与 $x$ 轴的交点作为 $x_{k+1}$。
>
> **收敛速度**：超线性但非平方，收敛阶约为 $1.618$（黄金比例）。
>
> **需要两个初始值** $x_0, x_1$。

### 例题

用弦截法求方程 $f(x) = x^3 - 2x - 5 = 0$ 在 $[2, 3]$ 内的根。取 $x_0 = 2$，$x_1 = 3$，迭代 3 步（保留 4 位有效数字），并与上面 Newton 法的结果比较。

### 解答

$f(x) = x^3 - 2x - 5$

初值：$f(2) = -1$（负），$f(3) = 27 - 6 - 5 = 16$（正），根在 $[2, 3]$ 内。

弦截法格式：

$$x_{k+1} = x_k - \frac{f(x_k)(x_k - x_{k-1})}{f(x_k) - f(x_{k-1})}$$

---

**第 1 步（$k = 1$）：**

$x_0 = 2$, $x_1 = 3$，$f(2) = -1$，$f(3) = 16$

$$x_2 = 3 - \frac{16 \times (3 - 2)}{16 - (-1)} = 3 - \frac{16}{17} = 3 - 0.9412 = 2.0588$$

---

**第 2 步（$k = 2$）：**

$x_1 = 3$, $x_2 = 2.0588$，$f(3) = 16$

$f(2.0588) = 2.0588^3 - 2 \times 2.0588 - 5$

$2.0588^2 \approx 4.239$，$2.0588^3 \approx 8.726$

$f(2.0588) \approx 8.726 - 4.118 - 5 = -0.392$

$$x_3 = 2.0588 - \frac{(-0.392)(2.0588 - 3)}{(-0.392) - 16} = 2.0588 - \frac{(-0.392) \times (-0.9412)}{-16.392}$$

$$= 2.0588 - \frac{0.369}{-16.392} = 2.0588 + 0.02251 = 2.0813$$

---

**第 3 步（$k = 3$）：**

$x_2 = 2.0588$, $x_3 = 2.0813$

$f(2.0813)$：$2.0813^2 \approx 4.332$，$2.0813^3 \approx 9.016$

$f(2.0813) \approx 9.016 - 4.163 - 5 = -0.147$

已算过 $f(2.0588) \approx -0.392$

$$x_4 = 2.0813 - \frac{(-0.147)(2.0813 - 2.0588)}{(-0.147) - (-0.392)} = 2.0813 - \frac{(-0.147) \times 0.0225}{0.245}$$

$$= 2.0813 - \frac{-0.003309}{0.245} = 2.0813 + 0.01351 = 2.0948$$

---

**对比 Newton 法：**

| 迭代步 | Newton 法 | 弦截法 |
|--------|-----------|--------|
| $x_1$ | 2.1000 | 3.0000 |
| $x_2$ | 2.0946 | 2.0588 |
| $x_3$ | 2.0946 | 2.0813 |
| $x_4$ | — | 2.0948 |

**答：** 弦截法 3 步后 $x_4 \approx 2.0948$（精确值 $2.0946$，误差 0.0002）。弦截法收敛比 Newton 法稍慢（需要多迭代一步才能达到接近精度），但它无需计算导数，适用于 $f'(x)$ 难以获得的情况。

---

## 8.3 不动点迭代 ★★★

> **基本思想**：将 $f(x) = 0$ 改写为等价形式 $x = \varphi(x)$，构造迭代 $x_{k+1} = \varphi(x_k)$。
>
> **收敛条件**：在根 $x^*$ 的邻域内 $|\varphi'(x)| < 1$。
>
> **误差估计**：$|x_k - x^*| \leq \frac{L^k}{1 - L}|x_1 - x_0|$，其中 $L = \max|\varphi'(x)|$

### 例题

用不动点迭代求 $x^3 - x - 1 = 0$ 在 $x_0 = 1.5$ 附近的根。取 $\varphi(x) = \sqrt[3]{x + 1}$，迭代 3 步（保留 4 位有效数字），并判断是否收敛。

### 解答

**第一步：判断收敛性**

$\varphi(x) = (x + 1)^{1/3}$，$\varphi'(x) = \frac{1}{3}(x + 1)^{-2/3}$

在 $x \approx 1.5$ 附近：$\varphi'(1.5) = \frac{1}{3} \times (2.5)^{-2/3} \approx \frac{1}{3} \times 0.5429 \approx 0.181$

$|\varphi'(1.5)| \approx 0.181 < 1$，收敛。

---

**迭代计算：**

$$x_{k+1} = \sqrt[3]{x_k + 1}$$

**$k = 0$：** $x_1 = \sqrt[3]{2.5} = 1.3572$

**$k = 1$：** $x_2 = \sqrt[3]{2.3572} = 1.3309$

**$k = 2$：** $x_3 = \sqrt[3]{2.3309} = 1.3259$

**$k = 3$：** $x_4 = \sqrt[3]{2.3259} = 1.3248$

---

**答：** $x_4 \approx 1.3248$（精确值 $x^* \approx 1.324718$，4 位有效数字 $1.325$）。

---

## 8.4 收敛阶的判断 ★★★

> **定义**：设 $e_k = x_k - x^*$。若 $\lim_{k \to \infty} \frac{|e_{k+1}|}{|e_k|^p} = C \neq 0$，则称迭代法具有 $p$ 阶收敛。
>
> 常用结论：
> - 二分法：$p = 1$（线性收敛）
> - 不动点迭代：若 $\varphi'(x^*) \neq 0$，则 $p = 1$；若 $\varphi'(x^*) = 0$，可能超线性
> - Newton 法：$p = 2$（平方收敛），要求 $f'(x^*) \neq 0$
> - 弦截法：$p \approx 1.618$（超线性）

### 例题

判断下面两个迭代格式求解 $x^2 - a = 0$ 的收敛阶：

(1) $x_{k+1} = \frac{x_k + a/x_k}{2}$（Newton 法）

(2) $x_{k+1} = \frac{a}{x_k}$

### 解答

**(1)** $\varphi(x) = \frac{x + a/x}{2}$，$\varphi'(x) = \frac{1 - a/x^2}{2}$

在根 $x^* = \sqrt{a}$ 处：$\varphi'(x^*) = \frac{1 - 1}{2} = 0$

继续求导：$\varphi''(x) = \frac{a}{x^3}$，$\varphi''(x^*) = \frac{a}{a^{3/2}} = \frac{1}{\sqrt{a}} \neq 0$

二阶非零 → **二阶收敛**（平方收敛）。这是 Newton 法，确实 $p = 2$。

---

**(2)** $\varphi(x) = a/x$，$\varphi'(x) = -a/x^2$

在根 $x^* = \sqrt{a}$ 处：$|\varphi'(x^*)| = |-a/a| = 1$

$|\varphi'(x^*)| = 1$，不满足 $|\varphi'| < 1$ → **不收敛**（实际上产生振荡：$x_{k+2} = a/(a/x_k) = x_k$）。

**答：** (1) 二阶收敛；(2) 不收敛。
## 补充：非线性方程组 Newton 法 ★★（样卷新考点）

> 对标量 Newton 法的直接推广：导数 → Jacobi 矩阵，除法 → 解线性方程组。

### 迭代格式

对 $F(x) = 0$（$F: \mathbb{R}^n \to \mathbb{R}^n$）：

$$x^{(k+1)} = x^{(k)} - [J(x^{(k)})]^{-1} F(x^{(k)})$$

实际计算时分两步：先解 $J(x^{(k)}) \Delta x^{(k)} = -F(x^{(k)})$，再 $x^{(k+1)} = x^{(k)} + \Delta x^{(k)}$

其中 Jacobi 矩阵 $J_{ij} = \frac{\partial F_i}{\partial x_j}$。

### 例题（样卷风格）

对非线性方程组

$$F(x, y) = \begin{bmatrix} x^2 + y^2 - 1 \\\\ x - y \end{bmatrix} = 0$$

写出 Newton 法所需的 Jacobi 矩阵，并从 $(x^{(0)}, y^{(0)}) = (1, 1)$ 出发计算一步。

### 解答

$$J(x, y) = \begin{bmatrix} \frac{\partial F_1}{\partial x} & \frac{\partial F_1}{\partial y} \\\\ \frac{\partial F_2}{\partial x} & \frac{\partial F_2}{\partial y} \end{bmatrix} = \begin{bmatrix} 2x & 2y \\\\ 1 & -1 \end{bmatrix}$$

在 $(1, 1)$ 处：$F(1, 1) = \begin{bmatrix} 1 \\\\ 0 \end{bmatrix}$，$J(1, 1) = \begin{bmatrix} 2 & 2 \\\\ 1 & -1 \end{bmatrix}$

解 $J \cdot \Delta = -F$：

$$\begin{bmatrix} 2 & 2 \\\\ 1 & -1 \end{bmatrix}\begin{bmatrix} \Delta x \\\\ \Delta y \end{bmatrix} = \begin{bmatrix} -1 \\\\ 0 \end{bmatrix}$$

$2\Delta x + 2\Delta y = -1$，$\Delta x - \Delta y = 0 \Rightarrow \Delta x = \Delta y = -\frac{1}{4}$

$$(x^{(1)}, y^{(1)}) = \left(1 - \frac{1}{4}, 1 - \frac{1}{4}\right) = \left(\frac{3}{4}, \frac{3}{4}\right)$$

**答：** 一步迭代后 $(x^{(1)}, y^{(1)}) = (0.75, 0.75)$。精确解为 $(\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}}) \approx (0.7071, 0.7071)$。

---

## 补充：Euler 法解常微分方程 ★★（样卷新考点）

> **ODE 部分只考 Euler 法的格式与局部截断误差**（不含改进 Euler、Runge-Kutta、多步法和稳定性分析）。

### 显式 Euler 法

对初值问题 $y' = f(t, y)$，$y(t_0) = y_0$，步长 $h$：

$$y_{n+1} = y_n + h f(t_n, y_n)$$

### 局部截断误差

$$T_{n+1} = y(t_{n+1}) - [y(t_n) + h f(t_n, y(t_n))] = \frac{h^2}{2} y''(\xi_n) = O(h^2)$$

Euler 法为一阶方法（局部 $O(h^2)$，全局 $O(h)$）。

### 例题（样卷风格）

对初值问题 $y' = -2y + t$，$y(0) = 1$，取 $h = 0.25$，用显式 Euler 法计算 $y_1, y_2$。

### 解答

$f(t, y) = -2y + t$，$t_0 = 0, y_0 = 1, h = 0.25$

$t_1 = 0.25$，$y_1 = 1 + 0.25 \times (-2 \times 1 + 0) = 1 + 0.25 \times (-2) = 0.5$

$t_2 = 0.5$，$y_2 = 0.5 + 0.25 \times (-2 \times 0.5 + 0.25) = 0.5 + 0.25 \times (-0.75) = 0.3125$

**答：** $y_1 = 0.5$，$y_2 = 0.3125$。精确解 $y(t) = \frac{1}{4}(2t - 1 + 5e^{-2t})$，$y(0.25) \approx 0.576$，$y(0.5) \approx 0.434$。Euler 法一阶精度，$h=0.25$ 时误差较大，需减小步长。

---

