# 计算方法 期末自测卷（二）

**说明**：共 8 道大题。数值结果保留 **4 位有效数字**。

---

## 一、误差分析（10 分）

已知 $x^* = 0.3333$，精确值 $x = \frac{1}{3}$；$y^* = 1.414$，精确值 $y = \sqrt{2}$。函数 $f(x, y) = x^3 + xy$。

(1) 求 $x^*$ 和 $y^*$ 各有几位有效数字。

(2) 求 $f(x^*, y^*)$ 的绝对误差和相对误差。

(3) 用误差传播公式 $\Delta f \approx \frac{\partial f}{\partial x}\Delta x + \frac{\partial f}{\partial y}\Delta y$ 估计 $f$ 的绝对误差，并与 (2) 比较。

---

## 二、线性方程组直接法（15 分）

已知三对角方程组 $Ax = b$，其中

$$A = \begin{bmatrix} 2 & 1 & 0 & 0 \\\\ 1 & 2 & 1 & 0 \\\\ 0 & 1 & 2 & 1 \\\\ 0 & 0 & 1 & 2 \end{bmatrix}, \quad b = \begin{bmatrix} 1 \\\\ 0 \\\\ 0 \\\\ 1 \end{bmatrix}$$

(1) 写出三对角矩阵 $A$ 的 Crout 分解形式（$A = LU$，其中 $L$ 为下三角，$U$ 为单位上三角），并求出 $L$ 和 $U$。

(2) 用追赶法解此方程组。

---

## 三、线性方程组迭代法（15 分）

已知线性方程组 $Ax = b$，其中

$$A = \begin{bmatrix} 4 & 1 \\\\ 1 & 3 \end{bmatrix}, \quad b = \begin{bmatrix} 5 \\\\ 4 \end{bmatrix}$$

(1) 取 $x^{(0)} = \begin{bmatrix} 0 \\\\ 0 \end{bmatrix}$，用共轭梯度法求前两步迭代结果 $x^{(1)}$ 和 $x^{(2)}$。

（提示：CG 法格式：$r^{(0)} = b - Ax^{(0)}$，$p^{(0)} = r^{(0)}$，$\alpha_k = \frac{(r^{(k)})^T r^{(k)}}{(p^{(k)})^T A p^{(k)}}$，$x^{(k+1)} = x^{(k)} + \alpha_k p^{(k)}$，$r^{(k+1)} = r^{(k)} - \alpha_k A p^{(k)}$，$\beta_k = \frac{(r^{(k+1)})^T r^{(k+1)}}{(r^{(k)})^T r^{(k)}}$，$p^{(k+1)} = r^{(k+1)} + \beta_k p^{(k)}$）

(2) 验证 $x^{(2)}$ 是否等于精确解。

---

## 四、矩阵特征值与特征向量（15 分）

已知对称矩阵

$$A = \begin{bmatrix} 5 & 2 & 0 \\\\ 2 & 3 & 1 \\\\ 0 & 1 & 4 \end{bmatrix}$$

(1) 用 Jacobi 方法消去 $A$ 中按模最大的非对角元素。写出所用的 Givens 旋转矩阵 $G$ 和一次旋转后的矩阵 $A^{(1)} = G^T A G$。（旋转角 $\theta$ 满足 $\tan 2\theta = \frac{2a_{pq}}{a_{pp} - a_{qq}}$）

(2) 用幂法（取 $v^{(0)} = \begin{bmatrix} 1 \\\\ 1 \\\\ 1 \end{bmatrix}$）迭代 2 步，求 $A$ 的按模最大特征值的近似值。

---

## 五、插值法（15 分）

已知等距节点上 $f(x)$ 的值（$h = 1$）：

| $x_i$ | 0 | 1 | 2 | 3 |
|-------|---|---|---|---|
| $f(x_i)$ | 0 | 1 | 4 | 9 |

(1) 构造向前差分表，写出 Newton 前插公式所需的各项系数。

(2) 用 Newton 前插公式求 $f(0.5)$ 的近似值（保留 4 位有效数字）。

