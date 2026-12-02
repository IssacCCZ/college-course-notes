# 计算方法 期末自测卷（新样卷 一）

**说明**：共 8 道大题，题型与 2025-2026 样卷一致。数值结果保留 **4 位有效数字**。

---

## 一、误差界与稳定表达（10 分）

(1) 已知近似数 $x^* = 3.1416$，真值 $x$ 满足 $3.1415 \leq x \leq 3.1417$。求 $x^*$ 的绝对误差范围和相对误差范围，并说明 $x^*$ 能保证几位有效数字。（4 分）

(2) 方程 $x^2 - 100x + 1 = 0$ 的两个根中有一个很小。若直接用求根公式，会出现什么数值问题？请写出计算小根时数值更稳定的等价公式。（6 分）

---

## 二、已知 LU 分解的使用与选主元判断（15 分）

设

$$A = \begin{bmatrix} 1 & 1 & 0 \\\\ 2 & 3 & 1 \\\\ 0 & 1 & 2 \end{bmatrix} = \begin{bmatrix} 1 & 0 & 0 \\\\ 2 & 1 & 0 \\\\ 0 & 1 & 1 \end{bmatrix}\begin{bmatrix} 1 & 1 & 0 \\\\ 0 & 1 & 1 \\\\ 0 & 0 & 1 \end{bmatrix} = LU$$

(1) 不重新做消去，利用已给 $LU$ 分别求解 $Ax = \begin{bmatrix} 2 \\\\ 7 \\\\ 5 \end{bmatrix}$ 和 $Az = \begin{bmatrix} 1 \\\\ 3 \\\\ 3 \end{bmatrix}$。写出前代和回代过程。（9 分）

(2) 对方阵 $C = \begin{bmatrix} 10^{-3} & 1 \\\\ 1 & 1 \end{bmatrix}$，$g = \begin{bmatrix} 1 \\\\ 2.000 \end{bmatrix}$。在保留 4 位有效数字的情况下，分别给出不选主元和部分选主元时的 LU 分解并求解。比较两种结果。（6 分）

---

## 三、迭代法的适用性与一步计算（15 分）

(1) 判断下列说法是否正确，并给出理由。（5 分）
(a) 若系数矩阵对称正定，则 Jacobi 法必收敛；
(b) SOR 法中 $\omega = 0.5$ 时称为超松弛法；
(c) 共轭梯度法理论上至多 $n$ 步收敛到精确解。

(2) 对方程组 $4x_1 + x_2 = 5$，$x_1 + 3x_2 = 4$，写出 SOR 迭代格式。取 $\omega = 0.5$，$x^{(0)} = (0, 0)^T$，计算一步。（5 分）

(3) 对 $A = \begin{bmatrix} 3 & 0 \\\\ 0 & 2 \end{bmatrix}$，$b = \begin{bmatrix} 3 \\\\ 2 \end{bmatrix}$，$x^{(0)} = (0, 0)^T$，执行共轭梯度法第一步，给出 $r^{(0)}$，$d^{(0)}$，$\lambda_0$，$x^{(1)}$，$r^{(1)}$，并验证 $r^{(1)} \perp r^{(0)}$。（5 分）

---

## 四、反幂法与 Householder 变换（10 分）

(1) 设 $A = \text{diag}(2, 4, 8)$，$\mu = 3.5$，$v^{(0)} = (1, 1, 1)^T$。对移位反幂法做一步：求解 $(A - \mu I)y^{(1)} = v^{(0)}$，再用 $\infty$-范数归一化得到 $v^{(1)}$。（5 分）

(2) 构造 Householder 反射矩阵 $H$，使 $H(0, 4, 3)^T = (5, 0, 0)^T$。写出 $H$ 并验证。（5 分）

---

## 五、插值误差与节点选择（15 分）

给定插值节点 $x_0 = -2, x_1 = 0, x_2 = 1$，对应函数值 $f(-2) = 5, f(0) = 1, f(2) = 9$（注：$x_2 = 2$，前有笔误请按此修正）。

