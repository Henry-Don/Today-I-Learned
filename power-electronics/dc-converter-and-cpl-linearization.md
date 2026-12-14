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

### 2.3 从 Boost 的导通和关断得到平均方程

以电池 400 V 升压到 VSC 的 800 V 直流母线为例。带独立 DC/DC 的架构沿着电池、DC/DC、直流母线、VSC 和电网传递功率。此处用理想单向 Boost 说明放电升压，双向功率传输还需相应拓扑与控制。采用电感被动符号约定，电流从电池流向输出，并保持连续导通。

| 开关状态 | 电感电压 | 电感电流和能量 |
| --- | --- | --- |
| ON | $v_L=V_{in}=400$ V | 电流增大，电池向电感储能，输出电容暂时给负载供电 |
| OFF | $v_L=V_{in}-v_C=-400$ V | 电流下降但保持正值，电池与电感经二极管向输出侧送能 |

电感电流连续，电压的符号决定其变化方向。关断后磁场储能 $Li_L^2/2$ 释放，配合电池向较高电压的输出供能。

取 $f_s=10$ kHz，则 $T_s=100\,\mu{\rm s}$。当 $d=0.5$ 时，两个区间各 50 微秒。在理想稳态下，电流一周期先升后降。可以用 $\bar i_L(t)=T_s^{-1}\int_t^{t+T_s}i_L(\tau)\,d\tau$ 描述该周期的平均值。若周期内慢状态变化较小、拓扑和导通模式保持一致，可用占空比为两个区间加权。

$$
\begin{aligned}
L\dot{\bar i}_L &\approx d\,v_{in}+(1-d)(v_{in}-\bar v_C)
                  =v_{in}-(1-d)\bar v_C,\\
C\dot{\bar v}_C &\approx d\left(-\frac{\bar v_C}{R}\right)
                 +(1-d)\left(\bar i_L-\frac{\bar v_C}{R}\right)
                  =(1-d)\bar i_L-\frac{\bar v_C}{R}.
\end{aligned}
$$

第一式加权的是电感电压，第二式加权的是电容电流。平均模型仍保留 $d\bar v_C$ 与 $d\bar i_L$ 的乘积，可描述平均量在不同占空比下的非线性动态。

### 2.4 先对开关周期平均，再对运行点取增量

| 模型 | 描述的变化 | 需要核对的条件 |
| --- | --- | --- |
| 详细开关模型 | 开关事件和周期内纹波 | 器件模型、拓扑和求解步长 |
| 开关平均模型 | 每周期平均电流、电压及控制动态 | 研究频段、周期内状态变化和导通模式 |
| 工作点小信号模型 | 平衡点周围的一阶增量 | 局部可微性、模式和扰动范围 |

在选定平衡点上，对平均模型作精确代数增量展开。为简洁省略平均量横线。

$$
\begin{aligned}
L\Delta\dot i_L&=\Delta v_{in}-(1-D_0)\Delta v_C+V_0\Delta d+\Delta d\,\Delta v_C,\\
C\Delta\dot v_C&=(1-D_0)\Delta i_L-\frac{\Delta v_C}{R}-I_0\Delta d-\Delta d\,\Delta i_L.
\end{aligned}
$$

保留一阶项即得到 2.1 的 $A,B$。平均化利用开关周期与研究时间尺度的分离，线性化利用扰动幅值足够小。若问题涉及开关谐波、周期内峰值、快速开关或采样效应、CCM/DCM 切换，需重新核对模型层级。这组开关过程与公式为理论说明，实际开关仿真待运行。

## 3. 相关笔记与章节索引

### 3.1 直流端口和环路模型

- [Jacobian 与增量状态空间](../foundations/control/nonlinear-small-signal-linearization.md#3-jacobian-与增量状态空间)
- [电池、双向 DC/DC 与母线能量](../bess/battery-rc-dcdc-and-dc-link-energy.md)
- [极点、零点、带宽与稳态误差](../foundations/control/poles-zeros-bandwidth-and-steady-state-error.md)
- [小信号模型验证](../verification-validation/small-signal-model-validation.md)