(3) 构造差商表，写出 Newton 插值多项式 $N_3(x)$。

---

## 六、函数逼近（15 分）

已知一组离散数据点：

| $x_i$ | -1 | 0 | 1 | 2 |
|-------|----|---|---|---|
| $f(x_i)$ | 2 | 1 | 2 | 5 |

(1) 用最小二乘法，求形如 $y = a_0 + a_1 x + a_2 x^2$ 的拟合多项式。写出法方程并求解 $a_0, a_1, a_2$（保留 4 位有效数字）。

(2) 计算拟合多项式在各节点处的残差，并求残差的平方和。

---

## 七、数值积分（10 分）

用 Gauss-Legendre 求积公式近似计算：

$$I = \int_0^1 e^{-x^2} dx$$

(1) 将积分区间 $[0, 1]$ 变换到 $[-1, 1]$，写出变换后的积分表达式。

(2) 用两点 Gauss-Legendre 公式（$t = \pm 0.577350$，权均为 $1$）近似计算 $I$，保留 4 位有效数字。

---

## 八、非线性方程（10 分）

设方程 $f(x) = x^3 + x - 1 = 0$。

(1) 证明该方程在 $[0, 1]$ 内有唯一实根。

(2) 写出 Newton 迭代格式，取 $x_0 = 1$，迭代 3 步（保留 4 位有效数字）。

(3) 分析 Newton 法求该根的收敛阶，并验证 $x_2$ 和 $x_3$ 之间是否表现出平方收敛特征。

---

---

# 参考答案与详细解析

---

## 一、误差分析

**(1) 有效数字位数**

$x^* = 0.3333$，$x = \frac{1}{3} = 0.333333\ldots$

$\Delta x = 0.3333 - 0.333333 = -0.000033 = -3.3 \times 10^{-5}$

$|\Delta x| = 3.3 \times 10^{-5} \leq 0.5 \times 10^{-3}$，即 $n = 3$ 位有效数字。

$y^* = 1.414 = 0.1414 \times 10^1$，$y = \sqrt{2} = 1.414214\ldots$

$\Delta y = 1.414 - 1.414214 = -0.000214 = -2.14 \times 10^{-4}$

$|\Delta y| = 2.14 \times 10^{-4} \leq 0.5 \times 10^{-3}$，即 $n = 3$ 位有效数字。

**答(1)：** $x^*$ 有 3 位有效数字，$y^*$ 有 3 位有效数字。

---

**(2) 绝对误差和相对误差**

$f^* = (0.3333)^3 + 0.3333 \times 1.414 = 0.03703 + 0.4713 = 0.5083$

$f_{\text{exact}} = \left(\frac{1}{3}\right)^3 + \frac{1}{3} \times \sqrt{2} = \frac{1}{27} + \frac{\sqrt{2}}{3} = 0.037037 + 0.471405 = 0.508442$

$\Delta f = 0.5083 - 0.508442 = -0.000142$

$e_r = \frac{-0.000142}{0.508442} \approx -2.793 \times 10^{-4}$

**答(2)：** $\Delta f \approx -1.420 \times 10^{-4}$，$e_r \approx -2.793 \times 10^{-4}$

---

**(3) 误差传播估计**

$\frac{\partial f}{\partial x} = 3x^2 + y$，$\frac{\partial f}{\partial y} = x$

在 $(x^*, y^*) = (0.3333, 1.414)$ 处：

$\frac{\partial f}{\partial x} = 3 \times 0.3333^2 + 1.414 = 3 \times 0.1111 + 1.414 = 0.3333 + 1.414 = 1.747$

$\frac{\partial f}{\partial y} = 0.3333$

$\Delta x = -3.3 \times 10^{-5}$，$\Delta y = -2.14 \times 10^{-4}$

$$\Delta f \approx 1.747 \times (-3.3 \times 10^{-5}) + 0.3333 \times (-2.14 \times 10^{-4})$$

$$= -5.765 \times 10^{-5} - 7.133 \times 10^{-5} = -1.290 \times 10^{-4}$$

