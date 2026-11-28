# 项目一：并网功率级、调制电压与 LCL 参数核算

本篇以阶段 1 的实际参数核对电压、电流、滤波和电网等效。数值是模型设定与注明假设的手算，不作为硬件选型结论。

## 1. 开环功率级与平均值 VSC

### 1.1 调制信号与供能端口

```text
Mod_A/B/C → Mux → Modulation_PS → VSC.ModWave

20 kV 理想直流源 ⇄ 平均值 VSC ⇄ LCL ⇄ PCC 测量 ⇄ 11 kV 电网
```

三条相差 120° 的正弦调制信号规定希望生成的交流电压形状。能量通过 VSC 的直流 `+ / −` 与交流 `~` 端口交换。平均值 VSC 保留平均电压、电流与功率关系，省略逐次开关通断。

阶段 1 已与等效电网连接，VSC 与外网的电压差和网络阻抗决定电流。它没有 PLL、电流闭环或本地负载；电网作为外部功率交换端。若只关心滤波器受正弦电压激励的响应，可以另建电压源模型；研究 AC/DC 能量转换则需保留两侧功率端口。

### 1.2 额定值、激励和停止时间

| 参数 | 阶段 1 设定 | 含义 |
| --- | --- | --- |
| `P_rated_W` | 1 MW | 工程额定规模，未形成开环功率跟踪目标。 |
| `V_grid_LL_rms_V` | 11 kV | 平衡三相线电压 RMS。 |
| `f_grid_Hz` | 50 Hz | 电网基频。 |
| `Vdc_test_V` | 20 kV | 临时理想直流电源。 |
| `modulation_index` | 0.85 | 固定正弦调制幅值。 |
| `simulation_stop_time_s` | 0.20 s | 10 个工频周波的仿真终点。 |

直接并中压与 20 kV 直流属于本模型架构。低压 PCS 加升压变压器时，电压基准与设备参数需要重新确定。

## 2. 电压口径与调制关系

### 2.1 从 11 kV 到相电压和峰值

平衡正弦三相条件下，

$$
V_{\mathrm{ph,rms}}=\frac{V_{LL,\mathrm{rms}}}{\sqrt3},\qquad
V_{\mathrm{ph,pk}}=\sqrt2V_{\mathrm{ph,rms}}.
$$

11 kV 线电压 RMS 对应约 6.35 kV 相电压 RMS、8.98 kV 相电压峰值和 15.56 kV 线电压峰值。PCC 日志记录线电压瞬时值，Scope 中约 15.56 kV 的峰值与 11 kV 标称值采用不同口径。

### 2.2 从调制比求 VSC 电压

本模型采用

$$
v_a(t)=\frac{V_{dc}}2m\sin(\omega t).
$$

先得到相电压峰值 $mV_{dc}/2$，再除以 $\sqrt2$ 并乘 $\sqrt3$，有

$$
V_{LL,\mathrm{rms}}=\frac{\sqrt3}{2\sqrt2}mV_{dc}
\approx0.6124mV_{dc}.
$$

代入 $m=0.85$、$V_{dc}=20$ kV，得到 VSC 端线电压约 10.41 kV、相峰值 8.50 kV、相 RMS 6.01 kV。忽略阻抗压降，要合成 11 kV 需要 $m\approx0.898$。动态运行还需要电压调节余量。

### 2.3 从额定功率求电流量级

平衡三相、采用线电压与线电流 RMS 时，

$$
P=3V_{\mathrm{ph,rms}}I_{\mathrm{rms}}\cos\varphi
=\sqrt3V_{LL,\mathrm{rms}}I_{\mathrm{rms}}\cos\varphi.
$$

1 MW、11 kV、功率因数 1 对应约 52.49 A RMS。这个数用于检查量级，固定调制不会自动把电流维持在额定值。

## 3. LCL 元件与谐振量级

### 3.1 相同方块里的不同结构

三块都使用三相 `RLC (Three-Phase)` 通用模块，应查看 `Component structure`。

| 模块 | 结构 | 每相参数 |
| --- | --- | --- |
| `LCL_Conv_Series` | 变流器侧串联 RL | $L_1=2$ mH，$R_1=0.10\ \Omega$。 |
| `LCL_Shunt` | 中点到接地中性点的串联 RC 分流支路 | $C_f=10\ \mu\mathrm F$，$R_d=2\ \Omega$。 |
| `LCL_Grid_Series` | 电网侧串联 RL | $L_2=1$ mH，$R_2=0.05\ \Omega$。 |

电感限制电流变化，电容提供高频分流路径，串联阻尼电阻消耗振荡能量。两侧电感可以不同；当前工程未保留每个仿真取值的完整硬件选型过程。

