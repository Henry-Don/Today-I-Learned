# 不平衡故障的序测量、FRT 测试与证据边界

本篇给出基波序相量提取、模型核对和故障穿越测试的可执行定义。公式中的 V、I 为 RMS 相量简记，序排列 `[0,1,2]`。下列 MATLAB 示例、十二项实验矩阵和示范验收线均为待执行教学内容；本文没有新增仿真、硬件或合规结果。

## 1. 模型边界与基波序相量提取

### 1.1 两层模型及测量边界

```text
Battery -> [DC/DC] -> DC-link -> VSC -> LCL -> Transformer -> PCC -> Grid
                                                            |
                                                        Fault branch

Vabc / Iabc -> 基波相量/序提取 -> PLL / 双序电流控制 / 限流 -> PWM / VSC
```

1. 经典序网络基准模型：与本课四种手算结果核对。
2. EMT 变流器模型：加入控制器、平均或开关变流器、滤波、变压器、接地网络、故障与保护，研究动态行为。

测量位置必须明确。PCC 周围的 converter branch、grid branch、fault branch 电流满足相应 KCL，但并非同一信号。PCC 对地电压与线电压、各侧 pu 基准也需区分。

### 1.2 从时域数据提取 RMS 基波相量

令 $T_0=1/f$，取整周期、余弦参考。对于纯基波或基波投影，在统一时间相位参考下：

$$
\boxed{V_a=\frac{\sqrt2}{T_0}\int_{t_0}^{t_0+T_0}v_a(t)e^{-j\omega t}dt}.
$$

若均匀采样覆盖完整周期，$N$ 个样本（不重复周期末端），且采样点对应上述时间参考：

$$
\boxed{\widehat V_a=\frac{\sqrt2}{N}\sum_{n=0}^{N-1}v_a(t_n)e^{-j\omega t_n}}.
$$

B、C 同理，再用 $V_{012}=F^{-1}V_{abc}$；电流亦然。50 Hz 一周期为 20 ms。实际频率偏移、暂态、谐波、衰减直流和采样混叠可能影响估计。MathWorks Sequence Analyzer 可作为软件工具入口，使用前需核对版本、窗口、幅值（峰值或 RMS）与输出排列/角度约定。

### 1.3 MATLAB 最小可复核示例（课堂提供，未运行 MATLAB）

```matlab
clear;
clc;

% Rotation operator
a = exp(1j * 2*pi/3);

% Fortescue transformation: sequence -> abc
F = [1, 1, 1;
     1, a^2, a;
     1, a, a^2];

% abc -> sequence
Finv = F' / 3;

% Prescribed unbalanced RMS voltage phasors
Vabc = [0;
        a^2;
        a];

% Sequence components: [V0; V1; V2]
V012 = Finv * Vabc;

% Recover original three-phase phasors
Vabc_reconstructed = F * V012;

% Check reconstruction
error = norm(Vabc - Vabc_reconstructed);

% Voltage unbalance factor
VUF = abs(V012(3)) / abs(V012(2)) * 100;

disp(V012);
disp(Vabc_reconstructed);
disp(error);
disp(VUF);
```

理论结果为 $[-1/3,2/3,-1/3]^T$、重构误差接近机器精度、VUF=50%。MATLAB `F'` 是共轭转置，`F.'` 是普通转置；在此逆变换使用 `F'`。这里是可运行教学代码，不宣称已实际执行 MATLAB 或建立 `.slx` 模型。

### 1.4 故障切换时的估计窗口与数值误差

整周期窗口在故障切换后可能同时含故障前与故障后数据，导致估计尚未稳定；衰减直流、暂态、谐波、频偏、纹波和噪声也会影响分析。Fortescue 变换本身是准确线性变换，但其输入相量未必代表故障后稳态。必须明确分析窗口、故障起止、采样周期、频率、滤波延迟、RMS 与瞬时峰值、数值步长及收敛性。不能用稳态基波序网络结果替代完整暂态波形。

## 2. 故障穿越测试与验收

### 2.1 三阶段测试时间轴

教学设置：故障施加 $t_f=0.20$ s，清除 $t_c=0.35$ s，持续 $T_f=0.15$ s = 150 ms，示意观察至 0.50 s。若要验收清除后 200 ms 恢复指标，必须延长仿真至至少 0.55 s，并留出必要的统计窗口。

- 故障前：确认 P/Q、PCC 电压、SOC、母线电压、电流、控制器积分状态达到所规定初始工况。
- 故障期间：检查电压跌落与健康相过电压、序分量、电流限幅、保护和穿越状态。
- 故障后：检查振荡衰减、PLL 恢复、积分饱和、母线恢复、限流退出与有功恢复。

150 ms 是教学时间，不是任何并网规范的固定要求。

### 2.2 Fault Ride-Through