**答(3)：** 传播估计 $|\Delta f| \approx 1.290 \times 10^{-4}$，与实际误差 $1.420 \times 10^{-4}$ 接近。二阶项贡献了剩余部分。

---

## 二、线性方程组直接法

**(1) Crout 分解 $A = LU$**

三对角矩阵 Crout 分解：$L$ 下三角（对角元 $\alpha_i$，次对角元 $\gamma_i$），$U$ 单位上三角（次对角元 $\beta_i$）。

设：

$$L = \begin{bmatrix} \alpha_1 & 0 & 0 & 0 \\\\ \gamma_2 & \alpha_2 & 0 & 0 \\\\ 0 & \gamma_3 & \alpha_3 & 0 \\\\ 0 & 0 & \gamma_4 & \alpha_4 \end{bmatrix}, \quad U = \begin{bmatrix} 1 & \beta_1 & 0 & 0 \\\\ 0 & 1 & \beta_2 & 0 \\\\ 0 & 0 & 1 & \beta_3 \\\\ 0 & 0 & 0 & 1 \end{bmatrix}$$

由 $A = LU$ 逐行计算：

$a_{11} = 2 = \alpha_1 \cdot 1 \Rightarrow \alpha_1 = 2$

$a_{12} = 1 = \alpha_1 \beta_1 \Rightarrow \beta_1 = 1/2 = 0.5$

$a_{21} = 1 = \gamma_2 \cdot 1 \Rightarrow \gamma_2 = 1$

$a_{22} = 2 = \gamma_2 \beta_1 + \alpha_2 \cdot 1 = 1 \times 0.5 + \alpha_2 \Rightarrow \alpha_2 = 2 - 0.5 = 1.5$

$a_{23} = 1 = \alpha_2 \beta_2 \Rightarrow \beta_2 = 1/1.5 = 0.6667$

$a_{32} = 1 = \gamma_3 \cdot 1 \Rightarrow \gamma_3 = 1$

$a_{33} = 2 = \gamma_3 \beta_2 + \alpha_3 = 1 \times 0.6667 + \alpha_3 \Rightarrow \alpha_3 = 1.3333$

$a_{34} = 1 = \alpha_3 \beta_3 \Rightarrow \beta_3 = 1/1.3333 = 0.7500$

$a_{43} = 1 = \gamma_4 \cdot 1 \Rightarrow \gamma_4 = 1$

$a_{44} = 2 = \gamma_4 \beta_3 + \alpha_4 = 1 \times 0.75 + \alpha_4 \Rightarrow \alpha_4 = 1.25$

$$L = \begin{bmatrix} 2 & 0 & 0 & 0 \\\\ 1 & 1.5 & 0 & 0 \\\\ 0 & 1 & 1.3333 & 0 \\\\ 0 & 0 & 1 & 1.25 \end{bmatrix}, \quad U = \begin{bmatrix} 1 & 0.5 & 0 & 0 \\\\ 0 & 1 & 0.6667 & 0 \\\\ 0 & 0 & 1 & 0.75 \\\\ 0 & 0 & 0 & 1 \end{bmatrix}$$

---

**(2) 追赶法求解**

**追（前代）$Ly = b$：**

$2y_1 = 1 \Rightarrow y_1 = 0.5$

$1 \cdot y_1 + 1.5 y_2 = 0 \Rightarrow 0.5 + 1.5y_2 = 0 \Rightarrow y_2 = -0.3333$

$1 \cdot y_2 + 1.3333 y_3 = 0 \Rightarrow -0.3333 + 1.3333 y_3 = 0 \Rightarrow y_3 = 0.25$

$1 \cdot y_3 + 1.25 y_4 = 1 \Rightarrow 0.25 + 1.25 y_4 = 1 \Rightarrow y_4 = 0.6$

**赶（回代）$Ux = y$：**

$x_4 = y_4 = 0.6$

$x_3 + 0.75 x_4 = y_3 = 0.25 \Rightarrow x_3 = 0.25 - 0.75 \times 0.6 = 0.25 - 0.45 = -0.2$

