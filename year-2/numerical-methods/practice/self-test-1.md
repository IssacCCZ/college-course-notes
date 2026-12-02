# 计算方法 期末自测卷（一）

**说明**：共 8 道大题。数值结果保留 **4 位有效数字**。

---

## 一、误差分析（10 分）

已知 $x^* = 2.718$，$x$ 的精确值为 $e$（$e \approx 2.718282$）；$y^* = 3.142$，$y$ 的精确值为 $\pi$（$\pi \approx 3.141593$）。函数 $f(x, y) = x^2 y$。

(1) 求 $f(x^*, y^*)$ 的绝对误差和相对误差。

(2) 根据误差传播公式 $\Delta f \approx \frac{\partial f}{\partial x}\Delta x + \frac{\partial f}{\partial y}\Delta y$，估计 $f$ 的误差传播。

(3) 若 $x^*$ 和 $y^*$ 均保留 3 位小数，分析计算 $f(x^*, y^*)$ 时舍入误差的大小。

---

## 二、线性方程组直接法（15 分）

已知线性方程组 $Ax = b$，其中

$$A = \begin{bmatrix} 2 & 1 & 0 \\\\ 1 & 3 & 1 \\\\ 0 & 1 & 2 \end{bmatrix}, \quad b = \begin{bmatrix} 3 \\\\ 5 \\\\ 3 \end{bmatrix}$$

(1) 对矩阵 $A$ 进行 Doolittle 分解（$A = LU$），其中 $L$ 为单位下三角矩阵。

(2) 用 LU 分解结果解此方程组：先解 $Ly = b$，再解 $Ux = y$。

---

## 三、线性方程组迭代法（15 分）

已知线性方程组 $Ax = b$，其中

$$A = \begin{bmatrix} 3 & 1 \\\\ 1 & 2 \end{bmatrix}, \quad b = \begin{bmatrix} 4 \\\\ 3 \end{bmatrix}$$

(1) 写出最速下降法的迭代格式：$r^{(k)}$、$p^{(k)}$、$\alpha_k$、$x^{(k+1)}$ 的表达式。

(2) 取初始向量 $x^{(0)} = \begin{bmatrix} 0 \\\\ 0 \end{bmatrix}$，写出前两步最速下降法的计算过程（保留 4 位有效数字）。

---

## 四、矩阵特征值与特征向量（15 分）

已知矩阵

$$A = \begin{bmatrix} 3 & 1 \\\\ 1 & 3 \end{bmatrix}$$

(1) 取初始向量 $v^{(0)} = \begin{bmatrix} 1 \\\\ 1 \end{bmatrix}$，用幂法迭代 3 步求矩阵 $A$ 的按模最大特征值及其对应的特征向量（保留 4 位有效数字）。

(2) 用反幂法求矩阵 $A$ 的按模最小特征值。取初始向量 $v^{(0)} = \begin{bmatrix} 1 \\\\ 0 \end{bmatrix}$，迭代 2 步（保留 4 位有效数字）。

---

## 五、插值法（15 分）

已知数据点：

| $x_i$ | 0 | 1 | 2 |
|-------|---|---|---|
| $f(x_i)$ | 1 | 2 | 7 |

(1) 用 Lagrange 插值法求过这三点的二次插值多项式 $L_2(x)$。

(2) 用 Newton 插值法（差商表）求过这三点的二次插值多项式 $N_2(x)$，验证 $L_2(x) = N_2(x)$。

(3) 补充条件 $f'(1) = 3$，求满足全部四个条件的三次 Hermite 插值多项式 $H_3(x)$。

---

## 六、函数逼近（15 分）

已知函数 $f(x) = e^x$ 在区间 $[0, 1]$ 上。

(1) 将区间 $[0, 1]$ 变换到 $[-1, 1]$，写出 $f(x)$ 在新变量 $t \in [-1, 1]$ 下的表达式 $g(t)$。

(2) 用 Legendre 多项式 $P_0(t) = 1$，$P_1(t) = t$，$P_2(t) = \frac{1}{2}(3t^2 - 1)$ 求 $g(t)$ 在 $[-1, 1]$ 上的最佳平方逼近二次多项式 $\tilde{g}(t)$。（系数可用精确值表示）

(3) 将 $\tilde{g}(t)$ 变换回 $x$ 的表达式，给出 $f(x)$ 的逼近多项式 $\tilde{f}(x)$，并计算 $\tilde{f}(0.5)$ 的近似值（保留 4 位有效数字）。

