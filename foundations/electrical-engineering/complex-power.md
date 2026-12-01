# 复功率与 BESS PCS 的 P-Q 能力

## 1. 交流功率与正交分量

### 1.1 瞬时功率与平均有功功率

真实瞬时功率始终是实数：

$$
p(t)=v(t)i(t)
$$

设电压和电流分别为：

$$
v(t)=\sqrt{2}V\cos\omega t
$$

$$
i(t)=\sqrt{2}I\cos(\omega t-\phi)
$$

其中 $V$ 和 $I$ 为 RMS 值，$\phi$ 是电压超前电流的角度。利用积化和差公式：

$$
2\cos A\cos B=\cos(A-B)+\cos(A+B)
$$

可以得到：

$$
p(t)=VI\cos\phi+VI\cos(2\omega t-\phi)
$$

第二项在一个基波周期内的平均值为零，因此平均有功功率为：

$$
P=VI\cos\phi
$$

有功功率表示一个周期内的净能量传递，单位为 W。

### 1.2 无功功率与正交电流

无功功率定义为：

$$
Q=VI\sin\phi
$$

它描述电源与电感、电容储能场之间的周期性能量交换，单位为 var。

若把电压相量选作实轴参考：

$$
\underline{V}=V\angle0^\circ
$$

对于滞后电流：

$$
\underline{I}
=I\angle(-\phi)
=I\cos\phi-jI\sin\phi
$$

电流可以分解成沿电压方向与垂直于电压方向的两部分：

$$
I_{\parallel}=I\cos\phi
$$

$$
I_{\perp}=I\sin\phi
$$

于是：

$$
P=VI_{\parallel}
$$

$$
Q=VI_{\perp}
$$

这给出一个重要直觉：有功与同相电流有关，无功与正交电流有关。但这种直接对应只在电压已经对齐参考轴时成立。旋转参考坐标后，电流的实部和虚部会变化，而物理功率不应变化。

## 2. 复功率定义、共轭与计算

### 2.1 为什么复功率使用共轭

采用 RMS 相量时，定义复功率：

$$
\underline{S}=\underline{V}\underline{I}^{*}=P+jQ
$$

设：

$$
\underline{V}=V\angle\theta_V
$$

$$
\underline{I}=I\angle\theta_I
$$

因为：

$$
\underline{I}^{*}=I\angle(-\theta_I)
$$

所以：

$$
\underline{S}
=VI\angle(\theta_V-\theta_I)
$$

令 $\phi=\theta_V-\theta_I$，则：

$$
\underline{S}
=VI(\cos\phi+j\sin\phi)
$$

因此自然得到：

$$
P=VI\cos\phi
$$

$$
Q=VI\sin\phi
$$

取电流共轭的作用，是让相量乘法得到有物理意义的电压与电流相位差，而不是两个绝对相位之和。

### 2.2 复功率为什么与公共参考相位无关

若整个参考系旋转 $\alpha$：

$$
\theta_V\longrightarrow\theta_V+\alpha
$$

$$
\theta_I\longrightarrow\theta_I+\alpha
$$

则相位差保持不变：

$$
(\theta_V+\alpha)-(\theta_I+\alpha)
=\theta_V-\theta_I
$$

因此，$\underline{V}\underline{I}^{*}$ 不随公共参考系旋转而变化。复功率依赖电压与电流之间的相对关系，而不是坐标系的任意选择。

这个不变性也说明其他乘法为何不作为标准复功率：

- $\underline V\underline I$ 的相角是 $\theta_V+\theta_I$，公共参考旋转 $\alpha$ 后会额外增加 $2\alpha$；
- $\underline V^*\underline I^*$ 的相角是 $-(\theta_V+\theta_I)$，同样依赖人为选取的绝对参考角；
- $\underline V^*\underline I=(\underline V\underline I^*)^*=P-jQ$，仍包含相同功率信息，但在常见被动符号约定下把无功项的符号反了过来。

因此，标准定义：

$$
\boxed{
\underline S=\underline V\underline I^*=P+jQ
}
$$

既提取正确的相位差，也与常用的 $P/Q$ 符号约定一致。

这里的复功率是电路层面的功率记账方式，不表示空间中还存在一股“虚数能流”。更底层的电磁场能流由 Poynting vector 描述：

$$
\mathbf S_{\mathrm{Poynting}}
=
\mathbf E\times\mathbf H
$$

两者相关，但属于不同描述层级。

### 2.3 直角坐标形式

设：

$$
\underline{V}=V_r+jV_i
$$

$$
\underline{I}=I_r+jI_i
$$

展开复功率：

$$
\underline{S}
=(V_r+jV_i)(I_r-jI_i)
$$