$x_2 + 0.6667 x_3 = y_2 = -0.3333 \Rightarrow x_2 = -0.3333 - 0.6667 \times (-0.2) = -0.3333 + 0.1333 = -0.2$

$x_1 + 0.5 x_2 = y_1 = 0.5 \Rightarrow x_1 = 0.5 - 0.5 \times (-0.2) = 0.5 + 0.1 = 0.6$

**答(2)：** $x = (0.6, -0.2, -0.2, 0.6)^T$

验证：第一行 $2 \times 0.6 + 1 \times (-0.2) = 1.2 - 0.2 = 1$ ✓；第四行 $1 \times (-0.2) + 2 \times 0.6 = -0.2 + 1.2 = 1$ ✓

---

## 三、线性方程组迭代法

**(1) 共轭梯度法前两步**

$x^{(0)} = \begin{bmatrix} 0 \\\\ 0 \end{bmatrix}$

**第 1 步：**

$r^{(0)} = b - Ax^{(0)} = \begin{bmatrix} 5 \\\\ 4 \end{bmatrix}$

$p^{(0)} = r^{(0)} = \begin{bmatrix} 5 \\\\ 4 \end{bmatrix}$

$Ap^{(0)} = \begin{bmatrix} 4 & 1 \\\\ 1 & 3 \end{bmatrix}\begin{bmatrix} 5 \\\\ 4 \end{bmatrix} = \begin{bmatrix} 24 \\\\ 17 \end{bmatrix}$

$(r^{(0)})^T r^{(0)} = 25 + 16 = 41$

$(p^{(0)})^T Ap^{(0)} = 5 \times 24 + 4 \times 17 = 120 + 68 = 188$

$\alpha_0 = \frac{41}{188} = 0.2181$

$x^{(1)} = \begin{bmatrix} 0 \\\\ 0 \end{bmatrix} + 0.2181\begin{bmatrix} 5 \\\\ 4 \end{bmatrix} = \begin{bmatrix} 1.090 \\\\ 0.8723 \end{bmatrix}$

$r^{(1)} = r^{(0)} - \alpha_0 Ap^{(0)} = \begin{bmatrix} 5 \\\\ 4 \end{bmatrix} - 0.2181\begin{bmatrix} 24 \\\\ 17 \end{bmatrix} = \begin{bmatrix} 5 - 5.234 \\\\ 4 - 3.708 \end{bmatrix} = \begin{bmatrix} -0.2344 \\\\ 0.2923 \end{bmatrix}$

**第 2 步：**

$\beta_0 = \frac{(r^{(1)})^T r^{(1)}}{(r^{(0)})^T r^{(0)}} = \frac{0.05494 + 0.08544}{41} = \frac{0.1404}{41} = 0.003424$

$p^{(1)} = r^{(1)} + \beta_0 p^{(0)} = \begin{bmatrix} -0.2344 \\\\ 0.2923 \end{bmatrix} + 0.003424\begin{bmatrix} 5 \\\\ 4 \end{bmatrix} = \begin{bmatrix} -0.2173 \\\\ 0.3060 \end{bmatrix}$

$Ap^{(1)} = \begin{bmatrix} 4 & 1 \\\\ 1 & 3 \end{bmatrix}\begin{bmatrix} -0.2173 \\\\ 0.3060 \end{bmatrix} = \begin{bmatrix} -0.8692 + 0.3060 \\\\ -0.2173 + 0.9180 \end{bmatrix} = \begin{bmatrix} -0.5632 \\\\ 0.7007 \end{bmatrix}$

$(p^{(1)})^T Ap^{(1)} = (-0.2173)(-0.5632) + 0.3060 \times 0.7007 = 0.1224 + 0.2144 = 0.3368$

$\alpha_1 = \frac{(r^{(1)})^T r^{(1)}}{(p^{(1)})^T Ap^{(1)}} = \frac{0.1404}{0.3368} = 0.4169$