改为：$x_0 = -1, x_1 = 0, x_2 = 2$，$f(-1) = 0, f(0) = 3, f(2) = 9$。

(1) 用 Lagrange 基函数在 $x = 1$ 处的取值，直接计算二次插值多项式 $p_2(1)$ 的值。（6 分）

(2) 若 $f \in C^3[-1, 2]$ 且 $|f^{(3)}(x)| \leq 24$，估计 $x = 1$ 处插值误差的上界。（5 分）

(3) 简述 Runge 现象及其物理成因，并至少给出两种在实际插值中避免振荡的策略。（4 分）

---

## 六、最小二乘与正交投影（10 分）

(1) 对数据

| $x_i$ | 0 | 1 | 2 |
|-------|---|---|---|
| $y_i$ | 1 | 3 | 7 |

用基函数 $\phi_0(x) = 1$，$\phi_1(x) = x - 1$ 作最小二乘拟合 $y = c_0 + c_1(x - 1)$。建立正规方程，求 $c_0, c_1$，并给出残差平方和。（6 分）

(2) 设 $P_0(x) = 1, P_1(x) = x$。在内积 $\langle f, g \rangle = \int_{-1}^1 f(x)g(x)dx$ 下，求 $f(x) = x^7$ 在 $\text{span}\{P_0, P_1\}$ 中的最佳平方逼近。（4 分）

---

## 七、差商选择、梯形误差与 Gauss 公式（15 分）

(1) 已知 $\sin 0.49 = 0.4706$，$\sin 0.50 = 0.4794$，$\sin 0.51 = 0.4882$。用中心差商估计 $(\sin x)'|_{x=0.5}$，并与精确值 $\cos 0.5 = 0.8776$ 比较误差。（5 分）

(2) 利用复合梯形公式误差估计，确定计算 $I = \int_0^1 \frac{1}{1+x}dx$ 时至少需要多少等分，才能保证误差不超过 $10^{-4}$。（5 分）

(3) 设 $[-1, 1]$ 上两点 Gauss-Legendre 公式为 $\int_{-1}^1 f(x)dx \approx A_1 f(\xi_1) + A_2 f(\xi_2)$，由对称性 $A_1 = A_2 = A$，$\xi_2 = -\xi_1 = t$。通过对 $1$ 和 $x^2$ 精确积分推导 $A$ 和 $t$，并写出该公式。（5 分）

---

## 八、非线性方程组 Newton 法与 Euler 法（10 分）

(1) 对非线性方程组

$$F(x, y) = \begin{bmatrix} x^2 - y - 2 \\\\ x + y^2 - 2 \end{bmatrix} = 0$$

写出 Newton 法所需的 Jacobi 矩阵，并从 $(x^{(0)}, y^{(0)}) = (2, 1)$ 出发计算一步。（6 分）

(2) 对初值问题 $y' = t - y$，$y(0) = 1$，取 $h = 0.5$，用显式 Euler 法计算 $y_1, y_2$，并写出 Euler 法局部截断误差阶。（4 分）

---

---

# 参考答案与详细解析

---

## 一、误差界与稳定表达

**(1) 误差范围与有效数字**

绝对误差 $e = x - x^*$，由 $x \in [3.1415, 3.1417]$：

$e \in [3.1415 - 3.1416, 3.1417 - 3.1416] = [-0.0001, 0.0001]$，即 $|e| \leq 0.0001 = 10^{-4}$

相对误差：$e_r = \frac{x - x^*}{x} = 1 - \frac{3.1416}{x}$

在区间 $[3.1415, 3.1417]$ 上单调递增：

$e_r \in \left[\frac{-0.0001}{3.1415}, \frac{0.0001}{3.1417}\right] \approx [-3.183 \times 10^{-5}, 3.183 \times 10^{-5}]$

$|e_r| \leq 3.2 \times 10^{-5}$

