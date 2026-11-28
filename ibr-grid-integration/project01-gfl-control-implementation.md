# 项目一：SRF-PLL、dq 电流环与 GFL 控制程序

本篇沿阶段 2 的输入、离散状态和调制输出读控制程序，并说明它与最终物理批处理的差异。正有功按电池放电、向电网送电理解；无功符号沿本工程的幅值不变 Park 变换约定。

## 1. 控制目标与代码分工

### 1.1 固定正弦怎样换成反馈控制

阶段 2 保留理想直流源、VSC、LCL 和电网，用 `Grid_Following_Control` 替换固定正弦调制。PCC 电压、电流以及 `DC_Link_Voltage_Sensor` 回送控制器，计算三相调制指令。

`init_phase2.m` 默认设置 $P^*=100$ kW、$Q^*=0$、$V_{dc}^*=20$ kV，P/Q 阶跃幅值为零。测试脚本会覆盖这些目标，不能将初始化默认值当作所有场景的运行点。

### 1.2 初始化、接口与核心算法

| `scripts/` 内的文件 | 职责 |
| --- | --- |
| `init_phase1.m` | 基础电路与电网参数。 |
| `init_phase2.m` | 先执行阶段 1 初始化，再准备参考、阶跃、增益、限值和 `ctrl_cfg`。 |
| `phase2_control_l2.m` | 声明端口、50 μs 采样和 DWork，连接 Simulink 与核心算法。 |
| `phase2_control_legacy_sfun.m` | 实现电压重构、坐标变换、PLL、功率换算、电流 PI 和调制。 |

控制接口虽然是一个方块，内部仍需分开看“参数从哪里来”“本拍输出什么”“状态如何更新”。

## 2. 阶段 2 的数据与执行顺序

### 2.1 输入、输出与一拍延迟

输入为 `[Vab,Vbc,Vca,Ia,Ib,Ic,Vdc,P_ref,Q_ref,Vdc_ref]`，输出为 `[mA,mB,mC,theta,omega,id,iq,idRef,iqRef]`。只有三相调制直接接回 VSC，其余为诊断信号。

接口 `Outputs` 读取已存 DWork，`Update` 计算后续状态，形成一拍延迟。阶段 2 的离散状态初值为零。最终网侧程序会预置初始调制，不能把阶段 2 的零初值描述套给所有版本。

### 2.2 先由线电压重构去零序相电压

传感器给出 `[Vab,Vbc,Vca]`。在 $v_a+v_b+v_c=0$ 的子空间内，

$$
v_a=\frac{v_{ab}-v_{ca}}3,\qquad
v_b=\frac{v_{bc}-v_{ab}}3,\qquad
v_c=\frac{v_{ca}-v_{bc}}3.
$$

例如 $v_{ab}-v_{ca}=2v_a-v_b-v_c=3v_a$。线电压无法恢复零序分量，因此一般情况下应将结果理解为去零序后的相电压。

### 2.3 Clarke 与 Park 的实际约定

电压和电流都使用

$$
x_\alpha=\frac23\left(x_a-\frac{x_b}2-\frac{x_c}2\right),\qquad
x_\beta=\frac{\sqrt3}3(x_b-x_c),
$$

$$
x_d=x_\alpha\cos\hat\theta+x_\beta\sin\hat\theta,\qquad
x_q=-x_\alpha\sin\hat\theta+x_\beta\cos\hat\theta.
$$

αβ 坐标固定，dq 坐标随估计角度旋转。电压正确对准时，平衡稳态 $v_d$ 接近相电压峰值、$v_q\approx0$。导线中的交流仍在变化，dq 中的稳态分量可接近常数。

## 3. PLL 的逐拍计算

### 3.1 电压 q 分量怎样表示相差

50 Hz 给出旋转速度，角度还要说明当前转到哪里。两个同为 50 Hz 的电压可以相差 30°。理想平衡时可用 `atan2(vBeta,vAlpha)` 求角度，实际噪声、谐波和不平衡会影响估计，差分估频还会放大噪声。PCC 角度也不必等于仿真电源内部角度。

对平衡正弦，令 $\delta=\theta_g-\hat\theta$，有 $v_q=V\sin\delta$。接近正向锁定时，$v_q>0$ 表示估计落后，应加速；$v_q<0$ 表示估计超前，应减速。锁定还需满足 $v_d>0$，仅凭 $v_q=0$ 无法排除反向对齐。