$x^{(2)} = x^{(1)} + \alpha_1 p^{(1)} = \begin{bmatrix} 1.090 \\\\ 0.8723 \end{bmatrix} + 0.4169\begin{bmatrix} -0.2173 \\\\ 0.3060 \end{bmatrix} = \begin{bmatrix} 1.090 - 0.09058 \\\\ 0.8723 + 0.1276 \end{bmatrix} = \begin{bmatrix} 0.9994 \\\\ 0.9999 \end{bmatrix}$

**答(1)：** $x^{(1)} = (1.090, 0.8723)^T$，$x^{(2)} = (0.9994, 0.9999)^T$

---

**(2) 验证精确解**

解 $Ax = b$：$\begin{bmatrix} 4 & 1 \\\\ 1 & 3 \end{bmatrix}\begin{bmatrix} x_1 \\\\ x_2 \end{bmatrix} = \begin{bmatrix} 5 \\\\ 4 \end{bmatrix}$

$4x_1 + x_2 = 5$，$x_1 + 3x_2 = 4$

从第二式：$x_1 = 4 - 3x_2$，代入第一式：$4(4 - 3x_2) + x_2 = 5 \Rightarrow 16 - 11x_2 = 5 \Rightarrow x_2 = 1$，$x_1 = 1$

**答(2)：** 精确解 $x = (1, 1)^T$。$x^{(2)} = (0.9994, 0.9999)^T$，共轭梯度法 2 步即基本收敛（对 2 阶矩阵，CG 法理论上最多 2 步收敛到精确解）。

---

## 四、矩阵特征值与特征向量

**(1) Jacobi 方法**

矩阵 $A = \begin{bmatrix} 5 & 2 & 0 \\\\ 2 & 3 & 1 \\\\ 0 & 1 & 4 \end{bmatrix}$

非对角元：$|a_{12}| = 2$，$|a_{23}| = 1$，$|a_{13}| = 0$。按模最大为 $a_{12} = 2$，消去 $(p, q) = (1, 2)$。

$\tan 2\theta = \frac{2a_{12}}{a_{11} - a_{22}} = \frac{2 \times 2}{5 - 3} = \frac{4}{2} = 2$

$2\theta = \arctan 2 \approx 63.435°$，$\theta \approx 31.717°$

$\cos\theta = c \approx 0.850$，$\sin\theta = s \approx 0.526$

（精确计算：由 $\tan 2\theta = 2$，$\cos 2\theta = \frac{1}{\sqrt{5}}$，$c = \sqrt{\frac{1 + \cos 2\theta}{2}} = \sqrt{\frac{1 + 1/\sqrt{5}}{2}} = \sqrt{\frac{\sqrt{5} + 1}{2\sqrt{5}}}$，$s = \sqrt{\frac{1 - \cos 2\theta}{2}} = \sqrt{\frac{\sqrt{5} - 1}{2\sqrt{5}}}$）

$$G = \begin{bmatrix} c & -s & 0 \\\\ s & c & 0 \\\\ 0 & 0 & 1 \end{bmatrix}$$

$A^{(1)} = G^T A G$（精确计算结果）：

$a_{11}^{(1)} = c^2 \cdot 5 + 2cs \cdot 2 + s^2 \cdot 3 \approx 6.236$

$a_{22}^{(1)} = s^2 \cdot 5 - 2cs \cdot 2 + c^2 \cdot 3 \approx 1.764$

$a_{33}^{(1)} = 4$（不变）

$a_{12}^{(1)} = a_{21}^{(1)} \approx 0$（被消去）

$a_{13}^{(1)} = a_{31}^{(1)} = s \cdot 1 \approx 0.526$

$a_{23}^{(1)} = a_{32}^{(1)} = c \cdot 1 \approx 0.850$

$$A^{(1)} \approx \begin{bmatrix} 6.236 & 0 & 0.526 \\\\ 0 & 1.764 & 0.850 \\\\ 0.526 & 0.850 & 4 \end{bmatrix}$$

**答(1)：** 经一次 Jacobi 旋转，$a_{12}$ 被消为零。

---

**(2) 幂法求按模最大特征值**

$v^{(0)} = \begin{bmatrix} 1 \\\\ 1 \\\\ 1 \end{bmatrix}$

**第 1 步：**

