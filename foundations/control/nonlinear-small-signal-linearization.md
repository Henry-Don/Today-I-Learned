# 非线性系统的小信号线性化：工作点、Jacobian 与有效范围

对非线性动态模型，先确定所研究的工作点、状态、输入和输出，再用局部导数建立增量模型。本文从 Taylor 余项推到状态空间矩阵，并说明何时需要换工作点或改用时变模型。

## 1. 非线性、工作点与扰动

### 1.1 从原方程到增量关系

线性映射满足 $T(ax_1+bx_2)=aT(x_1)+bT(x_2)$。仿射映射 $y=2x+3$ 以 $(x_0,y_0)=(1,5)$ 为基准可得到精确增量关系 $\Delta y=2\Delta x$。动态方程中，$xu$、$\sin u$、功率 $vi$ 和限幅均可引入非线性。LTI 系统则用常矩阵表示状态和输出方程。

### 1.2 工作点、平衡与时间尺度

工作点是标称运行状态及输入 $(x_0,u_0)$，需要包含完整模型相关的内部状态（电感电流、电容电压、PI 积分状态、PLL 状态等），不只是 P、Q、SCR 等外部指标。下标 0 是标称值，不必代表时间零。

固定输入 $u_0$ 下，平衡点严格满足：

$$
f(x_0,u_0)=0.
$$

平衡不等于稳定。稳定性是扰动后保持附近的性质；渐近稳定还要求返回平衡点。系统可存在多个平衡点，例如 $\dot x=x-x^3$，平衡点为 $-1,0,1$。两端局部渐近稳定，中间不稳定（导数分别为 $-2,1,-2$）。

持续放电时 SOC 变化，完整含 SOC 模型通常不是平衡点；研究较快控制动态时可在合理时间尺度分离下冻结 SOC。平衡正序三相量在同步 dq 坐标系可化为常值，便于建立 LTI 模型。负序在正序同步坐标系通常形成二倍基频振荡，不平衡时不能无条件假设 dq 状态恒定。

工作点可非平衡，平衡点不要求稳定。选定模型、状态、时间尺度后才有严格的平衡定义。

### 1.3 以同一基准定义增量

$$
x=x_0+\Delta x,\qquad u=u_0+\Delta u,\qquad y=y_0+\Delta y.
$$

母线从 1000 V 变到 990 V，电压增量为 −10 V。小信号取决于所选邻域、量纲和误差要求。扰动幅值与频率是两项独立的试验变量，基础模型及平均模型也各有适用频段。

## 2. Taylor 展开、偏导数与可微性

### 2.1 一元 Taylor 近似

$f(x)=x^2$，在 $x_0=2$：

$$
f(2+\Delta x)=4+4\Delta x+(\Delta x)^2.
$$

零阶项为 4，一阶项为 $4\Delta x$，二阶项为 $(\Delta x)^2$。若函数沿展开区间足够光滑，则有

$$
f(x_0+h)=f(x_0)+f'(x_0)h+\tfrac12 f''(x_0)h^2+R_2.
$$

一阶近似为 $\Delta y\approx f'(x_0)\Delta x$，导数即工作点处切线斜率。对于平方函数，绝对截断误差为 $h^2$；相对一阶项的误差为 $|h|/4$（$h\ne0$）。当 $h=0.001,0.01,0.1,0.5,1$，该相对误差分别为 0.025%、0.25%、2.5%、12.5%、25%。

### 2.2 偏导数与全微分

对于 $f(x_1,\ldots,x_n)$：

$$
df=\sum_j\frac{\partial f}{\partial x_j}dx_j.
$$

偏导数固定其他独立变量；全微分描述多个变量的联合一阶影响。对 $P=vi$，有 $P_v=i, P_i=v$，因而：

$$
\Delta P=i_0\Delta v+v_0\Delta i+\Delta v\Delta i.
$$

一阶模型保留前两项。在 $v_0=1000$ V、$i_0=100$ A、$\Delta v=10$ V、$\Delta i=1$ A 时，真实增量 2010 W，线性增量 2000 W，误差 10 W，约为真实增量的 0.498%。二阶乘积项不能仅凭绝对数值判断可忽略性，需考虑单位、尺度及所需精度。