### 3.2 归一化误差、PI 与角度积分

阶段 2 正常分支按以下顺序计算：

$$
e_k=\frac{v_{q,k}}{\sqrt{v_{\alpha,k}^2+v_{\beta,k}^2}},\qquad
\xi_{k+1}=\operatorname{sat}_{\pm\xi_{\max}}left(\xi_k+K_iT_se_k\right),
$$

$$
\hat\omega_k=\operatorname{sat}_{[\omega_{\min},\omega_{\max}]}
\left(\omega_0+K_pe_k+\xi_{k+1}\right),\qquad
\hat\theta_{k+1}=\operatorname{mod}(\hat\theta_k+T_s\hat\omega_k,2\pi).
$$

误差无单位，$\xi$ 为 rad/s 的频率修正。P 项立即调整，I 项保留持续需要的频率偏移。程序先更新积分，再计算本拍角频率。`sat` / `clamp` 将输入限制在指定上下界内。

| 参数 | 阶段 2 数值 |
| --- | --- |
| $T_s$ | 50 μs。 |
| $K_p$、$K_i$ | 180、12000，$K_iT_s=0.6$。 |
| 积分限值 | $\pm2\pi\times10\approx\pm62.832$ rad/s。 |
| 名义角频率 | $2\pi\times50\approx314.159$ rad/s。 |
| 输出频率范围 | 45–55 Hz。 |

电压矢量幅值低于 1000 V 时，程序跳过正常锁相修正，以名义 50 Hz 推进角度。角度日志从 $2\pi$ 回到 0 是绕回，并非相位突变故障。

### 3.3 每拍 0.9° 与增益的动态含义

名义频率下，$\Delta\theta=2\pi\times50\times50\times10^{-6}=0.015708$ rad，即 0.9°。20 ms 一个周波、每周波 400 拍也得到相同结果。

接近锁定、恒定电网频率且未触发限幅时，$e\approx\delta$，有

$$
\dot\delta=\omega_g-\omega_0-K_p\delta-\xi,\qquad
\dot\xi=K_i\delta,
$$

从而得到 $\ddot\delta+K_p\dot\delta+K_i\delta=0$。与标准二阶式对照，$\omega_n=\sqrt{K_i}$、$\zeta=K_p/(2\sqrt{K_i})$，反算 $f_n\approx17.43$ Hz、$\zeta\approx0.822$。

这描述当前增益的局部动态尺度。工程未保留完整原始选参过程，自然频率也不能直接当作严格 −3 dB 带宽；选择增益还需结合噪声、弱网与电流环交互。

## 4. 从功率目标到调制指令

### 4.1 P/Q 换算与参考电流

按本工程的幅值不变变换，

$$
P=\frac32(v_di_d+v_qi_q),\qquad
Q=\frac32(v_qi_d-v_di_q).
$$

电压定向且 $v_q\approx0$ 时，

$$
i_d^*\approx\frac{2P^*}{3v_d},\qquad
i_q^*\approx-\frac{2Q^*}{3v_d}.
$$

11 kV 平衡电压下 $v_d\approx8981$ V，100 kW / 0 kvar 对应约 7.42 A 的 d 轴目标，即相电流约 5.25 A RMS；−100 kW 将 d 轴方向反转；0 kW / +50 kvar 对应约 −3.71 A 的 q 轴目标。实际指令还受到 Vdc 修正和限幅影响。

本阶段把 P/Q 参考换算为电流，再由电流闭环执行。实测 P/Q 主要送日志和验收，没有另设比较实测 P/Q 与目标的两个功率 PI。

### 4.2 电流 PI 实际输出电压

VSC 通过改变交流电压影响电流，基本关系可由 $v_L=L\,di/dt$ 理解。程序先求 $e_d=i_d^*-i_d$、$e_q=i_q^*-i_q$，再更新两轴积分。

阶段 2 的电压指令为

$$
v_d^*=v_d+Ri_d-\omega Li_q+K_pe_d+\xi_d,
$$

$$
v_q^*=v_q+Ri_q+\omega Li_d+K_pe_q+\xi_q.
$$