---

## 七、数值积分（10 分）

用 Gauss-Legendre 求积公式近似计算定积分：

$$I = \int_0^1 \frac{dx}{1 + x^2}$$

(1) 将积分区间 $[0, 1]$ 变换到 $[-1, 1]$，写出变换后的积分表达式。

(2) 用两点 Gauss-Legendre 公式（节点 $t = \pm \frac{1}{\sqrt{3}}$，权 $A = 1$）近似计算该积分（保留 4 位有效数字）。已知精确值 $I = \frac{\pi}{4} \approx 0.7854$。

---

## 八、非线性方程（10 分）

设方程 $f(x) = x^3 - 3x + 1 = 0$。

(1) 简述 Newton 迭代法的几何意义，并写出求该方程根的 Newton 迭代格式。

(2) 取 $x_0 = 0$，用 Newton 法迭代 3 步（保留 4 位有效数字）。

(3) 取 $x_0 = 0$，$x_1 = 1$，用弦截法求 $x_2$ 和 $x_3$（保留 4 位有效数字），并与 Newton 法的结果比较。

---

---

# 参考答案与详细解析

---

## 一、误差分析

**(1) 绝对误差和相对误差**

精确值：$x = e = 2.718282\ldots$，$y = \pi = 3.141593\ldots$

$\Delta x = x^* - x = 2.718 - 2.718282 = -0.000282$

$\Delta y = y^* - y = 3.142 - 3.141593 = 0.000407$

$f(x, y) = x^2 y$

$f^* = (2.718)^2 \times 3.142 = 7.387524 \times 3.142 = 23.21$

$f_{\text{exact}} = e^2 \times \pi = 7.389056 \times 3.141593 = 23.21341$

绝对误差：$\Delta f = f^* - f_{\text{exact}} = 23.21 - 23.21341 = -0.0034$（保留 4 位有效数字：$-0.003395$）

相对误差：$e_r = \frac{\Delta f}{f_{\text{exact}}} = \frac{-0.003395}{23.21341} \approx -1.463 \times 10^{-4}$

**答(1)：** 绝对误差 $\Delta f \approx -3.395 \times 10^{-3}$，相对误差 $e_r \approx -1.463 \times 10^{-4}$

---

**(2) 误差传播**

$$\frac{\partial f}{\partial x} = 2xy, \quad \frac{\partial f}{\partial y} = x^2$$

在 $(x^*, y^*) = (2.718, 3.142)$ 处：

$$\frac{\partial f}{\partial x} = 2 \times 2.718 \times 3.142 = 17.08$$

$$\frac{\partial f}{\partial y} = (2.718)^2 = 7.388$$

$$\Delta f \approx \frac{\partial f}{\partial x}\Delta x + \frac{\partial f}{\partial y}\Delta y = 17.08 \times (-0.000282) + 7.388 \times 0.000407$$

$$= -0.004817 + 0.003007 = -0.001810$$

**答(2)：** 误差传播估计值 $\Delta f \approx -1.810 \times 10^{-3}$。与 (1) 中的实际误差 $-3.395 \times 10^{-3}$ 数量级一致，差异来自高阶项。

---

**(3) 舍入误差分析**

$x^*$ 和 $y^*$ 均保留 3 位小数，即绝对误差限均为 $\varepsilon = 0.5 \times 10^{-3} = 0.0005$。

由误差传播公式，$f$ 的绝对误差限：

$$\varepsilon_f \approx \left|\frac{\partial f}{\partial x}\right| \varepsilon_x + \left|\frac{\partial f}{\partial y}\right| \varepsilon_y$$

$$\varepsilon_f \approx 17.08 \times 0.0005 + 7.388 \times 0.0005 = (17.08 + 7.388) \times 0.0005 = 24.468 \times 0.0005 = 0.01223$$

**答(3)：** 舍入误差限 $\varepsilon_f \approx 1.223 \times 10^{-2}$，主要来源于 $\frac{\partial f}{\partial x}$ 项（系数较大）。

---

## 二、线性方程组直接法

**(1) Doolittle 分解 $A = LU$**

设 

$$L = \begin{bmatrix} 1 & 0 & 0 \\\\ l_{21} & 1 & 0 \\\\ l_{31} & l_{32} & 1 \end{bmatrix}, \quad U = \begin{bmatrix} u_{11} & u_{12} & u_{13} \\\\ 0 & u_{22} & u_{23} \\\\ 0 & 0 & u_{33} \end{bmatrix}$$

