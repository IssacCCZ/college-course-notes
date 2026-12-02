# 计算方法 期末自测卷（三）

**说明**：共 8 道大题。数值结果保留 **4 位有效数字**。

---

## 一、误差分析（10 分）

设 $x^* = 0.3010$，精确值 $x = \log_{10} 2 \approx 0.301030$；$y^* = 0.4771$，精确值 $y = \log_{10} 3 \approx 0.477121$。函数 $f(x, y) = xy + \frac{x}{y}$。

(1) 求 $x^*$ 和 $y^*$ 各有几位有效数字。

(2) 求 $f(x^*, y^*)$ 的绝对误差和相对误差。

(3) 利用一元误差传播思想：若 $|\Delta x| \leq 0.5 \times 10^{-4}$，$|\Delta y| \leq 0.5 \times 10^{-4}$，求 $f(x^*, y^*)$ 的绝对误差限。

---

## 二、线性方程组直接法（15 分）

已知方程组 $Ax = b$，其中

$$A = \begin{bmatrix} 1 & 2 & 3 \\\\ 2 & 5 & 2 \\\\ 3 & 1 & 5 \end{bmatrix}, \quad b = \begin{bmatrix} 6 \\\\ 9 \\\\ 9 \end{bmatrix}$$

(1) 对 $A$ 进行 Doolittle 分解 $A = LU$。

(2) 用 $LU$ 分解求 $\det(A)$。

(3) 解方程组 $Ax = b$。

---

## 三、线性方程组迭代法（15 分）

设线性方程组 $Ax = b$，其中

$$A = \begin{bmatrix} 2 & 1 \\\\ 1 & 2 \end{bmatrix}, \quad b = \begin{bmatrix} 3 \\\\ 3 \end{bmatrix}$$

(1) 写出 Jacobi 迭代法和 Gauss-Seidel 迭代法的迭代矩阵 $B_J$ 和 $B_{GS}$。

(2) 分别计算 $\rho(B_J)$ 和 $\rho(B_{GS})$，判断两种迭代法的收敛性。

(3) 取 $x^{(0)} = \begin{bmatrix} 0 \\\\ 0 \end{bmatrix}$，用收敛的那种方法迭代 3 步（保留 4 位有效数字），比较收敛速度。

---

## 四、矩阵特征值与特征向量（15 分）

已知矩阵

$$A = \begin{bmatrix} 4 & 3 \\\\ 3 & 4 \end{bmatrix}$$

(1) 用 Jacobi 方法求 $A$ 的全部特征值和特征向量。写出 Givens 旋转矩阵 $G$，并验证 $G^T A G$ 为对角阵。

(2) 取初始向量 $v^{(0)} = \begin{bmatrix} 1 \\\\ 1 \end{bmatrix}$，用幂法迭代 3 步，求按模最大特征值。与 (1) 的精确结果对比。

---

## 五、插值法（15 分）

已知数据：

| $x_i$ | 0 | 1 | 2 |
|-------|---|---|---|
| $f(x_i)$ | 1 | 3 | 9 |

(1) 用 Lagrange 插值法求二次插值多项式 $L_2(x)$。

(2) 构造差商表，用 Newton 插值法求 $N_2(x)$，验证 $L_2(x) = N_2(x)$。

(3) 补充条件 $f'(2) = 12$，求 Hermite 插值多项式 $H_3(x)$（用重节点 Newton 法）。

---

## 六、函数逼近（15 分）

设 $f(x) = \sin(\pi x)$ 在区间 $[-1, 1]$ 上。

(1) 用 Legendre 多项式 $P_0(x) = 1$，$P_1(x) = x$，$P_2(x) = \frac{1}{2}(3x^2 - 1)$，求 $f(x)$ 在 $[-1, 1]$ 上的最佳平方逼近二次多项式 $S_2(x)$。

提示：$\int_{-1}^{1} \sin(\pi x) dx = 0$，$\int_{-1}^{1} x\sin(\pi x) dx = \frac{2}{\pi}$，$\int_{-1}^{1} x^2\sin(\pi x) dx = 0$