其中 PCC 电压前馈、$Ri$ 和旋转耦合补偿帮助 PI 调节电压差。当前补偿采用 $R=R_1+R_2=0.15\ \Omega$、$L=L_1+L_2=3$ mH，是对实际 LCL 网络的近似。

若误差为 2 A、原积分为零，$K_p=8$ V/A、$K_i=800$ V/(A·s)、$T_s=50$ μs，则比例修正为 16 V，本拍积分增加 0.08 V。`xi += Ki*e*Ts` 是积分，最终 `clamp` 是限幅。

### 4.3 逆变换与调制输出

阶段 2 分别将两轴电压限制在 ±9500 V，再做逆 Park 和逆 Clarke，最后计算

$$
m_a=\frac{2v_a^*}{\max(V_{dc},V_{\mathrm{floor}})}
$$

及另外两相，按 `mLimit=0.95` 限幅后送给 VSC。阶段 4 改用两轴电压矢量整体缩放与回算，详见[故障与恢复专题](project01-fault-current-limits-and-recovery.md#4-电压饱和与积分恢复)。

### 4.4 PLL 与电流环使用不同误差

PLL 使用电压 $v_q$ 估计角度。电流环使用电流误差，并借助 PLL 的角度定义坐标、角频率补偿交叉耦合。程序没有把电流误差直接送进 PLL，但电流可通过物理网络改变未来 PCC 电压，形成间接交互。

阶段 2 本拍先用旧角度求 `c/s`，更新角度后，逆变换仍复用本拍的 `c/s`；新角度进入下一拍，本拍新计算的 `omega` 已用于补偿。实际变换使用 `theta`，不要与单独推进的 `thetaDrive` 混淆。

## 5. Vdc 修正与测试能够说明什么

### 5.1 母线能量对反馈方向的要求

真实母线电容满足

$$
C V_{dc}\frac{dV_{dc}}{dt}
=P_{\mathrm{in}}-P_{\mathrm{out}}-P_{\mathrm{loss}}.
$$

Vdc 偏低表示能量不足。可由 DC/DC 增加供入，也可由网侧减少送出。有功目标与网侧 Vdc 调节共享 d 轴通道，不能任意独立指定 P、Q 和 Vdc 三个目标。

阶段 2 使用 `eVdc=VdcRef−Vdc`，并将正 PI 修正加到 `pRef`。若正 P 为向网送电，Vdc 偏低反而增加送出功率，其符号与网侧独立稳压需要的负反馈方向相反。理想直流源钳住 Vdc，使阶段 2 的 P/Q 跟踪通过不能证明这段修正能稳定真实母线。

### 5.2 最终物理批处理的控制分工

`run_physical_validation_batch.m` 配置每例时，将网侧 `ctrl.vdcKp_W_per_V` 和 `ctrl.vdcKi_W_per_Vs` 置零，由 DC/DC 调节真实直流母线。这个分工需要从批处理覆盖项读取，不能只看控制器里仍保留的 Vdc 公式。

### 5.3 阶段 2 测试的验收范围

`tests/run_phase2_gfl_test.m` 对正负 200 kW、正负 100 kvar 四个场景检查末段 P/Q 误差与 PLL 频率：功率误差分别小于 30 kW / 30 kvar，频率保持在 49.5–50.5 Hz，末段变化范围小于 0.15 Hz。

这些规则验证指定模型和场景中的跟踪与锁相。进一步分析还需观察电流参考与实测值、调制饱和、LCL 振荡和真实母线耦合。本次整理仅阅读代码与保存结果。

## 6. 相关笔记与章节索引

### 6.1 项目接口

- [项目一模型地图与拆解路线](../bess/project01-model-map-and-learning-route.md)
- [Simulink 参数、信号与 DWork](../tools/project01-simulink-parameters-and-signals.md)
- [电池、DC/DC 与直流母线](../bess/project01-battery-dcdc-and-dc-link.md)
- [故障限流、无功支撑与恢复](project01-fault-current-limits-and-recovery.md)

### 6.2 基础知识接口

- [PLL 与 SRF-PLL](pll-and-srf-pll.md)
- [Clarke 与 Park 坐标变换](../foundations/electrical-engineering/clarke-and-park-transformations.md)
- [PI 电流环频域设计、时延与级联控制](../power-electronics/current-loop-frequency-domain-design.md)