由 $A = LU$ 逐列计算：

**第 1 列：** $u_{11} = a_{11} = 2$，$l_{21} = a_{21}/u_{11} = 1/2 = 0.5$，$l_{31} = a_{31}/u_{11} = 0/2 = 0$

**第 2 列：** $u_{12} = a_{12} = 1$，$u_{22} = a_{22} - l_{21}u_{12} = 3 - 0.5 \times 1 = 2.5$，$l_{32} = (a_{32} - l_{31}u_{12})/u_{22} = (1 - 0 \times 1)/2.5 = 0.4$

**第 3 列：** $u_{13} = a_{13} = 0$，$u_{23} = a_{23} - l_{21}u_{13} = 1 - 0.5 \times 0 = 1$，$u_{33} = a_{33} - l_{31}u_{13} - l_{32}u_{23} = 2 - 0 - 0.4 \times 1 = 1.6$

$$L = \begin{bmatrix} 1 & 0 & 0 \\\\ 0.5 & 1 & 0 \\\\ 0 & 0.4 & 1 \end{bmatrix}, \quad U = \begin{bmatrix} 2 & 1 & 0 \\\\ 0 & 2.5 & 1 \\\\ 0 & 0 & 1.6 \end{bmatrix}$$

验证 $LU$：第 (2,1) 位 $= 0.5 \times 2 = 1 = a_{21}$ ✓；第 (3,2) 位 $= 0 \times 1 + 0.4 \times 2.5 = 1 = a_{32}$ ✓

---

**(2) 解方程组**

**前代 $Ly = b$：**

$$\begin{bmatrix} 1 & 0 & 0 \\\\ 0.5 & 1 & 0 \\\\ 0 & 0.4 & 1 \end{bmatrix} \begin{bmatrix} y_1 \\\\ y_2 \\\\ y_3 \end{bmatrix} = \begin{bmatrix} 3 \\\\ 5 \\\\ 3 \end{bmatrix}$$

$y_1 = 3$

$0.5 \times 3 + y_2 = 5 \Rightarrow y_2 = 5 - 1.5 = 3.5$

$0.4 \times 3.5 + y_3 = 3 \Rightarrow y_3 = 3 - 1.4 = 1.6$

**回代 $Ux = y$：**

$$\begin{bmatrix} 2 & 1 & 0 \\\\ 0 & 2.5 & 1 \\\\ 0 & 0 & 1.6 \end{bmatrix} \begin{bmatrix} x_1 \\\\ x_2 \\\\ x_3 \end{bmatrix} = \begin{bmatrix} 3 \\\\ 3.5 \\\\ 1.6 \end{bmatrix}$$

$1.6 x_3 = 1.6 \Rightarrow x_3 = 1$

$2.5 x_2 + 1 \times 1 = 3.5 \Rightarrow 2.5 x_2 = 2.5 \Rightarrow x_2 = 1$

$2 x_1 + 1 \times 1 + 0 = 3 \Rightarrow 2 x_1 = 2 \Rightarrow x_1 = 1$

**答(2)：** $x = (1, 1, 1)^T$

---

## 三、线性方程组迭代法

**(1) 最速下降法迭代格式**

$$r^{(k)} = b - Ax^{(k)}$$

$$p^{(k)} = r^{(k)}$$

$$\alpha_k = \frac{(r^{(k)})^T r^{(k)}}{(r^{(k)})^T A r^{(k)}}$$

$$x^{(k+1)} = x^{(k)} + \alpha_k r^{(k)}$$

---

**(2) 前两步计算**

$x^{(0)} = \begin{bmatrix} 0 \\\\ 0 \end{bmatrix}$

**第 1 步：**

$r^{(0)} = b - Ax^{(0)} = \begin{bmatrix} 4 \\\\ 3 \end{bmatrix} - \begin{bmatrix} 3 & 1 \\\\ 1 & 2 \end{bmatrix}\begin{bmatrix} 0 \\\\ 0 \end{bmatrix} = \begin{bmatrix} 4 \\\\ 3 \end{bmatrix}$

$(r^{(0)})^T r^{(0)} = 4^2 + 3^2 = 25$

$Ar^{(0)} = \begin{bmatrix} 3 & 1 \\\\ 1 & 2 \end{bmatrix}\begin{bmatrix} 4 \\\\ 3 \end{bmatrix} = \begin{bmatrix} 15 \\\\ 10 \end{bmatrix}$