得到：

$$
P=V_rI_r+V_iI_i
$$

$$
Q=V_iI_r-V_rI_i
$$

这说明有功不是“实部电压乘实部电流”，无功也不是“虚部乘虚部”；它们取决于两个二维相量之间的相对关系。

当电压对齐实轴，即 $\underline{V}=V+j0$ 时，上式简化为：

$$
P=VI_r
$$

$$
Q=-VI_i
$$

在被动符号约定下，感性负载的电流滞后，因此 $I_i<0$ 且 $Q>0$。

### 2.4 复功率的直角坐标算例

若：

$$
\underline{V}=230+j0\ \mathrm{V}
$$

$$
\underline{I}
=10\angle(-30^\circ)
=8.66-j5\ \mathrm{A}
$$

则：

$$
P=230\times8.66\approx1992\ \mathrm{W}
$$

$$
Q=-230\times(-5)=1150\ \mathrm{var}
$$

复功率约为：

$$
\underline{S}=1992+j1150\ \mathrm{VA}
$$

## 3. 视在功率、PCS 能力与 dq 控制

### 3.1 有功、无功与视在功率

复功率的幅值称为视在功率：

$$
|\underline{S}|
=VI
=\sqrt{P^2+Q^2}
$$

三者的工程含义为：

- $P$：净能量传递速率，单位 W
- $Q$：周期性储能交换的度量，单位 var
- $|\underline{S}|$：设备同时承受电压和电流的容量尺度，单位 VA

在正弦稳态下，功率因数为：

$$
\mathrm{pf}
=\frac{P}{|\underline{S}|}
=\cos\phi
$$

当波形包含明显谐波时，还需要区分位移功率因数与总功率因数。

### 3.2 BESS PCS 的 P-Q 能力

PCS 不仅决定电池充放电的 MW，也可以通过调节交流电流的幅值和相位提供或吸收无功，参与电压支撑。

在忽略过载、直流侧、交流电压、热限制和厂商控制约束的理想圆形能力边界下：

$$
P^2+Q^2\le S_{\max}^2
$$

若 PCS 额定视在功率为 $100\ \mathrm{MVA}$，当前有功为 $80\ \mathrm{MW}$，则几何上限对应的剩余无功能力为：

$$
|Q|_{\max}
=\sqrt{100^2-80^2}
=60\ \mathrm{MVAr}
$$

实际能力曲线还可能受以下因素限制：

- 变流器最大电流与结温
- 直流母线电压与电池充放电功率
- 并网点电压及滤波器压降
- 调制比、控制策略和保护定值
- 厂商规定的持续与短时运行包络

所以 $P^2+Q^2\le S_{\max}^2$ 是理解容量占用关系的起点，不是完整的 PCS 工程能力模型。

### 3.3 通向 dq 控制

当同步旋转坐标系的 d 轴与电网电压矢量对齐时，电压的 q 轴分量为零。有功和无功通常可以分别主要由 $i_d$ 和 $i_q$ 控制：

$$
P\propto i_d
$$

$$
Q\propto i_q
$$

具体比例与正负号取决于 Clarke/Park 变换、功率方向和 q 轴方向等约定，不能脱离模型直接套用。这种坐标对齐正是“同相电流负责有功、正交电流负责无功”在三相变流器控制中的延伸。

### 3.4 11 kV 并网电流与 PCS 能力圆

对平衡正序基波，用等效相电压和线电流 RMS 相量，三相总复功率为 $3\underline V_{\mathrm{ph}}\underline I_L^*$。本算例在 PCC 取电流从 BESS 流向电网为正，并用相同电流方向计算注入 $P+jQ$。由第 1 节的单相平均功率及 $V_{\mathrm{ph}}=V_{LL}/\sqrt3$ 可得

$$
P=\sqrt3 V_{LL}I_L\cos\phi,\qquad
Q=\sqrt3 V_{LL}I_L\sin\phi,\qquad
I_L=\frac{\sqrt{P^2+Q^2}}{\sqrt3 V_{LL}}.
$$

$\phi$ 表示相电压与该线电流的相位差。上式中的 $V_{LL}$ 为线电压**幅值**。相量相减得到的线电压本身还带有角度偏移。若基波不平衡，按一致参考、电流方向和 RMS 相量逐相求和 $\sum_{\ell\in\{a,b,c\}}\underline V_\ell\underline I_\ell^*$。涉及谐波时应另外说明基波复功率、总有功和功率因数的定义。

取 $V_{LL}=11\ \mathrm{kV}$，得到两种注入工况。