### 2.3 多变量 Taylor 与 Hessian

对于标量函数 $f:\mathbb R^n\to\mathbb R$，在足够光滑的条件下：

$$
f(x_0+h)=f(x_0)+\nabla f(x_0)^Th+\tfrac12 h^TH_f(x_0)h+R_2.
$$

梯度为一阶偏导数组成的列向量，Hessian 为二阶偏导矩阵，$(H_f)_{ij}=\partial^2f/\partial x_i\partial x_j$。混合偏导连续时 Hessian 对称。二元形式的二阶项为 $\frac12 f_{xx}(\Delta x)^2+f_{xy}\Delta x\Delta y+\frac12f_{yy}(\Delta y)^2$。

对于 $P=vi$，梯度为 $[i,v]^T$，Hessian 为 $\begin{bmatrix}0&1\\1&0\end{bmatrix}$，二阶项正好等于 $\Delta v\Delta i$。

### 2.4 研究级可微性

Fréchet 可微性要求存在一个线性映射 $L$，满足：

$$
f(x_0+h)=f(x_0)+Lh+r(h),\qquad \lim_{\|h\|\to0}\frac{\|r(h)\|}{\|h\|}=0.
$$

即 $r(h)=o(\|h\|)$。$C^1$ 足以保证可微；仅仅各偏导存在并不足以保证可微。反例：$f(x,y)=xy/\sqrt{x^2+y^2}$（非原点），原点定义为零。原点两偏导为零，沿 $x=y=t$ 有 $f=|t|/\sqrt2$，余项与扰动范数的比为 $1/2$，所以零矩阵不是全方向一阶导数。

## 3. Jacobian 与增量状态空间

### 3.1 Jacobian 定义与物理意义

对于 $f:\mathbb R^n\to\mathbb R^m$：

$$
J_f=\left[\frac{\partial f_i}{\partial x_j}\right]_{m\times n}.
$$

行对应函数，列对应变量。状态 Jacobian 的元素 $A_{ij}=\partial\dot x_i/\partial x_j$ 表示某状态对另一个状态变化率的局部一阶作用；非对角元素是直接状态耦合，零元素并不排除间接或高阶耦合。

### 3.2 完整推导

设 $\dot x=f(x,u),y=g(x,u)$，在常值平衡点 $(x_0,u_0)$ 展开，$f(x_0,u_0)=0$，$y_0=g(x_0,u_0)$，且 $\dot x_0=0$。

$$
\Delta\dot x=f_x|_0\Delta x+f_u|_0\Delta u+r_f,
$$

$$
\Delta y=g_x|_0\Delta x+g_u|_0\Delta u+r_g.
$$

定义：

$$
A=f_x|_0,\ B=f_u|_0,\ C=g_x|_0,\ D=g_u|_0.
$$

舍弃高阶余项后，线性化模型本身为：

$$
\boxed{\Delta\dot x=A\Delta x+B\Delta u,\qquad\Delta y=C\Delta x+D\Delta u.}
$$

对于 n 个状态、m 个输入、p 个输出，A、B、C、D 尺寸分别是 $n\times n,n\times m,p\times n,p\times m$。A 是内部动态，B 是输入通道，C 是状态到输出映射，D 是输入直接到输出的通道（不经过 C）。线性化模型与原模型仍有高阶误差。

### 3.3 二阶非线性算例

$$
\dot x_1=-x_1+x_1x_2+u,\quad\dot x_2=-2x_2+x_1^2,\quad y=x_1x_2.
$$

在 $(x_{1,0},x_{2,0},u_0)=(1,0.5,0.5)$ 两状态变化率为零。求偏导并代入：

$$
A=\begin{bmatrix}-0.5&1\\2&-2\end{bmatrix},\quad B=\begin{bmatrix}1\\0\end{bmatrix},\quad C=\begin{bmatrix}0.5&1\end{bmatrix},\quad D=0.
$$

直接展开的精确增量为：

$$
\Delta\dot x_1=-0.5\Delta x_1+\Delta x_2+\Delta u+\Delta x_1\Delta x_2,
$$

