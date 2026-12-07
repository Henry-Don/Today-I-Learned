# 恒功率负载与 Boost 变流器的工作点线性化

两个例子分别说明负的局部电流斜率如何进入母线动态，以及占空比如何同时影响电感储能和输出供电。参数为教学假设，数值来自平均模型的解析计算。

## 1. 恒功率负载与母线平衡

### 1.1 静态电阻和增量电阻

定义正的 $P_0$ 为负载从直流侧吸收的功率，且 $v_0>0$。电流为 $i=P_0/v$，在固定功率下有

$$
\Delta i\approx-\frac{P_0}{v_0^2}\Delta v,\qquad r_{\rm inc}=\left(\frac{di}{dv}\right)^{-1}_{v_0}=-\frac{v_0^2}{P_0}.
$$

在 100 kW、1000 V 时，标称电流为 100 A，静态比值 $v_0/i_0=10$ Ω，增量电阻为 −10 Ω。电压降低 10 V 时，一阶预测电流增加 1 A，精确增量约 1.0101 A。负斜率描述端口对小扰动的响应，标称功率仍由负载吸收。

### 1.2 从电容电流求两个平衡分支

理想电源 $V_s$ 经 $R_s$ 向并联母线电容 $C$ 和恒功率负载供电。由 KCL 得

$$
C\dot v=\frac{V_s-v}{R_s}-\frac{P_0}{v},\qquad
v_0^2-V_s v_0+R_sP_0=0.
$$

当 $V_s=1000$ V、$R_s=1$ Ω、$P_0=160$ kW 时，两个正平衡电压为 800 V 与 200 V。以电压为状态，

$$
A=\frac{1}{C}\left(-\frac1{R_s}+\frac{P_0}{v_0^2}\right).
$$

两点分别得到 $-0.75/C$ 和 $3/C$，因此在 $C>0$ 时，上支局部指数稳定，下支不稳定。源侧恢复斜率与负载增量斜率共同决定结果。恒功率近似只在该负载控制能维持功率的频段和运行区间内使用，限流或切换后需核对原模型。

## 2. Boost 平均模型与占空比通道

### 2.1 连续导通平均方程与数值算例

假设理想元件、CCM、电阻负载、开关周期平均模型有效。状态 $x=[i_L,v_C]^T$，输入 $u=[d,v_{in}]^T$，输出 $y=v_C$。

$$
L\dot i_L=v_{in}-(1-d)v_C,\qquad C\dot v_C=(1-d)i_L-v_C/R.
$$

平衡时 $V_0=V_{in}/(1-D_0)$，$I_0=V_0/[R(1-D_0)]$。在该点分别对状态和输入求偏导。

$$
A=\begin{bmatrix}0&-(1-D_0)/L\\(1-D_0)/C&-1/(RC)\end{bmatrix},\quad B=\begin{bmatrix}V_0/L&1/L\\-I_0/C&0\end{bmatrix}.
$$

$$
C_y=[0,1],\qquad D_y=[0,0].
$$

取 200 V、$D_0=0.5$、40 Ω、2 mH、1 mF。工作点 $V_0=400$ V、$I_0=20$ A、功率 4 kW。

$$
A=\begin{bmatrix}0&-250\\500&-25\end{bmatrix},\quad B=\begin{bmatrix}200000&500\\-20000&0\end{bmatrix}.
$$

将输入电压扰动置零，得到占空比到输出的传递函数。

$$
G_{vd}(s)=\frac{10^8-20000s}{s^2+25s+125000}.
$$

极点约为 $-12.5\pm j353.3$，右半平面零点为 5000 rad/s（795.8 Hz）。

### 2.2 右半平面零点从哪里来

设 $k=1-D_0$。在输入电压增量为零、零初始扰动时，由状态空间方程消去电感电流可得

$$
G_{vd}(s)=\frac{k V_0/(LC)-(I_0/C)s}{s^2+s/(RC)+k^2/(LC)},\qquad
\omega_z=\frac{kV_0}{LI_0}=\frac{Rk^2}{L}.
$$

阶跃增大占空比后，电感电流与电容电压不能瞬变，故初始 $\Delta\dot v_C=-I_0\Delta d/C$。在同一模型的新平衡点，$V_0=V_{\rm in}/(1-D_0)$ 随占空比增加。输出由此先降后升，与稳定极点同时存在。该零点限制电压环可用带宽。[TI 连续导通 Boost 应用说明](https://www.ti.com/document-viewer/lit/html/SLVAFJ5)

## 3. 相关笔记与章节索引

### 3.1 直流端口和环路模型

- [Jacobian 与增量状态空间](../foundations/control/nonlinear-small-signal-linearization.md#3-jacobian-与增量状态空间)
- [电池、双向 DC/DC 与母线能量](../bess/battery-rc-dcdc-and-dc-link-energy.md)
- [极点、零点、带宽与稳态误差](../foundations/control/poles-zeros-bandwidth-and-steady-state-error.md)
- [小信号模型验证](../verification-validation/small-signal-model-validation.md)