| 有功（MW） | 无功（MVAr） | 视在功率（MVA） | 线电流 RMS（A） | 功率因数 |
| --- | --- | --- | --- | --- |
| 1 | 0 | 1 | 52.4864 | 1 |
| 1 | +0.5 | 1.11803 | 58.6816 | 0.894427 |

假设 PCS 在该电压侧的等效额定容量为 $1.25\ \mathrm{MVA}$，对应约 65.61 A 线电流。理想能力圆下，在 1 MW 时正负无功的幅值上限为 $\sqrt{1.25^2-1^2}=0.75\ \mathrm{MVAr}$。实际可用范围还取决于第 3.2 节所列条件。

### 3.5 幅值不变 dq 与标幺电流参考

使用幅值不变的 Clarke/Park 变换，Park 采用 $R(-\theta)$，保留上述注入电流方向。平衡正序下，dq 电压、电流分量对应相量的峰值尺度。三相复功率可写作 $\frac32(v_d+jv_q)(i_d-ji_q)$。其中 $\frac32$ 来自三相求和的 3，以及电压、电流各由 RMS 放大 $\sqrt2$ 所带来的分母 2。

$$
P=\frac32(v_di_d+v_qi_q),\qquad
Q=\frac32(v_qi_d-v_di_q).
$$

令 $V_{dq,B}=\sqrt2 V_{\mathrm{ph},B}$、$I_{dq,B}=\sqrt2 I_B$，则 $S_B=\frac32 V_{dq,B}I_{dq,B}$。两轴用同一组峰值基准归一化后，功率式化为

$$
P_{\mathrm{pu}}=v_{d,\mathrm{pu}}i_{d,\mathrm{pu}}+v_{q,\mathrm{pu}}i_{q,\mathrm{pu}},\qquad
Q_{\mathrm{pu}}=v_{q,\mathrm{pu}}i_{d,\mathrm{pu}}-v_{d,\mathrm{pu}}i_{q,\mathrm{pu}}.
$$

d 轴对齐 PCC 正序电压且 $v_{d,\mathrm{pu}}=1$ 时，$P_{\mathrm{pu}}=i_{d,\mathrm{pu}}$、$Q_{\mathrm{pu}}=-i_{q,\mathrm{pu}}$。在 1 MVA、11 kV 基准上，1 MW 与 0.5 MVAr 对应 $i_{d,\mathrm{pu}}^*=1$、$i_{q,\mathrm{pu}}^*=-0.5$。峰值基准约 74.23 A，所以实际 dq 电流参考约为 74.23 A、$-37.11$ A。向量模为 1.11803 pu，乘线电流 RMS 基准得 58.68 A，与三相相量计算一致。

若改变 q 轴约定，应随之调整 Q 的符号。弱电网中 PCC 电压幅值和 PLL 角度会受到实际注入电流影响，因此固定 dq 参考仍需要结合网侧阻抗和电压动态分析。

## 4. 常见误区与关联学习

### 4.1 常见误区

1. **相量虚部是另一股真实电流。** 真实瞬时电流为实数；虚部是参考坐标中的正交分量。
2. **电流实部永远是有功电流，虚部永远是无功电流。** 只有在电压对齐实轴等特定参考系中才能直接对应。
3. **有功等于实部乘实部，无功等于虚部乘虚部。** 一般式应使用 $P=V_rI_r+V_iI_i$ 和 $Q=V_iI_r-V_rI_i$。
4. **不带共轭的乘积就能表示复功率。** $\underline{V}\underline{I}^{*}$ 才能得到参考无关的电压与电流相位差。
5. **$\underline V^*\underline I$ 完全没有物理信息。** 它等于 $P-jQ$，只是与标准约定相比反转了无功符号。
6. **复功率的虚部是一股独立的虚数能流。** 复功率是电路层面的表示，电磁场能流应使用 Poynting vector 描述。
7. **额定 MVA 减去 MW 就是剩余 MVAr。** 理想能力边界按平方关系计算，实际 PCS 还受多重运行限制。

### 4.2 相关笔记

- [三角函数与复数](../mathematics/trigonometry-and-complex-numbers.md)
- [正弦稳态与相量](sinusoidal-steady-state-and-phasors.md)
- [BESS](../../bess/README.md)
- [IBR and Grid Integration](../../ibr-grid-integration/README.md)
- [BESS 功率、可用能量与放电时长](../../bess/power-energy-duration-and-soc.md)
- [三相标幺基准、阻抗换算与变压器](../../power-systems/three-phase-per-unit-and-transformer-bases.md)
- [Clarke 与 Park 的幅值不变归一化](clarke-and-park-transformations.md#46-幅值不变归一化)
- [不平衡下的各序复功率、二倍频交叉项与母线纹波](../../power-electronics/unbalanced-power-and-dc-link-ripple.md)