$u^{(1)} = Av^{(0)} = \begin{bmatrix} 5 & 2 & 0 \\\\ 2 & 3 & 1 \\\\ 0 & 1 & 4 \end{bmatrix}\begin{bmatrix} 1 \\\\ 1 \\\\ 1 \end{bmatrix} = \begin{bmatrix} 7 \\\\ 6 \\\\ 5 \end{bmatrix}$

$\max(u^{(1)}) = 7$

$v^{(1)} = \frac{u^{(1)}}{7} = \begin{bmatrix} 1 \\\\ 0.8571 \\\\ 0.7143 \end{bmatrix}$，$\lambda^{(1)} = 7$

**第 2 步：**

$u^{(2)} = Av^{(1)} = \begin{bmatrix} 5 \times 1 + 2 \times 0.8571 + 0 \\\\ 2 \times 1 + 3 \times 0.8571 + 1 \times 0.7143 \\\\ 0 + 1 \times 0.8571 + 4 \times 0.7143 \end{bmatrix}$

$= \begin{bmatrix} 5 + 1.7142 \\\\ 2 + 2.5713 + 0.7143 \\\\ 0.8571 + 2.8572 \end{bmatrix} = \begin{bmatrix} 6.714 \\\\ 5.286 \\\\ 3.714 \end{bmatrix}$

$\max(u^{(2)}) \approx 6.714$

$v^{(2)} = \frac{u^{(2)}}{6.714} = \begin{bmatrix} 1 \\\\ 0.7873 \\\\ 0.5532 \end{bmatrix}$，$\lambda^{(2)} \approx 6.714$

**答(2)：** 最大特征值 $\lambda_{\max} \approx 6.714$（继续迭代将收敛到真实最大特征值，$A$ 的特征值约为 $6.372, 3.608, 2.020$）。

---

## 五、插值法

**(1) 向前差分表**

| $x_i$ | $f_i$ | $\Delta f_i$ | $\Delta^2 f_i$ | $\Delta^3 f_i$ |
|-------|-------|-------------|---------------|---------------|
| 0 | 0 | | | |
| | | $1-0=1$ | | |
| 1 | 1 | | $3-1=2$ | |
| | | $4-1=3$ | | $2-2=0$ |
| 2 | 4 | | $5-3=2$ | |
| | | $9-4=5$ | | |
| 3 | 9 | | | |

**答(1)：** 前插系数（差分表第一行）：$\Delta f_0 = 1$，$\Delta^2 f_0 = 2$，$\Delta^3 f_0 = 0$。注意到 $\Delta^3$ 为零 → 数据点来自二次函数（实际是 $f(x) = x^2$）。

---

**(2) Newton 前插公式求 $f(0.5)$**

$h = 1$，$t = \frac{x - x_0}{h} = \frac{0.5 - 0}{1} = 0.5$

前插公式（最多用到 $\Delta^3 f_0$ 项）：

$$N_3(0.5) = f_0 + t\Delta f_0 + \frac{t(t-1)}{2!}\Delta^2 f_0 + \frac{t(t-1)(t-2)}{3!}\Delta^3 f_0$$

$$= 0 + 0.5 \times 1 + \frac{0.5 \times (-0.5)}{2} \times 2 + 0$$

$$= 0.5 + \frac{-0.25}{2} \times 2 = 0.5 - 0.25 = 0.25$$

**答(2)：** $f(0.5) \approx 0.25$（精确值 $0.5^2 = 0.25$，完全吻合）

---

**(3) 差商表 + Newton 插值多项式**

| $x_i$ | $f(x_i)$ | 一阶 | 二阶 | 三阶 |
|-------|----------|------|------|------|
| 0 | 0 | | | |
| | | 1 | | |
| 1 | 1 | | 1 | |
| | | 3 | | 0 |
| 2 | 4 | | 1 | |
| | | 5 | | |
| 3 | 9 | | | |

$$N_3(x) = 0 + 1 \cdot (x - 0) + 1 \cdot (x - 0)(x - 1) + 0 \cdot (x - 0)(x - 1)(x - 2)$$