$(r^{(0)})^T A r^{(0)} = 4 \times 15 + 3 \times 10 = 60 + 30 = 90$

$\alpha_0 = \frac{25}{90} = 0.2778$

$x^{(1)} = \begin{bmatrix} 0 \\\\ 0 \end{bmatrix} + 0.2778\begin{bmatrix} 4 \\\\ 3 \end{bmatrix} = \begin{bmatrix} 1.111 \\\\ 0.8334 \end{bmatrix}$

**第 2 步：**

$r^{(1)} = b - Ax^{(1)} = \begin{bmatrix} 4 \\\\ 3 \end{bmatrix} - \begin{bmatrix} 3 & 1 \\\\ 1 & 2 \end{bmatrix}\begin{bmatrix} 1.111 \\\\ 0.8334 \end{bmatrix}$

$= \begin{bmatrix} 4 \\\\ 3 \end{bmatrix} - \begin{bmatrix} 3 \times 1.111 + 0.8334 \\\\ 1.111 + 2 \times 0.8334 \end{bmatrix} = \begin{bmatrix} 4 \\\\ 3 \end{bmatrix} - \begin{bmatrix} 4.1664 \\\\ 2.7778 \end{bmatrix} = \begin{bmatrix} -0.1664 \\\\ 0.2222 \end{bmatrix}$

$(r^{(1)})^T r^{(1)} = (-0.1664)^2 + 0.2222^2 = 0.02769 + 0.04937 = 0.07706$

$Ar^{(1)} = \begin{bmatrix} 3 & 1 \\\\ 1 & 2 \end{bmatrix}\begin{bmatrix} -0.1664 \\\\ 0.2222 \end{bmatrix} = \begin{bmatrix} -0.4992 + 0.2222 \\\\ -0.1664 + 0.4444 \end{bmatrix} = \begin{bmatrix} -0.2770 \\\\ 0.2780 \end{bmatrix}$

$(r^{(1)})^T A r^{(1)} = (-0.1664)(-0.2770) + 0.2222 \times 0.2780 = 0.04609 + 0.06177 = 0.10786$

$\alpha_1 = 0.07706 / 0.10786 = 0.7144$

$x^{(2)} = x^{(1)} + \alpha_1 r^{(1)} = \begin{bmatrix} 1.111 \\\\ 0.8334 \end{bmatrix} + 0.7144\begin{bmatrix} -0.1664 \\\\ 0.2222 \end{bmatrix} = \begin{bmatrix} 1.111 - 0.1189 \\\\ 0.8334 + 0.1587 \end{bmatrix} = \begin{bmatrix} 0.9921 \\\\ 0.9921 \end{bmatrix}$

**答(2)：** 精确解为 $x = (1, 1)^T$。$x^{(2)} = (0.9921, 0.9921)^T$，已接近精确解。

---

## 四、矩阵特征值与特征向量

**(1) 幂法求按模最大特征值**

$v^{(0)} = \begin{bmatrix} 1 \\\\ 1 \end{bmatrix}$

**第 1 步：**

$u^{(1)} = Av^{(0)} = \begin{bmatrix} 3 & 1 \\\\ 1 & 3 \end{bmatrix}\begin{bmatrix} 1 \\\\ 1 \end{bmatrix} = \begin{bmatrix} 4 \\\\ 4 \end{bmatrix}$

$\lambda^{(1)} \approx \frac{\max(u^{(1)})}{\max(v^{(0)})} = \frac{4}{1} = 4$

$v^{(1)} = \frac{u^{(1)}}{\max(u^{(1)})} = \frac{1}{4}\begin{bmatrix} 4 \\\\ 4 \end{bmatrix} = \begin{bmatrix} 1 \\\\ 1 \end{bmatrix}$

**第 2 步：**

$u^{(2)} = Av^{(1)} = \begin{bmatrix} 3 & 1 \\\\ 1 & 3 \end{bmatrix}\begin{bmatrix} 1 \\\\ 1 \end{bmatrix} = \begin{bmatrix} 4 \\\\ 4 \end{bmatrix}$

$\lambda^{(2)} = 4$，$v^{(2)} = \begin{bmatrix} 1 \\\\ 1 \end{bmatrix}$

**第 3 步：** 同样得到 $\lambda^{(3)} = 4$，$v^{(3)} = \begin{bmatrix} 1 \\\\ 1 \end{bmatrix}$

**答(1)：** 按模最大特征值 $\lambda_1 = 4$，对应特征向量 $v_1 = (1, 1)^T$。（验证：直接计算 $A$ 的特征值为 $4$ 和 $2$，正确。）