在 52.49 A、50 Hz 下，只计两只串联电感并忽略电容分流，压降量级为

$$
\omega(L_1+L_2)I\approx49.5\ \mathrm{V/相},
$$

约占额定相电压的 0.78%。该估计用于基频检查。

### 3.2 将电网电感计入谐振估算

忽略电阻、采用简化单相等效时，

$$
f_r\approx\frac1{2\pi}
\sqrt{\frac{L_1+L_2+L_g}{L_1(L_2+L_g)C_f}}.
$$

不计电网电感时约为 1.95 kHz；计入本模型短路容量推得的 $L_g\approx7.69$ mH 时约为 1.25 kHz。两者对应不同网络假设。

平均值 VSC 仍保留 LCL 动态。磁场与电场之间的能量交换可能引起振铃、电流峰和功率波动，稳定性还受阻尼、闭环控制、采样延迟和电网阻抗影响。阶段 3 DC/DC 的 2 kHz 开关频率属于另一功率级，不能直接作为阶段 1 平均 VSC 的 PWM 频率使用。

## 4. 电容无功与阻尼损耗

### 4.1 10 μF 在 11 kV 下的量级

假设电容中点电压接近额定 11 kV，忽略阻尼电阻对支路电流幅值的影响：

$$
X_C=\frac1{\omega C_f}\approx318.3\ \Omega,\qquad
I_C\approx\frac{11000/\sqrt3}{X_C}\approx20\ \mathrm A.
$$

三相容性无功的幅值为

$$
|Q_C|\approx3\omega C_fV_{\mathrm{ph,rms}}^2
=\omega C_fV_{LL,\mathrm{rms}}^2
\approx380\ \mathrm{kvar}.
$$

理想电容每周期的平均有功为零，但支路电流占用容量。阻尼电阻会产生实际损耗，粗估 $3I_C^2R_d\approx2.4$ kW。380 kvar 与 380 kW 的物理含义不同。

### 4.2 电容值为何不能跨项目照搬

若教学假设电容无功预算为额定视在容量的 5%，可初估

$$
C_f\approx\frac{|Q_C|}{\omega V_{LL,\mathrm{rms}}^2}.
$$

1 MVA / 11 kV / 50 Hz 得约 1.32 μF/相；100 kVA / 400 V / 50 Hz 得约 99.5 μF/相。预算比例是算例假设。实际设计还要检查谐振、损耗、额定电压、纹波和控制要求。

## 5. 电网等效与参数核对

### 5.1 从短路容量和 X/R 得到 R 与 L

`Grid_11kV` 使用 $S_{sc}=50$ MVA、$X/R=15$，在 11 kV 线电压下有

$$
|Z_g|=\frac{V_{LL}^2}{S_{sc}}=2.42\ \Omega,\qquad
R_g=\frac{|Z_g|}{\sqrt{1+15^2}},\quad X_g=15R_g.
$$

得到 $R_g\approx0.161\ \Omega$、$X_g\approx2.415\ \Omega$、$L_g=X_g/(2\pi f)\approx7.69$ mH。按 1 MVA 作为示例容量分母，短路容量比为 50。

$L_2$ 是自有滤波电感，$L_g$ 是从 PCC 向外看见的电网等效电感。简化谐振分析中可将它们视作同侧串联，建模边界仍需保留。脚本内未被模块引用的 `R_grid_Ohm`、`L_grid_H` 不能代替这组实际等效值。

### 5.2 对照模型时优先检查什么

先查模块参数和单位，再查电压口径、当前调制方式、PCC 测量方向及稳态窗口。若仿真与手算不同，先比较两者包含的电容分流、电网阻抗、控制和损耗，避免仅凭一个额定值判断结果正确与否。

## 6. 相关笔记与章节索引

### 6.1 项目接口

- [项目一模型地图与拆解路线](../bess/project01-model-map-and-learning-route.md)
- [参数脚本的实际引用](../tools/project01-simulink-parameters-and-signals.md#2-参数脚本怎样作用于模型)
- [从 P/Q 到 dq 电流与调制](../ibr-grid-integration/project01-gfl-control-implementation.md#4-从功率目标到调制指令)

### 6.2 基础知识接口

- [正弦稳态与相量](../foundations/electrical-engineering/sinusoidal-steady-state-and-phasors.md)
- [LCL 谐振、模态形状与能量稳定性](lcl-resonance-modal-stability.md)
- [PCC 戴维南等效、短路比与电压变化](../power-systems/pcc-grid-equivalent-and-scr.md)