(2) 计算 $S_2(0.5)$，并与精确值 $\sin(0.5\pi) = 1$ 比较。

---

## 七、数值积分（10 分）

用 Gauss-Legendre 求积公式近似计算：

$$I = \int_0^2 \frac{dx}{1 + x}$$

(1) 将积分区间 $[0, 2]$ 变换到 $[-1, 1]$，写出变换后的积分表达式。

(2) 用三点 Gauss-Legendre 公式近似计算 $I$（保留 4 位有效数字）。

节点：$t_1 = -\sqrt{3/5} \approx -0.774597$，$t_2 = 0$，$t_3 = \sqrt{3/5} \approx 0.774597$

权：$A_1 = A_3 = 5/9 \approx 0.555556$，$A_2 = 8/9 \approx 0.888889$

已知精确值 $I = \ln 3 \approx 1.0986$。

---

## 八、非线性方程（10 分）

设方程 $f(x) = \cos x - x = 0$。

(1) 证明方程在 $[0, \pi/2]$ 内有唯一实根。

(2) 写出 Newton 迭代格式，取 $x_0 = 1$，迭代 3 步（保留 4 位有效数字）。

(3) 取 $x_0 = 0$，$x_1 = 1$，用弦截法求 $x_2$ 和 $x_3$（保留 4 位有效数字）。

---

---

# 参考答案与详细解析

---

## 一、误差分析

**(1) 有效数字**

$x^* = 0.3010$，$x = 0.301030\ldots$，$\Delta x = 0.3010 - 0.301030 = -3.0 \times 10^{-5}$

$|\Delta x| = 3.0 \times 10^{-5} \leq 0.5 \times 10^{-4}$（$n = 4$）：4 位有效数字 ✓

$y^* = 0.4771$，$y = 0.477121\ldots$，$\Delta y = 0.4771 - 0.477121 = -2.1 \times 10^{-5}$

$|\Delta y| = 2.1 \times 10^{-5} \leq 0.5 \times 10^{-4}$（$n = 4$）：4 位有效数字 ✓

**答(1)：** $x^*$ 和 $y^*$ 均有 4 位有效数字。

---

**(2) 绝对误差和相对误差**

$f(x, y) = xy + \frac{x}{y}$

$f^* = 0.3010 \times 0.4771 + \frac{0.3010}{0.4771} = 0.143607 + 0.63089 = 0.7745$

$f_{\text{exact}} = 0.301030 \times 0.477121 + \frac{0.301030}{0.477121} = 0.143628 + 0.630975 = 0.774603$

$\Delta f = 0.7745 - 0.774603 = -0.000103$

$e_r = \frac{-0.000103}{0.774603} \approx -1.330 \times 10^{-4}$

**答(2)：** $\Delta f \approx -1.030 \times 10^{-4}$，$e_r \approx -1.330 \times 10^{-4}$

---

**(3) 绝对误差限**

$\frac{\partial f}{\partial x} = y + \frac{1}{y}$，$\frac{\partial f}{\partial y} = x - \frac{x}{y^2}$

在 $(x^*, y^*) = (0.3010, 0.4771)$：

$\frac{\partial f}{\partial x} = 0.4771 + \frac{1}{0.4771} = 0.4771 + 2.096 = 2.573$

$\frac{\partial f}{\partial y} = 0.3010 - \frac{0.3010}{0.4771^2} = 0.3010 - \frac{0.3010}{0.2276} = 0.3010 - 1.322 = -1.021$

误差限：$\varepsilon_f = \left|\frac{\partial f}{\partial x}\right| \varepsilon_x + \left|\frac{\partial f}{\partial y}\right| \varepsilon_y$

$= 2.573 \times 0.5 \times 10^{-4} + 1.021 \times 0.5 \times 10^{-4}$

$= (2.573 + 1.021) \times 0.5 \times 10^{-4} = 3.594 \times 0.5 \times 10^{-4} = 1.797 \times 10^{-4}$

**答(3)：** 绝对误差限 $\varepsilon_f \approx 1.797 \times 10^{-4}$

---

## 二、线性方程组直接法

