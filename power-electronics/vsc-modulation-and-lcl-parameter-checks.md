# 平均值 VSC 调制、电压口径与 LCL 参数核算

核对并网功率级时，可以从电压与调制关系开始，再检查电流、滤波无功、谐振和电网阻抗。下文数值统一使用注明条件的算例，实际参数还需结合设备和模型定义。

## 1. 平均值 VSC 的接口与调制

### 1.1 指令路径与能量路径

```text
三相调制数值 → 信号接口 → VSC 调制端

直流电源 / DC Link ⇄ VSC ⇄ 滤波器 ⇄ PCC ⇄ 电网
```

三条相差 120° 的正弦调制信号规定希望生成的交流电压形状，能量通过直流和交流电气端口交换。平均值模型保留平均电压、电流与功率关系，省略逐次开关动作。

固定正弦调制与电流闭环是两种运行方式。开环接入电网后，电流仍由变流器端与电网端的电压差以及网络阻抗决定；写入额定 1 MW 不会自动形成 1 MW 跟踪。

### 1.2 先确认模块的调制定义

若所用两电平平均表示定义

$$
v_a(t)=\frac{V_{dc}}2m\sin(\omega t),
$$

则 $mV_{dc}/2$ 为相电压峰值。其他模块的输入可能是归一化电压、占空比或直接电压指令，需要先核对定义，不能跨模块套用调制系数。

## 2. 线相电压、RMS 与电流

### 2.1 平衡正弦三相的换算

$$
V_{\mathrm{ph,rms}}=\frac{V_{LL,\mathrm{rms}}}{\sqrt3},\qquad
V_{\mathrm{ph,pk}}=\sqrt2V_{\mathrm{ph,rms}}.
$$

算例取 11 kV 线电压 RMS，对应约 6.35 kV 相电压 RMS、8.98 kV 相电压峰值、15.56 kV 线电压峰值。读取 Scope 前先确认信号究竟采用哪种口径。

### 2.2 从调制幅值求线电压

采用前述平均 VSC 定义，先将相峰值除以 $\sqrt2$ 得相 RMS，再乘 $\sqrt3$，有

$$
V_{LL,\mathrm{rms}}=\frac{\sqrt3}{2\sqrt2}mV_{dc}
\approx0.6124mV_{dc}.
$$

取 $m=0.85$、$V_{dc}=20$ kV，得到变流器端线电压约 10.41 kV，相峰值 8.50 kV、相 RMS 6.01 kV。忽略阻抗压降，合成 11 kV 需要 $m\approx0.898$；动态调节还要留电压余量。

### 2.3 额定电流的量级检查

平衡三相、采用线电压和线电流 RMS 时，

$$
P=3V_{\mathrm{ph,rms}}I_{\mathrm{rms}}\cos\varphi
=\sqrt3V_{LL,\mathrm{rms}}I_{\mathrm{rms}}\cos\varphi.
$$

1 MW、11 kV、功率因数 1 对应约 52.49 A RMS。这个数用于核查容量与量级；加入无功、损耗或电压偏差后，电流需求会改变。

## 3. LCL 元件与谐振

### 3.1 从结构读取参数

LCL 由变流器侧串联电感、中间并联电容支路和电网侧串联电感组成。若使用通用 RLC 模块，外观相同也可能配置为不同元件组合，应检查结构选项和端口连接。

以下算例取每相参数：

| 部分 | 结构 | 参数 |
| --- | --- | --- |
| 变流器侧 | 串联 RL | $L_1=2$ mH，$R_1=0.10\ \Omega$。 |
| 中间支路 | 到接地中性点的串联 RC | $C_f=10\ \mu\mathrm F$，$R_d=2\ \Omega$。 |
| 电网侧 | 串联 RL | $L_2=1$ mH，$R_2=0.05\ \Omega$。 |

电感限制电流变化，电容提供高频分流路径，阻尼电阻消耗振荡能量。两侧电感可以不同。

### 3.2 基频压降与谐振是两项检查

在 52.49 A、50 Hz 下，只计两只串联电感并忽略电容分流，压降量级为