$$= x + x(x - 1) = x + x^2 - x = x^2$$

**答(3)：** $N_3(x) = x^2$，恰好还原了原始函数，与 $\Delta^3 f = 0$ 对应。

---

## 六、函数逼近

**(1) 最小二乘法**

设 $y = a_0 + a_1 x + a_2 x^2$，基函数 $\{1, x, x^2\}$。

法方程 $G^T G a = G^T f$：

$$G = \begin{bmatrix} 1 & x_0 & x_0^2 \\\\ 1 & x_1 & x_1^2 \\\\ 1 & x_2 & x_2^2 \\\\ 1 & x_3 & x_3^2 \end{bmatrix} = \begin{bmatrix} 1 & -1 & 1 \\\\ 1 & 0 & 0 \\\\ 1 & 1 & 1 \\\\ 1 & 2 & 4 \end{bmatrix}$$

$$G^T G = \begin{bmatrix} 4 & \sum x_i & \sum x_i^2 \\\\ \sum x_i & \sum x_i^2 & \sum x_i^3 \\\\ \sum x_i^2 & \sum x_i^3 & \sum x_i^4 \end{bmatrix}$$

$\sum x_i = -1 + 0 + 1 + 2 = 2$

$\sum x_i^2 = 1 + 0 + 1 + 4 = 6$

$\sum x_i^3 = -1 + 0 + 1 + 8 = 8$

$\sum x_i^4 = 1 + 0 + 1 + 16 = 18$

$$G^T G = \begin{bmatrix} 4 & 2 & 6 \\\\ 2 & 6 & 8 \\\\ 6 & 8 & 18 \end{bmatrix}$$

$G^T f$：

$\sum f_i = 2 + 1 + 2 + 5 = 10$

$\sum x_i f_i = (-1) \times 2 + 0 \times 1 + 1 \times 2 + 2 \times 5 = -2 + 0 + 2 + 10 = 10$

$\sum x_i^2 f_i = 1 \times 2 + 0 \times 1 + 1 \times 2 + 4 \times 5 = 2 + 0 + 2 + 20 = 24$

$$G^T f = \begin{bmatrix} 10 \\\\ 10 \\\\ 24 \end{bmatrix}$$

法方程：

$$\begin{bmatrix} 4 & 2 & 6 \\\\ 2 & 6 & 8 \\\\ 6 & 8 & 18 \end{bmatrix} \begin{bmatrix} a_0 \\\\ a_1 \\\\ a_2 \end{bmatrix} = \begin{bmatrix} 10 \\\\ 10 \\\\ 24 \end{bmatrix}$$

解方程组（Gauss 消去）：

$R_2' = R_2 - 0.5 R_1$：$(0, 5, 5 | 5)$

$R_3' = R_3 - 1.5 R_1$：$(0, 5, 9 | 9)$

$R_3'' = R_3' - R_2'$：$(0, 0, 4 | 4)$

回代：$4a_2 = 4 \Rightarrow a_2 = 1$

$5a_1 + 5 \times 1 = 5 \Rightarrow a_1 = 0$

$4a_0 + 2 \times 0 + 6 \times 1 = 10 \Rightarrow 4a_0 = 4 \Rightarrow a_0 = 1$

**答(1)：** $y = 1 + x^2$，即 $a_0 = 1, a_1 = 0, a_2 = 1$

---

**(2) 残差分析**

| $x_i$ | $f(x_i)$ | $\tilde{f}(x_i) = 1 + x^2$ | 残差 $r_i$ | $r_i^2$ |
|-------|----------|---------------------------|-----------|--------|
| -1 | 2 | $1 + 1 = 2$ | 0 | 0 |
| 0 | 1 | $1 + 0 = 1$ | 0 | 0 |
| 1 | 2 | $1 + 1 = 2$ | 0 | 0 |
| 2 | 5 | $1 + 4 = 5$ | 0 | 0 |

**答(2)：** 残差平方和 $= 0$，拟合多项式完全通过所有数据点。这是因为 4 个点恰好来自二次函数 $f(x) = x^2 + 1$。