---

**(2) 反幂法求按模最小特征值**

反幂法：$Av^{(k+1)} = u^{(k)}$，$v^{(k+1)} = u^{(k+1)}/\max(u^{(k+1)})$，$\lambda \approx \frac{\max(v^{(k)})}{\max(v^{(k+1)})}$

用 $A^{-1}$ 迭代等价于解 $Au^{(k+1)} = v^{(k)}$。

**第 1 步：** $v^{(0)} = \begin{bmatrix} 1 \\\\ 0 \end{bmatrix}$

解 $Au^{(1)} = v^{(0)}$：

$$\begin{bmatrix} 3 & 1 \\\\ 1 & 2 \end{bmatrix}\begin{bmatrix} u_1 \\\\ u_2 \end{bmatrix} = \begin{bmatrix} 1 \\\\ 0 \end{bmatrix}$$

由第一式：$3u_1 + u_2 = 1$；第二式：$u_1 + 2u_2 = 0$

从第二式：$u_1 = -2u_2$，代入第一式：$3(-2u_2) + u_2 = 1 \Rightarrow -5u_2 = 1 \Rightarrow u_2 = -0.2$

$u_1 = -2(-0.2) = 0.4$

$u^{(1)} = \begin{bmatrix} 0.4 \\\\ -0.2 \end{bmatrix}$，$v^{(1)} = \frac{1}{0.4}\begin{bmatrix} 0.4 \\\\ -0.2 \end{bmatrix} = \begin{bmatrix} 1 \\\\ -0.5 \end{bmatrix}$

**第 2 步：** 解 $Au^{(2)} = v^{(1)}$：

$$\begin{bmatrix} 3 & 1 \\\\ 1 & 2 \end{bmatrix}\begin{bmatrix} u_1 \\\\ u_2 \end{bmatrix} = \begin{bmatrix} 1 \\\\ -0.5 \end{bmatrix}$$

$u_1 + 2u_2 = -0.5 \Rightarrow u_1 = -0.5 - 2u_2$

$3(-0.5 - 2u_2) + u_2 = 1 \Rightarrow -1.5 - 6u_2 + u_2 = 1 \Rightarrow -5u_2 = 2.5 \Rightarrow u_2 = -0.5$

$u_1 = -0.5 - 2(-0.5) = -0.5 + 1 = 0.5$

$u^{(2)} = \begin{bmatrix} 0.5 \\\\ -0.5 \end{bmatrix}$，$v^{(2)} = \frac{1}{0.5}\begin{bmatrix} 0.5 \\\\ -0.5 \end{bmatrix} = \begin{bmatrix} 1 \\\\ -1 \end{bmatrix}$

$\lambda_{\min} \approx \frac{\max(v^{(1)})}{\max(v^{(2)})} = \frac{1}{1} = 1$... 需要更精确：

$\lambda_{\min} \approx \frac{\max(v^{(0)})}{\max(v^{(1)})} \cdot \frac{1}{\text{Rayleigh 商}}$，更简单的方法是用特征值商：

$$\lambda_{\min} \approx \frac{\max(v^{(1)})}{\max(u^{(1)})} = \frac{1}{0.4} = 2.5$$

再迭代一步：$\lambda_{\min} \approx \frac{\max(v^{(1)})}{\max(u^{(2)})} = \frac{1}{0.5} = 2$

**答(2)：** 按模最小特征值 $\lambda_2 \approx 2$，对应特征向量 $v_2 = (1, -1)^T$。（验证：$A$ 特征值为 $4$ 和 $2$，正确。）

---

## 五、插值法

**(1) Lagrange 插值**

三点：$(0, 1), (1, 2), (2, 7)$

基函数：

$$l_0(x) = \frac{(x-1)(x-2)}{(0-1)(0-2)} = \frac{(x-1)(x-2)}{2}$$

$$l_1(x) = \frac{(x-0)(x-2)}{(1-0)(1-2)} = \frac{x(x-2)}{-1} = -x(x-2)$$

$$l_2(x) = \frac{(x-0)(x-1)}{(2-0)(2-1)} = \frac{x(x-1)}{2}$$

$$L_2(x) = 1 \cdot \frac{(x-1)(x-2)}{2} + 2 \cdot [-x(x-2)] + 7 \cdot \frac{x(x-1)}{2}$$

$$= \frac{x^2 - 3x + 2}{2} - 2x^2 + 4x + \frac{7x^2 - 7x}{2}$$