**有效数字**：$x^* = 3.1416$ 首位 $3$ 在 $10^0$ 位。$|e| = 10^{-4} \leq 0.5 \times 10^{-4}$（注意：1 位小数是 $10^{-1}$，4 位小数是 $10^{-4}$）。$|e| = 10^{-4} = \frac{1}{2} \times 10^{-3} \times 20\%$... 

检验：$|e| \leq \frac{1}{2} \times 10^{-n}$：
- $n=3$：$\frac{1}{2} \times 10^{-3} = 0.0005$，$0.0001 < 0.0005$ ✓
- $n=4$：$\frac{1}{2} \times 10^{-4} = 0.00005$，$0.0001 > 0.00005$ ✗

可保证 3 位小数准确。首位数在 $10^0$，加上 3 位小数 → **4 位有效数字**。

---

**(2) 稳定的等价公式**

方程 $x^2 - 100x + 1 = 0$，$a=1, b=-100, c=1$。

两根：大根 $x_1 \approx 99.99$，小根 $x_2 \approx 0.01000$

若用 $x = \frac{100 \pm \sqrt{10000 - 4}}{2}$ 求小根，则 $100 - \sqrt{9996} \approx 100 - 99.98 = 0.02$，是两个相近数相减，有效数字损失严重。

**稳定公式**（利用 $x_1 x_2 = c/a = 1$）：

先用稳定方式求大根：$x_1 = \frac{100 + \sqrt{9996}}{2}$（同号相加，稳定）

再用 $x_2 = \frac{1}{x_1}$ 求小根（除法，稳定）

或直接用分子有理化：$x_2 = \frac{2}{100 + \sqrt{9996}}$

**答：** 小根 $\approx \frac{2}{100 + 99.98} \approx 0.01000$

---

## 二、已知 LU 分解的使用与选主元判断

**(1) 两个右端项的求解**

**第一个右端项** $Ax = (2, 7, 5)^T$：

前代 $Ly = b$：
$y_1 = 2$
$2y_1 + y_2 = 7 \Rightarrow 4 + y_2 = 7 \Rightarrow y_2 = 3$
$y_2 + y_3 = 5 \Rightarrow y_3 = 2$

回代 $Ux = y$：
$x_3 = 2$
$x_2 + x_3 = 3 \Rightarrow x_2 = 1$
$x_1 + x_2 = 2 \Rightarrow x_1 = 1$

$x = (1, 1, 2)^T$

**第二个右端项** $Az = (1, 3, 3)^T$：

前代 $Lw = b$：
$w_1 = 1$
$2w_1 + w_2 = 3 \Rightarrow w_2 = 1$
$w_2 + w_3 = 3 \Rightarrow w_3 = 2$

回代 $Uz = w$：
$z_3 = 2$
$z_2 + z_3 = 1 \Rightarrow z_2 = -1$
$z_1 + z_2 = 1 \Rightarrow z_1 = 2$

$z = (2, -1, 2)^T$

---

**(2) 选主元对比**

**不选主元：** $C = \begin{bmatrix} 10^{-3} & 1 \\\\ 1 & 1 \end{bmatrix}$，主元 $= 10^{-3}$，乘子 $m_{21} = \frac{1}{10^{-3}} = 10^3$

$L_0 = \begin{bmatrix} 1 & 0 \\\\ 10^3 & 1 \end{bmatrix}$，$U_0 = \begin{bmatrix} 10^{-3} & 1 \\\\ 0 & 1 - 10^3 \end{bmatrix} = \begin{bmatrix} 10^{-3} & 1 \\\\ 0 & -999 \end{bmatrix}$

前代：$y_1 = 1$，$y_2 = 2.000 - 10^3 \times 1 = -998$

回代：$x_2 = \frac{-998}{-999} \approx 0.9990$，$x_1 = \frac{1 - 0.9990}{10^{-3}} = 1.000$

$x_{\text{np}} \approx (1.000, 0.9990)^T$