$$
\Delta\dot x_2=2\Delta x_1-2\Delta x_2+(\Delta x_1)^2,
$$

$$
\Delta y=0.5\Delta x_1+\Delta x_2+\Delta x_1\Delta x_2.
$$

去掉二阶项即可交叉验证 Jacobian。

## 4. 模态、传递函数与稳定性范围

### 4.1 从 A 到内部模态

零输入时 $\Delta x(t)=e^{At}\Delta x(0)$，$e^{At}=\sum_{k=0}^{\infty}A^kt^k/k!$。可对角化时 $A=V\Lambda V^{-1}$，$e^{At}=Ve^{\Lambda t}V^{-1}$。模态 $e^{\lambda t}$ 的实部控制增长/衰减，虚部决定振荡角频率。上一算例特征方程 $\lambda^2+2.5\lambda-1=0$，特征值 $(-5\pm\sqrt{41})/4\approx0.3508,-2.8508$，该平衡点不稳定。

### 4.2 Lyapunov 间接法

对于光滑非线性系统 $\dot z=Az+r(z)$，$r(z)=o(\|z\|)$：所有特征值实部严格为负则平衡点局部指数稳定；存在正实部则不稳定；若无正实部而有零实部，一阶模型通常不能判定原非线性系统稳定性。

反例：$\dot x=-x^3$ 与 $\dot x=x^3$ 在原点的 Jacobian 均为 0。取 $V=x^2/2$，前者 $\dot V=-x^4$，原点全局渐近稳定但非局部指数稳定；后者状态远离原点，不稳定。正初值 $a$ 的解析解分别为 $a/\sqrt{1+2a^2t}$、$a/\sqrt{1-2a^2t}$，后者仅在分母正的时间范围内成立。

### 4.3 Lyapunov 方程证明局部指数稳定

若 A 为 Hurwitz 矩阵，对任意对称正定 Q 存在唯一对称正定 P 满足 $A^TP+PA=-Q$。取 $V=z^TPz$：

$$
\dot V=-z^TQz+2z^TPr(z)\le -\lambda_{\min}(Q)\|z\|^2+2\|P\|\|z\|\|r(z)\|.
$$

在足够小的邻域中 $\|r(z)\|\le\epsilon\|z\|$，选择 $\epsilon<\lambda_{\min}(Q)/(2\|P\|)$，则 $\dot V\le-c\|z\|^2$。结合正定二次型上下界及适当不变子水平集可证局部指数稳定。P、Q 此处为矩阵，不是功率。