**(1) Doolittle 分解 $A = LU$**

设 $L = \begin{bmatrix} 1 & 0 & 0 \\\\ l_{21} & 1 & 0 \\\\ l_{31} & l_{32} & 1 \end{bmatrix}$，$U = \begin{bmatrix} u_{11} & u_{12} & u_{13} \\\\ 0 & u_{22} & u_{23} \\\\ 0 & 0 & u_{33} \end{bmatrix}$

逐列计算：

$u_{11} = a_{11} = 1$，$l_{21} = a_{21}/u_{11} = 2/1 = 2$，$l_{31} = 3/1 = 3$

$u_{12} = a_{12} = 2$，$u_{22} = a_{22} - l_{21}u_{12} = 5 - 2 \times 2 = 1$

$l_{32} = (a_{32} - l_{31}u_{12})/u_{22} = (1 - 3 \times 2)/1 = -5$

$u_{13} = a_{13} = 3$，$u_{23} = a_{23} - l_{21}u_{13} = 2 - 2 \times 3 = -4$

$u_{33} = a_{33} - l_{31}u_{13} - l_{32}u_{23} = 5 - 3 \times 3 - (-5)(-4) = 5 - 9 - 20 = -24$

$$L = \begin{bmatrix} 1 & 0 & 0 \\\\ 2 & 1 & 0 \\\\ 3 & -5 & 1 \end{bmatrix}, \quad U = \begin{bmatrix} 1 & 2 & 3 \\\\ 0 & 1 & -4 \\\\ 0 & 0 & -24 \end{bmatrix}$$

---

**(2) 行列式**

$\det(A) = \det(L) \cdot \det(U) = 1 \cdot (1 \times 1 \times (-24)) = -24$

（直接验证：$\det(A) = 1 \times (25 - 2) - 2 \times (10 - 6) + 3 \times (2 - 15) = 23 - 8 - 39 = -24$ ✓）

**答(2)：** $\det(A) = -24$

---

**(3) 解方程组**

**前代 $Ly = b$：**

$y_1 = 6$

$2y_1 + y_2 = 9 \Rightarrow 12 + y_2 = 9 \Rightarrow y_2 = -3$

$3y_1 - 5y_2 + y_3 = 9 \Rightarrow 18 + 15 + y_3 = 9 \Rightarrow y_3 = -24$

**回代 $Ux = y$：**

$-24 x_3 = -24 \Rightarrow x_3 = 1$

$x_2 - 4 \times 1 = -3 \Rightarrow x_2 = 1$

$x_1 + 2 \times 1 + 3 \times 1 = 6 \Rightarrow x_1 = 1$

**答(3)：** $x = (1, 1, 1)^T$

---

## 三、线性方程组迭代法

**(1) 迭代矩阵**

$A = D + L + U$，其中 $D = \begin{bmatrix} 2 & 0 \\\\ 0 & 2 \end{bmatrix}$，$L = \begin{bmatrix} 0 & 0 \\\\ 1 & 0 \end{bmatrix}$，$U = \begin{bmatrix} 0 & 1 \\\\ 0 & 0 \end{bmatrix}$

**Jacobi：** $B_J = -D^{-1}(L + U) = -\frac{1}{2}\begin{bmatrix} 0 & 1 \\\\ 1 & 0 \end{bmatrix} = \begin{bmatrix} 0 & -0.5 \\\\ -0.5 & 0 \end{bmatrix}$

**Gauss-Seidel：** $B_{GS} = -(D + L)^{-1}U$

$(D + L)^{-1} = \begin{bmatrix} 2 & 0 \\\\ 1 & 2 \end{bmatrix}^{-1} = \frac{1}{4}\begin{bmatrix} 2 & 0 \\\\ -1 & 2 \end{bmatrix} = \begin{bmatrix} 0.5 & 0 \\\\ -0.25 & 0.5 \end{bmatrix}$

$B_{GS} = -\begin{bmatrix} 0.5 & 0 \\\\ -0.25 & 0.5 \end{bmatrix}\begin{bmatrix} 0 & 1 \\\\ 0 & 0 \end{bmatrix} = \begin{bmatrix} 0 & -0.5 \\\\ 0 & 0.25 \end{bmatrix}$