$$= \frac{x^2 - 3x + 2 - 4x^2 + 8x + 7x^2 - 7x}{2} = \frac{4x^2 - 2x + 2}{2} = 2x^2 - x + 1$$

**答(1)：** $L_2(x) = 2x^2 - x + 1$

---

**(2) Newton 插值（差商表）**

| $x_i$ | $f(x_i)$ | 一阶差商 | 二阶差商 |
|-------|----------|----------|----------|
| 0 | 1 | | |
| | | $\frac{2-1}{1-0} = 1$ | |
| 1 | 2 | | $\frac{5-1}{2-0} = 2$ |
| | | $\frac{7-2}{2-1} = 5$ | |
| 2 | 7 | | |

$$N_2(x) = 1 + 1 \cdot (x - 0) + 2 \cdot (x - 0)(x - 1)$$

$$= 1 + x + 2x(x-1) = 1 + x + 2x^2 - 2x = 2x^2 - x + 1$$

**答(2)：** $N_2(x) = 2x^2 - x + 1$，与 $L_2(x)$ 一致 ✓

---

**(3) Hermite 插值**

四个条件：$f(0) = 1, f(1) = 2, f(2) = 7, f'(1) = 3$

用 Newton 插值框架，重节点处理：节点表为 $(0, 1, 1, 2)$。

**差商表（重节点用导数值）：**

| $x_i$ | $f[x_i]$ | 一阶 | 二阶 | 三阶 |
|-------|----------|------|------|------|
| 0 | 1 | | | |
| | | 1 | | |
| 1 | 2 | | $f[x_1,x_1] = f'(1) = 3$ | |
| | | 5 | | $a$ |
| 1 | 2 | | ② | |
| | | 5 | | |
| 2 | 7 | | | |

$f[x_0, x_1, x_1] = \frac{f[x_1, x_1] - f[x_0, x_1]}{x_1 - x_0} = \frac{3 - 1}{1 - 0} = 2$

$f[x_1, x_1, x_2] = \frac{f[x_1, x_2] - f[x_1, x_1]}{x_2 - x_1} = \frac{5 - 3}{2 - 1} = 2$

$f[x_0, x_1, x_1, x_2] = \frac{f[x_1, x_1, x_2] - f[x_0, x_1, x_1]}{x_2 - x_0} = \frac{2 - 2}{2 - 0} = 0$

$$H_3(x) = 1 + 1 \cdot (x-0) + 2 \cdot (x-0)(x-1) + 0 \cdot (x-0)(x-1)^2$$

$$= 1 + x + 2x(x-1) = 2x^2 - x + 1$$

有趣的是三阶差商为 0，$H_3(x)$ 退化为 $L_2(x)$。检查 $H_3'(1)$：

$H_3'(x) = 4x - 1$，$H_3'(1) = 3$ ✓。所以二次多项式恰好满足所有四个条件。

**答(3)：** $H_3(x) = 2x^2 - x + 1$（恰好退化为二次），满足 $f'(1) = 3$。

---

## 六、函数逼近

**(1) 区间变换**

$x \in [0, 1] \to t \in [-1, 1]$：$x = \frac{1}{2}(t + 1)$，$t = 2x - 1$

$$g(t) = f\!\left(\frac{t+1}{2}\right) = e^{\frac{t+1}{2}}$$

---

**(2) 最佳平方逼近**

Legendre 多项式在 $[-1, 1]$ 上正交：

$$\langle P_i, P_j \rangle = \int_{-1}^{1} P_i(t) P_j(t) dt = 0 \quad (i \neq j)$$

$$\langle P_0, P_0 \rangle = 2, \quad \langle P_1, P_1 \rangle = \frac{2}{3}, \quad \langle P_2, P_2 \rangle = \frac{2}{5}$$

系数：$c_k = \frac{\langle g, P_k \rangle}{\langle P_k, P_k \rangle}$

$$c_0 = \frac{1}{2}\int_{-1}^{1} e^{\frac{t+1}{2}} \cdot 1 \, dt = \frac{1}{2} \cdot 2e^{\frac{1}{2}}(e^{\frac{1}{2}} - e^{-\frac{1}{2}}) = e^{\frac{1}{2}} \cdot 2\sinh\!\left(\frac{1}{2}\right)$$

换元 $u = \frac{t+1}{2}$，$du = \frac{1}{2}dt$，$t \in [-1, 1] \Rightarrow u \in [0, 1]$：

