# GFL 控制信号流：SRF-PLL、dq 电流环与离散实现

GFL 控制可沿“测量 → 同步 → 功率换算 → 电流闭环 → 电压与调制指令”阅读。本篇采用幅值不变 Clarke / Park 变换，以向电网注入有功为正，先说明通用关系，再记录实现案例的差异。

## 1. 控制目标与程序分工

### 1.1 电流控制型并网接口

GFL 控制由 PCC 电压估计同步角度，将外部 P/Q 目标换算为电流目标，再通过改变 VSC 交流电压使电流跟踪。实际响应还受到 DC Link、电网、LCL、采样和执行限值影响。

P/Q 到电流的代数换算配合电流闭环，不等于另设两个比较实测 P/Q 的功率 PI。分析框图时要找到真正参与反馈的误差。

### 1.2 初始化、接口与核心计算

程序可以分为参数初始化、仿真接口、控制核心、测试配置四部分。接口负责端口维度、采样时间和状态保存；控制核心负责变换、PLL、PI 与限幅；测试配置可以覆盖默认参考和增益。

阅读顺序宜为：参数实际取值 → 输入排列 → 当前状态 → 计算顺序 → 实际输出 → 下一拍状态。函数名和注释只提供线索。

## 2. 测量变换与离散执行

### 2.1 由线电压恢复去零序相电压

若传感器给出 `[Vab,Vbc,Vca]`，在 $v_a+v_b+v_c=0$ 的子空间中，

$$
v_a=\frac{v_{ab}-v_{ca}}3,\qquad
v_b=\frac{v_{bc}-v_{ab}}3,\qquad
v_c=\frac{v_{ca}-v_{bc}}3.
$$

因为 $v_{ab}-v_{ca}=2v_a-v_b-v_c$，三相和为零时等于 $3v_a$。一般情况下，上式得到去零序后的相电压；线电压无法恢复零序分量。

### 2.2 Clarke 与 Park 约定

对电压和电流都采用

$$
x_\alpha=\frac23\left(x_a-\frac{x_b}2-\frac{x_c}2\right),\qquad
x_\beta=\frac{\sqrt3}3(x_b-x_c),
$$

$$
x_d=x_\alpha\cos\hat\theta+x_\beta\sin\hat\theta,\qquad
x_q=-x_\alpha\sin\hat\theta+x_\beta\cos\hat\theta.
$$

αβ 固定，dq 随估计角度旋转。正确电压定向、平衡稳态下，$v_d$ 接近相电压峰值，$v_q\approx0$，稳态 dq 电流可接近常数。三相导线里的交流仍在变化。

### 2.3 一拍延迟与角度使用顺序

若接口先输出已保存状态，再依据本拍输入更新下一状态，执行中包含一拍延迟。它可以打断直接代数环，也会影响控制相位。

需要继续检查正变换、PLL 更新和逆变换分别使用哪一拍角度。有的实现本拍共用旧角度的 `sin/cos`，新角度进入下一拍，而更新后的角频率已用于本拍耦合补偿。这是实现选择，不能仅从连续公式判断。

## 3. SRF-PLL 的逐拍关系

### 3.1 相位误差来自电压投影

50 Hz 表示转速，角度表示此刻位置；两个同频电压仍可相差 30°。对平衡正弦，令 $\delta=\theta_g-\hat\theta$，有 $v_q=V\sin\delta$。接近正向锁定时，$v_q>0$ 表示估计落后，应加速，反之应减速。

锁定还需检查 $v_d>0$，仅有 $v_q=0$ 无法排除反向对齐。理想条件下可用 `atan2` 求角度；噪声、谐波与不平衡会影响结果，差分估频还会放大噪声。PCC 相角也不必等于电源内部相角。

### 3.2 归一化 PI 与角度积分

一种先更新积分、再计算角频率的离散实现为