**答(1)：** $B_J = \begin{bmatrix} 0 & -0.5 \\\\ -0.5 & 0 \end{bmatrix}$，$B_{GS} = \begin{bmatrix} 0 & -0.5 \\\\ 0 & 0.25 \end{bmatrix}$

---

**(2) 谱半径与收敛性**

**Jacobi：** $B_J$ 特征值：$\det(\lambda I - B_J) = \begin{vmatrix} \lambda & 0.5 \\\\ 0.5 & \lambda \end{vmatrix} = \lambda^2 - 0.25 = 0$，$\lambda = \pm 0.5$

$\rho(B_J) = 0.5 < 1$ → **收敛**

**Gauss-Seidel：** $B_{GS}$ 为上三角矩阵，特征值为对角元：$\lambda_1 = 0, \lambda_2 = 0.25$

$\rho(B_{GS}) = 0.25 < 1$ → **收敛**

**答(2)：** 两种方法均收敛。$\rho(B_{GS}) = 0.25 < \rho(B_J) = 0.5$，GS 法收敛更快。

---

**(3) 用 Gauss-Seidel 法迭代 3 步**

GS 迭代格式：$x_1^{(k+1)} = \frac{3 - x_2^{(k)}}{2}$，$x_2^{(k+1)} = \frac{3 - x_1^{(k+1)}}{2}$

$x^{(0)} = \begin{bmatrix} 0 \\\\ 0 \end{bmatrix}$

$k = 0$：$x_1^{(1)} = \frac{3 - 0}{2} = 1.5$，$x_2^{(1)} = \frac{3 - 1.5}{2} = 0.75$

$k = 1$：$x_1^{(2)} = \frac{3 - 0.75}{2} = 1.125$，$x_2^{(2)} = \frac{3 - 1.125}{2} = 0.9375$

$k = 2$：$x_1^{(3)} = \frac{3 - 0.9375}{2} = 1.031$，$x_2^{(3)} = \frac{3 - 1.031}{2} = 0.9845$

**答(3)：** $x^{(3)} = (1.031, 0.9845)^T$，精确解为 $(1, 1)^T$。3 步后 GS 法已接近精确解，收敛速度快于 Jacobi。

---

## 四、矩阵特征值与特征向量

**(1) Jacobi 方法求全部特征值**

$A = \begin{bmatrix} 4 & 3 \\\\ 3 & 4 \end{bmatrix}$，消去 $a_{12} = 3$。

$\tan 2\theta = \frac{2a_{12}}{a_{11} - a_{22}} = \frac{2 \times 3}{4 - 4} = \infty$，$2\theta = \frac{\pi}{2}$，$\theta = \frac{\pi}{4}$

$c = s = \frac{1}{\sqrt{2}} \approx 0.7071$

$$G = \begin{bmatrix} c & -s \\\\ s & c \end{bmatrix} = \frac{1}{\sqrt{2}}\begin{bmatrix} 1 & -1 \\\\ 1 & 1 \end{bmatrix}$$

$$G^T A G = \frac{1}{2}\begin{bmatrix} 1 & 1 \\\\ -1 & 1 \end{bmatrix}\begin{bmatrix} 4 & 3 \\\\ 3 & 4 \end{bmatrix}\begin{bmatrix} 1 & -1 \\\\ 1 & 1 \end{bmatrix}$$

先算 $AG = \begin{bmatrix} 4 & 3 \\\\ 3 & 4 \end{bmatrix}\begin{bmatrix} 1 & -1 \\\\ 1 & 1 \end{bmatrix} = \begin{bmatrix} 7 & -1 \\\\ 7 & 1 \end{bmatrix}$

$G^T(AG) = \begin{bmatrix} 1 & 1 \\\\ -1 & 1 \end{bmatrix}\begin{bmatrix} 7 & -1 \\\\ 7 & 1 \end{bmatrix} = \begin{bmatrix} 14 & 0 \\\\ 0 & 2 \end{bmatrix}$