对于局部证书，可从足够小的二次型子水平集出发，保证轨迹留在已验证的邻域内。更大范围的恢复需要另作吸引域或非线性暂态分析。[MIT Lyapunov 讲义](https://underactuated.csail.mit.edu/lyapunov.html)

### 4.4 输入输出通道与端口导纳

零初始扰动 Laplace 变换：$(sI-A)\Delta X=B\Delta U$。输出代入得到：

$$
G(s)=C(sI-A)^{-1}B+D.
$$

具体输入输出通道可能看不到内部模态，例如该模态对所选输入不可控、对所选输出不可观，或在传递函数中发生相消。对于变流器，可将端口电压和电流增量选作输入与输出，将此式用于 dq 导纳。[端口导纳提取](../../ibr-grid-integration/frequency-domain-stability-and-impedance-interfaces.md#44-由工作点模型提取端口导纳)

## 5. 近似误差与工作点变化

### 5.1 不存在普适扰动百分比阈值

有效范围依赖工作点、局部曲率、尺度、扰动方向、频率、持续时间、输出通道和容许误差。线性函数无 Taylor 截断误差；倒数函数靠近奇点时小绝对扰动仍可引发显著误差。

### 5.2 Hessian 误差界

若沿线段的 Hessian 算子范数有上界 M：

$$
R_1=\int_0^1(1-t)h^TH_f(x_0+th)h\,dt,\qquad |R_1|\le\tfrac M2\|h\|^2.
$$

给定绝对误差 $\epsilon$，$\|h\|\le\sqrt{2\epsilon/M}$ 是充分条件（M>0，且位于上界有效邻域）。向量函数可用二阶导数双线性算子范数推广。若一阶灵敏度为零，例如 $x^2$ 在原点，绝对误差趋零但相对真实增量误差可始终为 100%。

### 5.3 尺度归一化

设 $\Delta x=Sz$，S 为可逆尺度矩阵，则 $A_z=S^{-1}AS$，特征值不变，但矩阵范数、奇异值、数值条件可能变化。不同量纲状态不能机械用未经尺度处理的范数比较大小。

### 5.4 失效场景

大故障、电流限幅、积分饱和、闭锁/重启、PLL 大角度失锁、CCM/DCM 切换、磁饱和、周期不平衡、临界模态、工作点大幅迁移，都可能使原小信号模型不足。弱电网本身不意味着线性化失效。

饱和函数 $\mathrm{sat}(x)$ 在 [-1,1] 限幅：内部导数 1，外部导数 0，边界左右导数不同。$x_0=0.99$ 加 0.02 跨越边界，即使扰动看似很小也使局部导数模型失效。可研究分段线性、广义 Jacobian、混杂系统、非光滑动力学。

### 5.5 动态误差传播

固定标称输入且两模型按同一初值出发。若 $\dot z=Az+r(z)$、$\dot z_L=Az_L$ 且初值相同：

$$
e(t)=z(t)-z_L(t)=\int_0^t e^{A(t-\tau)}r(z(\tau))\,d\tau.
$$

因此瞬时余项小不意味着长期响应误差一定小；临界模态、非正规暂态放大与不稳定动态均可能放大误差。

### 5.6 非平衡工作点与轨迹线性化

固定非平衡工作点不能消去 $f(x_0,u_0)$：

$$
\Delta\dot x\approx f(x_0,u_0)+A\Delta x+B\Delta u.
$$

若标称轨迹 $\bar x(t),\bar u(t)$ 满足原方程，则零阶轨迹项抵消：

$$
\Delta\dot x=A(t)\Delta x+B(t)\Delta u,
$$

其中 Jacobian 沿轨迹求值。LTV 每一时刻的 A(t) 为 Hurwitz 不普遍保证时变系统稳定。

有持续放电的全状态模型可沿 SOC 变化的标称轨迹线性化。快速控制研究也可在时间尺度分离成立时冻结 SOC，求所保留快状态的平衡点。

若变分系统的系数以 $T$ 为周期，可以检查单周期状态转移矩阵的 Floquet 乘子。全部乘子模严格小于 1 时零扰动指数稳定，任一乘子模大于 1 时不稳定。自治周期轨道通常还有与相位平移对应的单位乘子，需另行考察横向稳定性。[周期线性化与 Floquet 判据](../../ibr-grid-integration/negative-sequence-control-and-unbalanced-response.md#44-floquet-单周期传播矩阵)

### 5.7 线性化有效邻域与吸引域

线性化有效邻域涉及近似误差。吸引域则由哪些初始状态最终收敛至目标平衡点定义。以 $\dot x=x-x^3$ 为例，$x=1$ 局部渐近稳定，初值 $x(0)=-0.1$ 却收敛至 $-1$。故障清除后的恢复应从清除状态出发，按实际约束和切换条件检查非线性轨迹。

## 6. 相关笔记与章节索引

### 6.1 方程、模态与网络约束

- [状态空间、特征值与自然模态](state-space-eigenvalues-and-modes.md)
- [闭环增广、非正规暂态与 DAE](state-space-feedback-and-small-signal-stability.md#3-运行点jacobian-与参数灵敏度)
- [Laplace 变换与传递函数](../mathematics/laplace-transform-and-transfer-functions.md)
- [从增量模型得到 dq 导纳](../../ibr-grid-integration/frequency-domain-stability-and-impedance-interfaces.md#44-由工作点模型提取端口导纳)

### 6.2 工程算例与验证

- [恒功率负载与 Boost 平均模型](../../power-electronics/dc-converter-and-cpl-linearization.md)
- [线性模型的时域与频域验证](../../verification-validation/small-signal-model-validation.md)
- [W50 学习记录与开放自测](../../weekly/2026/2026-week-50.md)