**部分选主元：** 交换两行，$P = \begin{bmatrix} 0 & 1 \\\\ 1 & 0 \end{bmatrix}$，$PC = \begin{bmatrix} 1 & 1 \\\\ 10^{-3} & 1 \end{bmatrix}$

乘子 $m_{21} = \frac{10^{-3}}{1} = 10^{-3}$（受控！）

$L_1 = \begin{bmatrix} 1 & 0 \\\\ 10^{-3} & 1 \end{bmatrix}$，$U_1 = \begin{bmatrix} 1 & 1 \\\\ 0 & 1 - 10^{-3} \end{bmatrix} = \begin{bmatrix} 1 & 1 \\\\ 0 & 0.9990 \end{bmatrix}$

$Pg = \begin{bmatrix} 2.000 \\\\ 1 \end{bmatrix}$，前代：$\tilde{y}_1 = 2.000$，$\tilde{y}_2 = 1 - 10^{-3} \times 2.000 = 0.9980$

回代：$x_2 = \frac{0.9980}{0.9990} \approx 0.9990$，$x_1 = 2.000 - 0.9990 = 1.001$

$x_{\text{p}} \approx (1.001, 0.9990)^T$

**精确解：** $x^* = (\frac{1000}{999}, \frac{998}{999}) \approx (1.0010, 0.9990)^T$

不选主元 $x_1 = 1.000$ 偏离精确值，误差放大了一个量级。部分选主元乘子小 $10^6$ 倍，数值稳定。

---

## 三、迭代法的适用性与一步计算

**(1) 判断题**

(a) **错误。** 对称正定是共轭梯度法的充分条件，但不是 Jacobi 法收敛的充分条件。反例：$A = \begin{bmatrix} 1 & 2 \\\\ 2 & 1 \end{bmatrix}$ 对称正定，但 Jacobi 法不收敛（$\rho(B_J) = 2 > 1$）。

(b) **错误。** $\omega < 1$ 称为**低松弛**（under-relaxation），$\omega > 1$ 称为**超松弛**（over-relaxation）。$\omega = 1$ 退化为 Gauss-Seidel。

(c) **正确。** 在精确算术下，共轭梯度法至多 $n$ 步收敛到 $n$ 维线性方程组的精确解（因为最多 $n$ 个 $A$-共轭方向）。

---

**(2) SOR 一步计算**

SOR 迭代格式：

$$x_1^{(k+1)} = (1-\omega)x_1^{(k)} + \frac{\omega}{4}(5 - x_2^{(k)})$$

$$x_2^{(k+1)} = (1-\omega)x_2^{(k)} + \frac{\omega}{3}(4 - x_1^{(k+1)})$$

取 $\omega = 0.5$，$x^{(0)} = (0, 0)^T$：

$x_1^{(1)} = 0.5 \times 0 + \frac{0.5}{4}(5 - 0) = \frac{2.5}{4} = 0.625$

$x_2^{(1)} = 0.5 \times 0 + \frac{0.5}{3}(4 - 0.625) = \frac{1.6875}{3} = 0.5625$

$x^{(1)} = (0.6250, 0.5625)^T$

---

**(3) CG 第一步**

$r^{(0)} = b - Ax^{(0)} = \begin{bmatrix} 3 \\\\ 2 \end{bmatrix}$

$d^{(0)} = r^{(0)} = \begin{bmatrix} 3 \\\\ 2 \end{bmatrix}$

$Ad^{(0)} = \begin{bmatrix} 3 & 0 \\\\ 0 & 2 \end{bmatrix}\begin{bmatrix} 3 \\\\ 2 \end{bmatrix} = \begin{bmatrix} 9 \\\\ 4 \end{bmatrix}$

$\lambda_0 = \frac{\langle r^{(0)}, r^{(0)} \rangle}{\langle d^{(0)}, Ad^{(0)} \rangle} = \frac{9+4}{27+8} = \frac{13}{35} \approx 0.3714$