再除以 $2$（因为 $G$ 有 $1/\sqrt{2}$ 因子，$G^T AG$ 需要完整乘积）：

实际 $G = \frac{1}{\sqrt{2}}\begin{bmatrix} 1 & -1 \\\\ 1 & 1 \end{bmatrix}$

$$G^T A G = \frac{1}{2}\begin{bmatrix} 1 & 1 \\\\ -1 & 1 \end{bmatrix}\begin{bmatrix} 4 & 3 \\\\ 3 & 4 \end{bmatrix}\begin{bmatrix} 1 & -1 \\\\ 1 & 1 \end{bmatrix} = \frac{1}{2}\begin{bmatrix} 14 & 0 \\\\ 0 & 2 \end{bmatrix} = \begin{bmatrix} 7 & 0 \\\\ 0 & 1 \end{bmatrix}$$

**答(1)：** 特征值 $\lambda_1 = 7$，$\lambda_2 = 1$。特征向量为 $G$ 的列：$v_1 = (\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}})^T$，$v_2 = (-\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}})^T$

---

**(2) 幂法验证**

$v^{(0)} = \begin{bmatrix} 1 \\\\ 1 \end{bmatrix}$

$u^{(1)} = Av^{(0)} = \begin{bmatrix} 7 \\\\ 7 \end{bmatrix}$，$\lambda^{(1)} = 7$，$v^{(1)} = \begin{bmatrix} 1 \\\\ 1 \end{bmatrix}$

$u^{(2)} = Av^{(1)} = \begin{bmatrix} 7 \\\\ 7 \end{bmatrix}$，$\lambda^{(2)} = 7$

**答(2)：** 幂法 3 步均得 $\lambda_{\max} = 7$，与 Jacobi 法结果 $7$ 完全一致。（因为 $v^{(0)}$ 恰好是 $\lambda = 7$ 的特征向量方向，故一步收敛。）

---

## 五、插值法

**(1) Lagrange 插值**

三点 $(0, 1), (1, 3), (2, 9)$

$$l_0(x) = \frac{(x-1)(x-2)}{(0-1)(0-2)} = \frac{(x-1)(x-2)}{2}$$

$$l_1(x) = \frac{x(x-2)}{(1-0)(1-2)} = -x(x-2)$$

$$l_2(x) = \frac{x(x-1)}{(2-0)(2-1)} = \frac{x(x-1)}{2}$$

$$L_2(x) = 1 \cdot \frac{x^2 - 3x + 2}{2} + 3 \cdot (-x^2 + 2x) + 9 \cdot \frac{x^2 - x}{2}$$

$$= \frac{x^2 - 3x + 2 - 6x^2 + 12x + 9x^2 - 9x}{2} = \frac{4x^2 + 0x + 2}{2} = 2x^2 + 1$$

**答(1)：** $L_2(x) = 2x^2 + 1$。验证：$L_2(0)=1$ ✓，$L_2(1)=3$ ✓，$L_2(2)=9$ ✓

---

**(2) Newton 插值**

差商表：

| $x_i$ | $f(x_i)$ | 一阶 | 二阶 |
|-------|----------|------|------|
| 0 | 1 | | |
| | | $\frac{3-1}{1-0}=2$ | |
| 1 | 3 | | $\frac{6-2}{2-0}=2$ |
| | | $\frac{9-3}{2-1}=6$ | |
| 2 | 9 | | |

$$N_2(x) = 1 + 2(x-0) + 2(x-0)(x-1) = 1 + 2x + 2x^2 - 2x = 2x^2 + 1$$

**答(2)：** $N_2(x) = 2x^2 + 1 = L_2(x)$ ✓

---

**(3) Hermite 插值（$f'(2) = 12$）**

四个条件：$f(0)=1, f(1)=3, f(2)=9, f'(2)=12$

节点序列（重节点在最后）：$(0, 1, 2, 2)$

**差商表（含重节点）：**