---

## 七、数值积分

**(1) 区间变换**

$x \in [0, 1] \to t \in [-1, 1]$：$x = \frac{1}{2}(t + 1)$，$dx = \frac{1}{2}dt$

$$I = \int_0^1 e^{-x^2} dx = \frac{1}{2}\int_{-1}^1 e^{-\frac{(t+1)^2}{4}} dt$$

---

**(2) 两点 Gauss-Legendre 公式**

$t_1 = -0.577350$，$t_2 = 0.577350$，$A_1 = A_2 = 1$

设 $g(t) = e^{-\frac{(t+1)^2}{4}}$

$t_1 = -0.57735$：$\frac{t_1 + 1}{2} = \frac{0.42265}{2} = 0.21133$

$g(t_1) = e^{-0.21133^2} = e^{-0.04466} = 0.9563$

$t_2 = 0.57735$：$\frac{t_2 + 1}{2} = \frac{1.57735}{2} = 0.78868$

$g(t_2) = e^{-0.78868^2} = e^{-0.6220} = 0.5369$

$$I \approx \frac{1}{2} \times (0.9563 + 0.5369) = \frac{1}{2} \times 1.4932 = 0.7466$$

**答(2)：** $I \approx 0.7466$（参考精确值：$\int_0^1 e^{-x^2}dx \approx 0.7468$，误差极小）

---

## 八、非线性方程

**(1) 根的存在唯一性**

$f(x) = x^3 + x - 1$，在 $[0, 1]$ 上连续。

$f(0) = -1 < 0$，$f(1) = 1 + 1 - 1 = 1 > 0$

由零点定理，$[0, 1]$ 内至少有一个根。

$f'(x) = 3x^2 + 1 > 0$ 对所有 $x$ 成立（严格单调递增）。

**答(1)：** $f(x)$ 在 $[0, 1]$ 上严格单调递增且端点异号，故有唯一实根。

---

**(2) Newton 迭代**

$f'(x) = 3x^2 + 1$

$$x_{k+1} = x_k - \frac{x_k^3 + x_k - 1}{3x_k^2 + 1}$$

$x_0 = 1$：

$x_1 = 1 - \frac{1 + 1 - 1}{3 + 1} = 1 - \frac{1}{4} = 0.75$

$x_2 = 0.75 - \frac{0.75^3 + 0.75 - 1}{3 \times 0.75^2 + 1} = 0.75 - \frac{0.4219 + 0.75 - 1}{1.6875 + 1} = 0.75 - \frac{0.1719}{2.6875} = 0.75 - 0.06396 = 0.6860$

$x_3 = 0.6860 - \frac{0.6860^3 + 0.6860 - 1}{3 \times 0.6860^2 + 1} = 0.6860 - \frac{0.3228 + 0.6860 - 1}{1.4118 + 1} = 0.6860 - \frac{0.0088}{2.4118} = 0.6860 - 0.003649 = 0.6824$

**答(2)：** $x_1 = 0.75$，$x_2 = 0.6860$，$x_3 = 0.6824$（精确根 $x^* \approx 0.6823$）

---

**(3) 收敛阶分析**

$f'(x^*) = 3x^{*2} + 1 \neq 0$（$x^* \approx 0.6823$，$f'(x^*) \approx 2.397 \neq 0$），Newton 法应为**平方收敛**（$p = 2$）。

**验证平方收敛**：对于平方收敛，$\frac{|e_{k+1}|}{|e_k|^2} \approx$ 常数。

$e_2 = x_2 - x^* \approx 0.6860 - 0.6823 = 0.0037$

$e_3 = x_3 - x^* \approx 0.6824 - 0.6823 = 0.0001$

$\frac{|e_3|}{|e_2|^2} = \frac{0.0001}{0.0037^2} = \frac{0.0001}{1.37 \times 10^{-5}} \approx 7.3$

**答(3)：** $|e_3| \ll |e_2|^2$ 的数量关系符合平方收敛特征。Newton 法求该根收敛阶 $p = 2$。

---

**（自测卷二 完）**