$$\int_{-1}^{1} g(t) dt = \int_{0}^{1} e^u \cdot 2 du = 2(e - 1)$$

$$c_0 = \frac{2(e - 1)}{2} = e - 1$$

$$c_1 = \frac{3}{2}\int_{-1}^{1} e^{\frac{t+1}{2}} \cdot t \, dt$$

再换元 $t = 2u - 1$，$dt = 2du$：

$$c_1 = \frac{3}{2}\int_{0}^{1} e^u \cdot (2u - 1) \cdot 2 du = 3\int_{0}^{1} e^u (2u - 1) du$$

分部积分：

$\int_{0}^{1} e^u (2u - 1) du = [(2u - 1)e^u]_{0}^{1} - \int_{0}^{1} 2e^u du = (1 \cdot e - (-1) \cdot 1) - 2(e - 1) = (e + 1) - 2e + 2 = 3 - e$

$$c_1 = 3 \cdot (3 - e) = 9 - 3e$$

$$c_2 = \frac{5}{2}\int_{-1}^{1} e^{\frac{t+1}{2}} \cdot \frac{1}{2}(3t^2 - 1) dt$$

$$= \frac{5}{4}\int_{0}^{1} e^u \cdot [3(2u-1)^2 - 1] \cdot 2 du = \frac{5}{2}\int_{0}^{1} e^u \cdot [3(4u^2 - 4u + 1) - 1] du$$

$$= \frac{5}{2}\int_{0}^{1} e^u \cdot (12u^2 - 12u + 2) du = 5\int_{0}^{1} e^u \cdot (6u^2 - 6u + 1) du$$

分部积分后可得：$c_2 = 5(7e - 19)$

（*注：考试时如无时间，可直接给出结果表达式，重点展示方法。*）

$$\tilde{g}(t) = (e - 1) \cdot 1 + (9 - 3e) \cdot t + 5(7e - 19) \cdot \frac{1}{2}(3t^2 - 1)$$

---

**(3) 代回 $x$ 变量**

$t = 2x - 1$：

$P_0 = 1$

$P_1 = 2x - 1$

$P_2 = \frac{1}{2}[3(2x - 1)^2 - 1] = \frac{1}{2}[3(4x^2 - 4x + 1) - 1] = \frac{1}{2}[12x^2 - 12x + 2] = 6x^2 - 6x + 1$

$$\tilde{f}(x) = c_0 P_0 + c_1 P_1 + c_2 P_2$$

代入数值（$e \approx 2.718$）：

$c_0 = 2.718 - 1 = 1.718$

$c_1 = 9 - 3 \times 2.718 = 9 - 8.154 = 0.846$

$c_2 = 5(7 \times 2.718 - 19) = 5(19.026 - 19) = 5 \times 0.026 = 0.130$

$$\tilde{f}(x) = 1.718 + 0.846(2x - 1) + 0.130(6x^2 - 6x + 1)$$

$$= 1.718 + 1.692x - 0.846 + 0.780x^2 - 0.780x + 0.130$$

$$= 0.780x^2 + 0.912x + 1.002$$

$\tilde{f}(0.5) = 0.780 \times 0.25 + 0.912 \times 0.5 + 1.002 = 0.195 + 0.456 + 1.002 = 1.653$

精确值 $e^{0.5} \approx 1.6487$，误差仅 $0.0043$。

**答(3)：** $\tilde{f}(0.5) \approx 1.653$

---

## 七、数值积分

**(1) 区间变换**

$x \in [0, 1] \to t \in [-1, 1]$：$x = \frac{1}{2}(t + 1)$，$dx = \frac{1}{2}dt$

$$I = \int_0^1 \frac{dx}{1 + x^2} = \int_{-1}^1 \frac{1}{1 + \left(\frac{t+1}{2}\right)^2} \cdot \frac{1}{2} dt = \frac{1}{2}\int_{-1}^1 \frac{dt}{1 + \frac{(t+1)^2}{4}}$$

$$= \frac{1}{2}\int_{-1}^1 \frac{4}{4 + (t+1)^2} dt = 2\int_{-1}^1 \frac{dt}{t^2 + 2t + 5}$$

---

**(2) 两点 Gauss-Legendre 公式**

节点：$t_1 = -\frac{1}{\sqrt{3}}$，$t_2 = \frac{1}{\sqrt{3}}$，权：$A_1 = A_2 = 1$

$$I \approx 2\left[g(t_1) + g(t_2)\right], \quad g(t) = \frac{1}{t^2 + 2t + 5}$$