| $x$ | $f$ | 一阶 | 二阶 | 三阶 |
|-----|-----|------|------|------|
| 0 | 1 | | | |
| | | 2 | | |
| 1 | 3 | | 2 | |
| | | 6 | | ② |
| 2 | 9 | | ③ | |
| | | $f'(2)=12$ | | |
| 2 | 9 | | | |

$f[x_0, x_1] = 2$，$f[x_1, x_2] = 6$，$f[x_2, x_2] = f'(2) = 12$

$f[x_0, x_1, x_2] = \frac{6 - 2}{2 - 0} = 2$

$f[x_1, x_2, x_2] = \frac{12 - 6}{2 - 1} = 6$

$f[x_0, x_1, x_2, x_2] = \frac{6 - 2}{2 - 0} = 2$

$$H_3(x) = 1 + 2(x-0) + 2(x-0)(x-1) + 2(x-0)(x-1)(x-2)$$

$$= 1 + 2x + 2x(x-1) + 2x(x-1)(x-2)$$

$$= 1 + 2x + 2x^2 - 2x + 2x(x^2 - 3x + 2)$$

$$= 2x^2 + 1 + 2x^3 - 6x^2 + 4x = 2x^3 - 4x^2 + 4x + 1$$

**验证：** $H_3(0) = 1$ ✓，$H_3(1) = 2 - 4 + 4 + 1 = 3$ ✓，$H_3(2) = 16 - 16 + 8 + 1 = 9$ ✓

$H_3'(x) = 6x^2 - 8x + 4$，$H_3'(2) = 24 - 16 + 4 = 12$ ✓

**答(3)：** $H_3(x) = 2x^3 - 4x^2 + 4x + 1$

---

## 六、函数逼近

**(1) Legendre 最佳平方逼近**

$f(x) = \sin(\pi x)$ 在 $[-1, 1]$ 上。

由正交性：$c_k = \frac{\langle f, P_k \rangle}{\langle P_k, P_k \rangle}$，其中 $\langle f, g \rangle = \int_{-1}^{1} f(x)g(x)dx$

$\langle P_0, P_0 \rangle = 2$，$\langle P_1, P_1 \rangle = \frac{2}{3}$，$\langle P_2, P_2 \rangle = \frac{2}{5}$

$c_0$：$\langle f, P_0 \rangle = \int_{-1}^{1} \sin(\pi x) \cdot 1 \, dx = 0$（奇函数在对称区间）$\Rightarrow c_0 = 0$

$c_1$：$\langle f, P_1 \rangle = \int_{-1}^{1} x\sin(\pi x) dx = \frac{2}{\pi}$（提示）

$c_1 = \frac{2/\pi}{2/3} = \frac{3}{\pi}$

$c_2$：$\langle f, P_2 \rangle = \frac{1}{2}\int_{-1}^{1} (3x^2 - 1)\sin(\pi x) dx = \frac{1}{2}\left(3 \cdot 0 - 0\right) = 0$（$x^2\sin(\pi x)$ 和 $\sin(\pi x)$ 均为 0）

$c_2 = 0$

$$S_2(x) = c_0 P_0 + c_1 P_1 + c_2 P_2 = \frac{3}{\pi} \cdot x$$

**答(1)：** $S_2(x) = \frac{3}{\pi}x \approx 0.9549x$

---

**(2) 计算 $S_2(0.5)$**

$S_2(0.5) = \frac{3}{\pi} \times 0.5 = \frac{1.5}{\pi} \approx \frac{1.5}{3.1416} = 0.4775$

精确值 $\sin(0.5\pi) = 1$

**答(2)：** $S_2(0.5) \approx 0.4775$，与精确值 $1$ 相差较大。这是因为 $\sin(\pi x)$ 在 $[-1, 1]$ 上是奇函数，最佳平方逼近二次多项式只保留了线性项。（若需更高精度，应使用更高阶 Legendre 多项式。）

---

## 七、数值积分

**(1) 区间变换**

$x \in [0, 2] \to t \in [-1, 1]$：$x = t + 1$，$dx = dt$

$$I = \int_0^2 \frac{dx}{1 + x} = \int_{-1}^1 \frac{dt}{t + 2}$$

---

**(2) 三点 Gauss-Legendre**