$x^{(1)} = x^{(0)} + \lambda_0 d^{(0)} = \begin{bmatrix} 0 \\\\ 0 \end{bmatrix} + \frac{13}{35}\begin{bmatrix} 3 \\\\ 2 \end{bmatrix} = \begin{bmatrix} \frac{39}{35} \\\\ \frac{26}{35} \end{bmatrix} \approx \begin{bmatrix} 1.114 \\\\ 0.7429 \end{bmatrix}$

$r^{(1)} = b - Ax^{(1)} = \begin{bmatrix} 3 \\\\ 2 \end{bmatrix} - \begin{bmatrix} 3 \times \frac{39}{35} \\\\ 2 \times \frac{26}{35} \end{bmatrix} = \begin{bmatrix} 3 - \frac{117}{35} \\\\ 2 - \frac{52}{35} \end{bmatrix} = \begin{bmatrix} -\frac{12}{35} \\\\ \frac{18}{35} \end{bmatrix}$

验证：$\langle r^{(1)}, r^{(0)} \rangle = -\frac{12}{35} \times 3 + \frac{18}{35} \times 2 = \frac{-36+36}{35} = 0$ ✓

---

## 四、反幂法与 Householder 变换

**(1) 移位反幂法一步**

$A - \mu I = \text{diag}(2-3.5, 4-3.5, 8-3.5) = \text{diag}(-1.5, 0.5, 4.5)$

解 $(A-\mu I)y^{(1)} = v^{(0)} = (1, 1, 1)^T$：

$y_1 = \frac{1}{-1.5} = -0.6667$

$y_2 = \frac{1}{0.5} = 2$

$y_3 = \frac{1}{4.5} = 0.2222$

$\|y^{(1)}\|_{\infty} = 2$，$v^{(1)} = \frac{y^{(1)}}{2} = (-0.3333, 1, 0.1111)^T$

$\mu = 3.5$ 最接近特征值 4，迭代将趋向特征值 4 的特征向量。

---

**(2) Householder 反射**

$v = (0, 4, 3)^T$，$\|v\|_2 = \sqrt{16 + 9} = 5$

$u = v - 5e_1 = (-5, 4, 3)^T$，$u^T u = 25 + 16 + 9 = 50$

$$H = I - \frac{2}{u^T u}uu^T = I - \frac{1}{25}uu^T$$

$$H = \begin{bmatrix} 1 & 0 & 0 \\\\ 0 & 1 & 0 \\\\ 0 & 0 & 1 \end{bmatrix} - \frac{1}{25}\begin{bmatrix} 25 & -20 & -15 \\\\ -20 & 16 & 12 \\\\ -15 & 12 & 9 \end{bmatrix} = \begin{bmatrix} 0 & \frac{4}{5} & \frac{3}{5} \\\\ \frac{4}{5} & \frac{9}{25} & -\frac{12}{25} \\\\ \frac{3}{5} & -\frac{12}{25} & \frac{16}{25} \end{bmatrix}$$

验证 $H(0, 4, 3)^T = (0 + \frac{16}{5} + \frac{9}{5}, 0 + \frac{36}{25} - \frac{36}{25}, 0 - \frac{48}{25} + \frac{48}{25})^T = (5, 0, 0)^T$ ✓

---

## 五、插值误差与节点选择

**(1) Lagrange 基函数在 $x = 1$ 处的值**

节点 $(-1, 0), (0, 3), (2, 9)$

$l_0(1) = \frac{(1-0)(1-2)}{(-1-0)(-1-2)} = \frac{1 \times (-1)}{(-1) \times (-3)} = \frac{-1}{3} = -\frac{1}{3}$

$l_1(1) = \frac{(1-(-1))(1-2)}{(0-(-1))(0-2)} = \frac{2 \times (-1)}{1 \times (-2)} = \frac{-2}{-2} = 1$

$l_2(1) = \frac{(1-(-1))(1-0)}{(2-(-1))(2-0)} = \frac{2 \times 1}{3 \times 2} = \frac{2}{6} = \frac{1}{3}$