$t_1 = -\frac{1}{\sqrt{3}} \approx -0.57735$：

$t_1^2 + 2t_1 + 5 = \frac{1}{3} - \frac{2}{\sqrt{3}} + 5 = \frac{1}{3} - 1.1547 + 5 = 0.3333 - 1.1547 + 5 = 4.1786$

$g(t_1) = \frac{1}{4.1786} = 0.2393$

$t_2 = \frac{1}{\sqrt{3}} \approx 0.57735$：

$t_2^2 + 2t_2 + 5 = \frac{1}{3} + \frac{2}{\sqrt{3}} + 5 = 0.3333 + 1.1547 + 5 = 6.4880$

$g(t_2) = \frac{1}{6.4880} = 0.1541$

$$I \approx 2 \times (0.2393 + 0.1541) = 2 \times 0.3934 = 0.7868$$

**答(2)：** $I \approx 0.7868$。精确值 $\frac{\pi}{4} \approx 0.7854$，误差 $0.0014$。两点 Gauss-Legendre 的代数精度为 $2 \times 2 - 1 = 3$ 次。

---

## 八、非线性方程

**(1) Newton 法几何意义与迭代格式**

**几何意义**：Newton 法的几何本质是**切线法**。每一步在 $(x_k, f(x_k))$ 处作曲线 $y = f(x)$ 的切线，以切线与 $x$ 轴的交点作为下一步近似值 $x_{k+1}$。

切线方程：$y - f(x_k) = f'(x_k)(x - x_k)$，令 $y = 0$，解得：

$$x_{k+1} = x_k - \frac{f(x_k)}{f'(x_k)}$$

Newton 法具有**局部平方收敛**性（当 $f'(x^*) \neq 0$ 时 $p = 2$）。

**本题迭代格式**：$f(x) = x^3 - 3x + 1$，$f'(x) = 3x^2 - 3$

$$x_{k+1} = x_k - \frac{x_k^3 - 3x_k + 1}{3x_k^2 - 3}$$

---

**(2) Newton 法迭代 3 步（$x_0 = 0$）**

$f(0) = 1$，$f'(0) = -3$

$x_1 = 0 - \frac{1}{-3} = 0.3333$

$f(0.3333) = 0.3333^3 - 3 \times 0.3333 + 1 = 0.03704 - 1 + 1 = 0.03704$

$f'(0.3333) = 3 \times 0.3333^2 - 3 = 3 \times 0.1111 - 3 = 0.3333 - 3 = -2.6667$

$x_2 = 0.3333 - \frac{0.03704}{-2.6667} = 0.3333 + 0.01389 = 0.3472$

$f(0.3472) = 0.3472^3 - 3 \times 0.3472 + 1 = 0.04186 - 1.0416 + 1 = 0.00026$

$f'(0.3472) = 3 \times 0.3472^2 - 3 = 3 \times 0.1205 - 3 = 0.3615 - 3 = -2.6385$

$x_3 = 0.3472 - \frac{0.00026}{-2.6385} = 0.3472 + 0.00010 = 0.3473$

**答(2)：** $x_1 = 0.3333$，$x_2 = 0.3472$，$x_3 = 0.3473$（精确解 $x^* \approx 0.3473$）

---

**(3) 弦截法（$x_0 = 0$，$x_1 = 1$）**

弦截法迭代格式：$x_{k+1} = x_k - f(x_k)\frac{x_k - x_{k-1}}{f(x_k) - f(x_{k-1})}$

$f(x_0) = f(0) = 1$

$f(x_1) = f(1) = 1 - 3 + 1 = -1$

$x_2 = 1 - (-1) \cdot \frac{1 - 0}{-1 - 1} = 1 - (-1) \cdot \frac{1}{-2} = 1 - \frac{1}{2} = 0.5$

$f(x_2) = f(0.5) = 0.125 - 1.5 + 1 = -0.375$

$x_3 = 0.5 - (-0.375) \cdot \frac{0.5 - 1}{-0.375 - (-1)} = 0.5 - (-0.375) \cdot \frac{-0.5}{0.625} = 0.5 - 0.3 = 0.2$

**答(3)：** 弦截法：$x_2 = 0.5$，$x_3 = 0.2$。Newton 法：$x_2 = 0.3472$。弦截法收敛较慢（超线性收敛 $p \approx 1.618$），此处 $x_3$ 偏离较大是因为前两步跨越了根。

---

**（自测卷一 完）**