$$I \approx A_1 g(t_1) + A_2 g(t_2) + A_3 g(t_3), \quad g(t) = \frac{1}{t + 2}$$

$g(-0.774597) = \frac{1}{-0.774597 + 2} = \frac{1}{1.225403} = 0.8161$

$g(0) = \frac{1}{2} = 0.5$

$g(0.774597) = \frac{1}{0.774597 + 2} = \frac{1}{2.774597} = 0.3604$

$$I \approx 0.555556 \times 0.8161 + 0.888889 \times 0.5 + 0.555556 \times 0.3604$$

$$= 0.4534 + 0.4444 + 0.2002 = 1.0980$$

**答(2)：** $I \approx 1.098$。精确值 $\ln 3 \approx 1.0986$，误差约 $6 \times 10^{-4}$。三点 Gauss-Legendre 公式代数精度为 5。

---

## 八、非线性方程

**(1) 根的存在唯一性**

$f(x) = \cos x - x$ 在 $[0, \frac{\pi}{2}]$ 上连续。

$f(0) = \cos 0 - 0 = 1 > 0$

$f(\frac{\pi}{2}) = \cos\frac{\pi}{2} - \frac{\pi}{2} = 0 - 1.571 = -1.571 < 0$

由零点定理，$[0, \frac{\pi}{2}]$ 内至少有一根。

$f'(x) = -\sin x - 1 \leq -1 < 0$（严格单调递减）。

**答(1)：** $f(x)$ 严格单调递减且端点异号，方程在 $[0, \frac{\pi}{2}]$ 内有唯一实根。

---

**(2) Newton 迭代**

$f'(x) = -\sin x - 1$

$$x_{k+1} = x_k - \frac{\cos x_k - x_k}{-\sin x_k - 1} = x_k + \frac{\cos x_k - x_k}{\sin x_k + 1}$$

$x_0 = 1$：

$\cos 1 = 0.5403$，$\sin 1 = 0.8415$

$x_1 = 1 + \frac{0.5403 - 1}{0.8415 + 1} = 1 + \frac{-0.4597}{1.8415} = 1 - 0.2496 = 0.7504$

$\cos(0.7504) = 0.7317$，$\sin(0.7504) = 0.6816$

$x_2 = 0.7504 + \frac{0.7317 - 0.7504}{0.6816 + 1} = 0.7504 + \frac{-0.0187}{1.6816} = 0.7504 - 0.01112 = 0.7393$

$\cos(0.7393) = 0.7391$，$\sin(0.7393) = 0.6736$

$x_3 = 0.7393 + \frac{0.7391 - 0.7393}{0.6736 + 1} = 0.7393 + \frac{-0.0002}{1.6736} = 0.7393 - 0.0001 = 0.7392$

**答(2)：** $x_1 = 0.7504$，$x_2 = 0.7393$，$x_3 = 0.7392$

---

**(3) 弦截法（$x_0 = 0$，$x_1 = 1$）**

弦截法：$x_{k+1} = x_k - f(x_k)\frac{x_k - x_{k-1}}{f(x_k) - f(x_{k-1})}$

$f(x_0) = f(0) = \cos 0 - 0 = 1$

$f(x_1) = f(1) = 0.5403 - 1 = -0.4597$

$x_2 = 1 - (-0.4597) \times \frac{1 - 0}{-0.4597 - 1} = 1 + 0.4597 \times \frac{1}{-1.4597} = 1 - 0.3150 = 0.6850$

$f(x_2) = \cos(0.6850) - 0.6850 = 0.7740 - 0.6850 = 0.0890$

$x_3 = 0.6850 - 0.0890 \times \frac{0.6850 - 1}{0.0890 - (-0.4597)} = 0.6850 - 0.0890 \times \frac{-0.3150}{0.5487} = 0.6850 + 0.05109 = 0.7361$

**答(3)：** 弦截法：$x_2 = 0.6850$，$x_3 = 0.7361$。Newton 法：$x_2 = 0.7393$。弦截法收敛略慢（超线性收敛，$p \approx 1.618$）。

---

**（自测卷三 完）**