$p_2(1) = 0 \cdot l_0(1) + 3 \cdot l_1(1) + 9 \cdot l_2(1) = 3 + 3 = 6$

---

**(2) 误差上界**

余项 $R_2(x) = \frac{f^{(3)}(\xi)}{3!}(x+1)(x-0)(x-2)$

在 $x = 1$：$|(1+1) \cdot 1 \cdot (1-2)| = 2$

$|R_2(1)| \leq \frac{24}{6} \times 2 = 8$

---

**(3) Runge 现象**

**Runge 现象**：在等距节点上作高次多项式插值时，插值多项式在区间端点附近可能出现强烈振荡。其物理成因是等距节点在区间两端信息密度不足，导致多项式为了"穿过"所有节点而在端点处过度弯曲。经典例子：$f(x) = \frac{1}{1+25x^2}$ 在 $[-1, 1]$ 上。

**避免策略**：(a) 采用分段低次插值（如三次样条）；(b) 使用非等距节点（如 Chebyshev 节点，在端点处更密）；(c) 避免盲目使用超过 7 次的高次等距插值。

---

## 六、最小二乘与正交投影

**(1) 离散最小二乘**

设计矩阵 $B = \begin{bmatrix} 1 & 0-1=-1 \\\\ 1 & 1-1=0 \\\\ 1 & 2-1=1 \end{bmatrix} = \begin{bmatrix} 1 & -1 \\\\ 1 & 0 \\\\ 1 & 1 \end{bmatrix}$，$y = \begin{bmatrix} 1 \\\\ 3 \\\\ 7 \end{bmatrix}$

$B^T B = \begin{bmatrix} 3 & 0 \\\\ 0 & 2 \end{bmatrix}$，$B^T y = \begin{bmatrix} 1+3+7 \\\\ -1+0+7 \end{bmatrix} = \begin{bmatrix} 11 \\\\ 6 \end{bmatrix}$

正规方程：$\begin{bmatrix} 3 & 0 \\\\ 0 & 2 \end{bmatrix}\begin{bmatrix} c_0 \\\\ c_1 \end{bmatrix} = \begin{bmatrix} 11 \\\\ 6 \end{bmatrix}$ $\Rightarrow$ $c_0 = \frac{11}{3} \approx 3.667$，$c_1 = 3$

拟合函数：$y = \frac{11}{3} + 3(x-1) = 3x + \frac{2}{3}$

残差：$r_1 = 1 - (\frac{11}{3} - 3) = 1 - \frac{2}{3} = \frac{1}{3}$，$r_2 = 3 - \frac{11}{3} = -\frac{2}{3}$，$r_3 = 7 - (\frac{11}{3} + 3) = 7 - \frac{20}{3} = \frac{1}{3}$

残差平方和：$\frac{1}{9} + \frac{4}{9} + \frac{1}{9} = \frac{2}{3}$

---

**(2) 连续最佳平方逼近**

$f(x) = x^7$ 是奇函数，$P_0 = 1$ 是偶函数，$P_1 = x$ 是奇函数。

$\langle f, P_0 \rangle = \int_{-1}^1 x^7 \cdot 1\,dx = 0$（奇函数）$\Rightarrow$ $c_0 = 0$

$\langle f, P_1 \rangle = \int_{-1}^1 x^7 \cdot x\,dx = \int_{-1}^1 x^8 dx = \frac{2}{9}$

$\langle P_1, P_1 \rangle = \frac{2}{3}$

$c_1 = \frac{2/9}{2/3} = \frac{1}{3}$

最佳平方逼近：$p(x) = \frac{1}{3}x$

---

## 七、差商选择、梯形误差与 Gauss 公式

**(1) 中心差商**

取 $h = 0.01$：

$(\sin x)'|_{x=0.5} \approx \frac{\sin 0.51 - \sin 0.49}{2 \times 0.01} = \frac{0.4882 - 0.4706}{0.02} = \frac{0.0176}{0.02} = 0.8800$