$$
e_k=\frac{v_{q,k}}{\sqrt{v_{\alpha,k}^2+v_{\beta,k}^2}},\qquad
\xi_{k+1}=\operatorname{sat}_{\pm\xi_{\max}}\left(\xi_k+K_iT_se_k\right),
$$

$$
\hat\omega_k=\operatorname{sat}_{[\omega_{\min},\omega_{\max}]}
\left(\omega_0+K_pe_k+\xi_{k+1}\right),\qquad
\hat\theta_{k+1}=\operatorname{mod}(\hat\theta_k+T_s\hat\omega_k,2\pi).
$$

误差无单位，$\xi$ 为 rad/s 的频率修正。P 项立即调整，I 项保留持续需要的修正。幅值过低时需另设策略，避免归一化分母过小；例如暂按名义频率推进角度。绕回 $2\pi\to0$ 本身是正常角度表示。

### 3.3 采样与增益的算例

取 50 Hz、$T_s=50$ μs，每拍推进 $2\pi\times50\times50\times10^{-6}=0.015708$ rad，即 0.9°。每 20 ms 有 400 拍，也可得 $360°/400=0.9°$。

若 $K_p=180$、$K_i=12000$，则 $K_iT_s=0.6$。接近锁定、恒定电网频率且未限幅时，$e\approx\delta$，有

$$
\dot\delta=\omega_g-\omega_0-K_p\delta-\xi,\qquad
\dot\xi=K_i\delta,
$$

得到 $\ddot\delta+K_p\dot\delta+K_i\delta=0$。因此 $\omega_n=\sqrt{K_i}$、$\zeta=K_p/(2\sqrt{K_i})$，反算 $f_n\approx17.43$ Hz、$\zeta\approx0.822$。

自然频率是局部动态尺度，与电网 50 Hz 和严格 −3 dB 带宽定义不同。实际增益选择还需权衡跟踪、噪声、弱网和电流环交互。

## 4. 功率目标与电流闭环

### 4.1 P/Q 到 dq 参考

在所选变换与功率方向下，

$$
P=\frac32(v_di_d+v_qi_q),\qquad
Q=\frac32(v_qi_d-v_di_q).
$$

电压定向且 $v_q\approx0$ 时，

$$
i_d^*\approx\frac{2P^*}{3v_d},\qquad
i_q^*\approx-\frac{2Q^*}{3v_d}.
$$

11 kV 平衡电压下，$v_d\approx8981$ V。100 kW / 0 kvar 对应约 7.42 A 的 d 轴目标，即相电流约 5.25 A RMS；−100 kW 将 d 轴反向；0 kW / +50 kvar 对应约 −3.71 A 的 q 轴目标。执行前还需处理分母下限及电流、功率约束。

### 4.2 电流 PI 输出电压指令

基本关系为 $v_L=L\,di/dt$。采用串联 RL 近似和当前坐标约定，可写

$$
v_d^*=v_d+Ri_d-\omega Li_q+K_pe_d+\xi_d,
$$

$$
v_q^*=v_q+Ri_q+\omega Li_d+K_pe_q+\xi_q,
$$

其中 $e_d=i_d^*-i_d$、$e_q=i_q^*-i_q$，分别包含电压前馈、压降和旋转耦合补偿、PI 修正。若实际为 LCL，使用 $L_1+L_2$ 与 $R_1+R_2$ 只是近似，还需检查其他状态和稳定性。

算例取误差 2 A、原积分零、$K_p=8$ V/A、$K_i=800$ V/(A·s)、$T_s=50$ μs，则比例项为 16 V，本拍积分增加 0.08 V。积分更新、使用积分值和输出限幅是不同操作。

### 4.3 逆变换与执行限值

限幅后的 dq 电压经逆 Park、逆 Clarke 还原三相指令。若模块采用 $v_a=m_aV_{dc}/2$，则

$$
m_a=\frac{2v_a^*}{\max(V_{dc},V_{\mathrm{floor}})}.
$$