$$
\omega(L_1+L_2)I\approx49.5\ \mathrm{V/相},
$$

约为额定相电压的 0.78%。该值不能替代谐振检查。忽略电阻、使用简化单相等效且电网等效电感为 $L_g$ 时，

$$
f_r\approx\frac1{2\pi}
\sqrt{\frac{L_1+L_2+L_g}{L_1(L_2+L_g)C_f}}.
$$

本算例不计 $L_g$ 得约 1.95 kHz；计入 $L_g\approx7.69$ mH 后得约 1.25 kHz。两者对应不同网络假设。

### 3.3 平均表示仍会出现 LCL 暂态

电感磁场与电容电场交换能量，可引起振铃、电流峰和功率波动。即使 VSC 使用平均模型，外接 LCL 状态仍存在。稳定性还受阻尼、闭环带宽、采样延迟和电网阻抗影响。

交流 VSC 与直流 DC/DC 可以采用不同模型和开关频率。分析滤波器时，应使用对应交流功率级的实际参数。

## 4. 电容无功与阻尼损耗

### 4.1 电容值必须与电压等级一起判断

假设算例中电容中点线电压接近 11 kV，忽略 $R_d$ 对电流幅值的影响：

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

外侧的 3 与线相换算平方中的 $1/3$ 抵消。理想电容整周期平均有功为零，但电流仍占容量；阻尼损耗粗估为 $3I_C^2R_d\approx2.4$ kW。

### 4.2 按无功预算初估电容

假设电容无功预算为额定视在容量的 5%，则

$$
C_f\approx\frac{|Q_C|}{\omega V_{LL,\mathrm{rms}}^2}.
$$

1 MVA / 11 kV / 50 Hz 得约 1.32 μF/相；100 kVA / 400 V / 50 Hz 得约 99.5 μF/相。5% 是算例预算，实际还需检查谐振、损耗、耐压、纹波与控制要求。

## 5. 电网等效与算例来源

### 5.1 从短路容量与 X/R 求阻抗

取 $S_{sc}=50$ MVA、$X/R=15$、$V_{LL}=11$ kV，有

$$
|Z_g|=\frac{V_{LL}^2}{S_{sc}}=2.42\ \Omega,\qquad
R_g=\frac{|Z_g|}{\sqrt{1+15^2}},\quad X_g=15R_g.
$$

得到 $R_g\approx0.161\ \Omega$、$X_g\approx2.415\ \Omega$、$L_g=X_g/(2\pi f)\approx7.69$ mH。按 1 MVA 为示例容量分母，短路容量比为 50。

$L_2$ 属于滤波器，$L_g$ 属于 PCC 外网。简化谐振估算中可将它们视为同侧串联，建模和测量边界仍需注明。

### 5.2 案例配置与一般设计的距离

上述参数取自 `grid-connected-bess-control-validation` 的开环模型案例：`init_phase1.m` 准备数值，`Grid_11kV` 按短路容量与 X/R 参数化，三个 `LCL_*` 模块分别配置为串联 RL、分流 RC、串联 RL。

该案例直接以 20 kV 理想直流源连接平均 VSC。其他架构可能使用低压 PCS 和升压变压器，需要重新折算基准与参数。案例未保留每个数值的完整硬件选型过程，因此这些核算用于理解和检查模型，不构成设备设计结论。

## 6. 相关笔记与章节索引

### 6.1 系统与实现

- [并网 BESS 模型架构](../bess/bess-model-architecture-and-fidelity.md)
- [参数解析与实际引用](../tools/simulink-ports-parameters-and-logging.md#2-参数初始化与解析)
- [从功率目标到调制指令](../ibr-grid-integration/gfl-control-signal-flow-and-implementation.md#4-功率目标与电流闭环)

### 6.2 电气与控制基础

- [正弦稳态与相量](../foundations/electrical-engineering/sinusoidal-steady-state-and-phasors.md)
- [LCL 谐振、模态形状与能量稳定性](lcl-resonance-modal-stability.md)
- [PCC 戴维南等效、短路比与电压变化](../power-systems/pcc-grid-equivalent-and-scr.md)