精确值 $\cos 0.5 \approx 0.8776$，误差 $0.0024$（相对误差约 $0.27\%$）。

对比向前差商：$\frac{0.4882-0.4794}{0.01} = 0.8800$；向后差商：$\frac{0.4794-0.4706}{0.01} = 0.8800$。三者在 $h=0.01$ 时精度相当（因为 $\sin''(0.5)$ 恰好很小）。

---

**(2) 复合梯形误差估计**

$f(x) = \frac{1}{1+x}$，$f''(x) = \frac{2}{(1+x)^3}$

在 $[0, 1]$ 上，$\max |f''(x)| = 2$（在 $x = 0$ 处）

$|I - T_n| \leq \frac{1-0}{12} h^2 \times 2 = \frac{h^2}{6} = \frac{1}{6n^2}$

要求 $\frac{1}{6n^2} \leq 10^{-4}$ $\Rightarrow$ $n^2 \geq \frac{10^4}{6} \approx 1667$ $\Rightarrow$ $n \geq 40.8$

取 $n = 41$ 即可。

---

**(3) 两点 Gauss 公式推导**

$\int_{-1}^1 f(x)dx \approx A f(t) + A f(-t)$

$f=1$：$2A = 2 \Rightarrow A = 1$

$f=x^2$：$A t^2 + A (-t)^2 = 2t^2 = \frac{2}{3} \Rightarrow t = \frac{1}{\sqrt{3}}$

两点 Gauss-Legendre 公式：

$$\int_{-1}^1 f(x)dx \approx f\!\left(-\frac{1}{\sqrt{3}}\right) + f\!\left(\frac{1}{\sqrt{3}}\right)$$

代数精度 $= 4 - 1 = 3$（对 $x^3$ 精确，对 $x^4$ 不精确）。

---

## 八、非线性方程组 Newton 法与 Euler 法

**(1) 非线性方程组 Newton 一步**

$F(x, y) = \begin{bmatrix} x^2 - y - 2 \\\\ x + y^2 - 2 \end{bmatrix}$，$J(x, y) = \begin{bmatrix} 2x & -1 \\\\ 1 & 2y \end{bmatrix}$

在 $(2, 1)$：$F(2, 1) = \begin{bmatrix} 4-1-2 \\\\ 2+1-2 \end{bmatrix} = \begin{bmatrix} 1 \\\\ 1 \end{bmatrix}$，$J(2, 1) = \begin{bmatrix} 4 & -1 \\\\ 1 & 2 \end{bmatrix}$

解 $J \Delta = -F$：

$\begin{bmatrix} 4 & -1 \\\\ 1 & 2 \end{bmatrix}\begin{bmatrix} \Delta x \\\\ \Delta y \end{bmatrix} = \begin{bmatrix} -1 \\\\ -1 \end{bmatrix}$

$4\Delta x - \Delta y = -1$，$\Delta x + 2\Delta y = -1$

第二式 $\times 4$：$4\Delta x + 8\Delta y = -4$，减第一式：$9\Delta y = -3 \Rightarrow \Delta y = -\frac{1}{3}$

$\Delta x = -1 - 2(-\frac{1}{3}) = -1 + \frac{2}{3} = -\frac{1}{3}$

$(x^{(1)}, y^{(1)}) = (2 - \frac{1}{3}, 1 - \frac{1}{3}) = (\frac{5}{3}, \frac{2}{3}) \approx (1.667, 0.6667)$

---

**(2) 显式 Euler 法**

$f(t, y) = t - y$，$t_0 = 0, y_0 = 1, h = 0.5$

$t_1 = 0.5$，$y_1 = 1 + 0.5 \times (0 - 1) = 1 - 0.5 = 0.5$

$t_2 = 1.0$，$y_2 = 0.5 + 0.5 \times (0.5 - 0.5) = 0.5 + 0 = 0.5$

Euler 法局部截断误差为 $O(h^2)$（一阶方法，全局 $O(h)$）。

---

**（新样卷一 完）**