两轴独立限幅形成矩形约束，矢量整体缩放则限制幅值且保留指令方向。还需检查最终三相调制限幅是否形成额外饱和，以及积分回算是否覆盖实际受限位置。

### 4.4 PLL 与电流环的交互

PLL 使用电压相位误差，电流环使用电流误差。电流环借助 PLL 的角度建立坐标，并借助角频率作耦合补偿。即使没有直接将电流误差送进 PLL，电流仍可通过电网阻抗改变 PCC 电压，形成物理反馈。

## 5. 母线稳压与有功职责

### 5.1 从能量平衡判断修正方向

真实母线满足

$$
C V_{dc}\dot V_{dc}=P_{\mathrm{in}}-P_{\mathrm{out}}-P_{\mathrm{loss}}.
$$

Vdc 偏低表示能量不足，可由 DC/DC 增加供入，或由网侧减少送出。若正 P 表示向电网送电，定义误差为 $V_{dc}^*-V_{dc}$，网侧稳压修正应沿减少送出功率的方向作用。

### 5.2 协调稳压与 P/Q 跟踪

网侧 Vdc 与 P 调节共用 d 轴通道。若 DC/DC 负责稳压，可使网侧主要跟踪 P/Q；若两端都调 Vdc，则需明确主从、带宽和功率分配，避免互相争夺同一个能量状态。

理想直流源钳位 Vdc 时，P/Q 跟踪通过不能验证真实母线稳压方向和耦合稳定性。

## 6. 案例：控制程序与验证配置

### 6.1 接口、初值与调制限制

在 `grid-connected-bess-control-validation` 中，`init_phase2.m` 设置默认 100 kW / 0 kvar、20 kV，`phase2_control_l2.m` 调用 `phase2_control_legacy_sfun.m`，输入十个值、输出九个值。控制每 50 μs 更新，PLL 从零状态开始；频率限制 45–55 Hz，积分限制 ±62.832 rad/s，低于 1000 V 的幅值时按名义频率推进。

该实现用本拍旧角度计算正逆变换，使用新角频率补偿；两轴电压分别限于 ±9500 V，调制限于 ±0.95。最终网侧程序会预置初始调制，不能将旧初值扩用于全部模型。

### 6.2 Vdc 修正与批处理覆盖

旧控制代码将 `eVdc=VdcRef−Vdc` 的正 PI 修正加到向网送出的 `pRef`，与网侧独立稳压所需方向相反。其理想直流源掩盖了真实能量闭环问题。

最终物理批处理 `run_physical_validation_batch.m` 将网侧 Vdc→P 的比例、积分增益置零，由 DC/DC 调节母线。实际控制职责要读到这层配置。

### 6.3 阶段测试的覆盖范围

`run_phase2_gfl_test.m` 对正负 200 kW、正负 100 kvar 场景检查末段功率误差和锁相：误差小于 30 kW / 30 kvar，频率在 49.5–50.5 Hz，变化范围小于 0.15 Hz。该测试覆盖所配置场景，进一步检查仍需观察限幅、LCL 与母线耦合。本次整理未新跑仿真。

## 7. 相关笔记与章节索引

### 7.1 建模与实现接口

- [并网 BESS 模型架构](../bess/bess-model-architecture-and-fidelity.md)
- [Simulink 端口、参数与日志](../tools/simulink-ports-parameters-and-logging.md)
- [电池、DC/DC 与母线能量](../bess/battery-rc-dcdc-and-dc-link-energy.md)
- [故障电流分配与 anti-windup](fault-current-priority-and-anti-windup.md)

### 7.2 控制基础

- [PLL 与 SRF-PLL](pll-and-srf-pll.md)
- [Clarke 与 Park 坐标变换](../foundations/electrical-engineering/clarke-and-park-transformations.md)
- [PI 电流环频域设计、时延与级联控制](../power-electronics/current-loop-frequency-domain-design.md)