FRT（Fault Ride-Through）研究规定范围内的电网故障/电压异常发生时，设备能否保持要求的运行状态，以及清除后的恢复。LVRT 为低电压穿越，HVRT 为高电压穿越。不平衡时需明确判据采用各相对地、相间、正序或负序电压，不能用三相电压平均值代替所有合规判据。

### 2.3 十二项教学实验矩阵（尚未运行）

| ID | 改变因素 | 目的 |
|---|---|---|
| T01 | 无故障、平衡运行 | 正序基准 |
| T02 | 三相对称短路 | 对称跌落、限流 |
| T03 | A 相接地 SLG | 三序分量、接地影响 |
| T04 | B-C 两相短路 LL | 无零序故障电流下的负序响应 |
| T05 | B-C-G 两相接地 LLG | 故障边界造成的序网络连接 |
| T06 | 改变 $Z_f$ | 故障深度、阻抗影响 |
| T07 | 改变 $Z_0$ | 接地方式敏感性 |
| T08 | 改变 SCR 和 X/R | 网强及阻抗性质 |
| T09 | 改变负序控制策略 | 平衡电流、功率纹波、支撑目标的取舍 |
| T10 | 改变故障起始相角 | 暂态峰值、直流偏移 |
| T11 | 改变故障持续时间 | 穿越与恢复 |
| T12 | 改变 solver step / 容限 | 数值收敛性 |

使用清楚定义的控制变量；改变 SCR 时声明正序等效模型，改变 $Z_0$ 时避免意外改变其他参数。记录故障位置、阻抗拓扑、相别、开始/清除时刻、初始相角、运行点、接地与变压器、控制策略、采样和求解器。

### 2.4 测量信号和指标

| 信号 | 目的 |
|---|---|
| $v_a,v_b,v_c$ | 各相跌落、健康相暂时过电压 |
| $i_a,i_b,i_c$ | 相电流 RMS、不平衡、瞬时峰值 |
| $V_1,V_2,V_0$ | 电压序分量 |
| $I_1,I_2,I_0$ | 故障电流及控制响应 |
| VUF | 负序与正序电压幅值比 |
| $v_d,v_q,i_d,i_q$ | 正/负同步坐标中的二倍频 |
| $P(t),Q(t)$ | 功率及振荡（明确 Q 算法和测量边界） |
| $V_{dc}$ | 过欠压、纹波 |
| PLL angle / frequency | 同步与恢复 |
| Current Limiter Status | 限流进入、退出 |
| Protection Status | 闭锁、跳闸、保护行为 |

必须区分 $I_{converter},I_{grid},I_{fault}$，在具体电流方向下使用 KCL 验证。每个指标应注明采样、窗口、峰值/RMS/平均定义、测量点与基准。

### 2.5 示范 Pass / Fail / Inconclusive

下列阈值为课堂人为设定，仅演示方法：

| 条件 | 示范判据 |
|---|---|
| 连接状态 | 指定穿越期间无非预期跳闸 |
| 最大相基波 RMS | 不超过 1.25 pu |
| 母线电压 | 0.9–1.1 pu |
| 故障后有功恢复 | 200 ms 内达到参考的 95% 以上（适用于本例正向有功参考） |
| 故障后振荡 | 按规定观察窗口衰减 |
| 数值可信度 | 关键指标通过步长/容限收敛性检查 |

$$
\mathrm{Pass}=C_1\land C_2\land C_3\land C_4\land C_5\land C_6.
$$

实际执行前必须从设计需求或接入规范明确阈值、判据窗口和持续时间，不能先看结果再倒定要求。某些示范判据（如振荡衰减及收敛性）在具体实施前还须定义可执行的容差，不能假装已完整量化。基波 RMS 约束不代替瞬时硬件保护；故障后数据窗口不足、故障位置不清、初始化异常、步长未收敛或序测量尚未稳定等情况应标记 Inconclusive/Review，不能直接判为 Pass。

## 3. 相关笔记与章节索引

### 3.1 解析基准与控制接口

- [对称分量与接地](../power-systems/symmetrical-components-zero-sequence-and-grounding.md)
- [故障序网络与 11 kV 解析基准](../power-systems/unbalanced-fault-sequence-networks.md#6-11-kv-教学算例与零序敏感性)
- [负序控制与 IBR 响应](../ibr-grid-integration/negative-sequence-control-and-unbalanced-response.md)
- [不平衡功率与母线纹波](../power-electronics/unbalanced-power-and-dc-link-ripple.md)
- [配置驱动的仿真与报告](configuration-driven-simulation-and-reporting.md)
- [仿真可信度与收敛性](simulation-credibility-and-test-criteria.md)

### 3.2 软件入口与学习记录

- [MathWorks Sequence Analyzer](https://www.mathworks.com/help/simscape-electrical/ref/sequenceanalyzer.html)：软件入口，具体版本、幅值和窗口配置需在实际使用时核对；本次未操作该块。
- [W49 学习与未作答自测](../weekly/2026/2026-week-49.md)
