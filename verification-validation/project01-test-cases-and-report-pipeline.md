# 项目一：30 用例、MATLAB 批处理与报告证据链

本篇从用例配置追到仿真、指标提取、Python 复核和 HTML，区分快速行为层与三相物理层。结果数字来自整理时工程内已有的 JSON，本次未重跑或重新生成报告。

## 1. 用例与验证层

### 1.1 一例包含什么

一个用例至少包含初始条件、事件、目标和验收限值。同一个模型可按不同配置运行多次；本工程用 TC01–TC30 分别运行快速层和最终物理层。

| 用例 | 检查主题 |
| --- | --- |
| TC01–TC06 | 有功、无功阶跃及方向变化。 |
| TC07–TC08 | 充放电模式切换。 |
| TC09–TC12 | 电网电压、频率变化。 |
| TC13–TC15 | SCR 与电网强弱变化。 |
| TC16–TC20 | 三相故障及不平衡故障。 |
| TC21–TC24 | 传感器噪声、LCL 与 DC Link 参数变化。 |
| TC25–TC26 | SoC 低 / 高边界方向禁止。 |
| TC27–TC30 | 限流、故障限流、通信延迟、anti-windup 与恢复。 |

### 1.2 快速层的结果从哪里来

`bess_phase5_integrated.slx` 中的 `Integrated_BESS` 没有信号输入端口，以 `phase5_case` 参数运行。接口 `phase5_integrated_l2.m` 调用 `phase5_integrated_sfun.m`，输出十组结果。

它使用简化状态更新，例如一阶频率跟踪和电流响应，以及电池、母线状态方程；旁边基础电气网络的传感器没有送入该行为模型。快速报告主要验证配置注入、控制逻辑和批处理流程，不能从图上有三相电路就推断日志来自该电路。

### 1.3 最终物理层增加的耦合

`bess_final_physical_validation.slx` 通过电池、平均 DC/DC、真实母线电容、平均 VSC、LCL 与可编程电网形成三相电气耦合。物理批处理把同一份用例映射到实际模块和控制参数，再从测量日志提取指标。

两层用例编号相同，动态实现和部分考核口径不同。物理层保留电气暂态，但平均变流器结果仍不能覆盖逐次开关谐波、热设计和硬件认证。

## 2. 从 YAML 到 MATLAB 仿真

### 2.1 默认值展开与单例覆盖

`cases/phase5_cases.yaml` 的 `defaults` 给出公共参数，单个用例的同名字段覆盖默认值。以 TC01 为例：

| 字段 | 展开后的值 |
| --- | --- |
| `p_initial_W` | 200000 W。 |
| `p_final_W` | 800000 W。 |
| `event_time_s` | 0.20 s。 |
| `stop_time_s` | 1.20 s。 |
| `p_tolerance_W` | 50000 W，后续还需看验证层是否调整规则。 |

即从 200 kW 起步，0.20 s 改为 800 kW，运行到 1.20 s。SoC 方向禁止或饱和场景应检查可执行目标和约束效果，不能强求无法执行的原始请求。

### 2.2 配置、执行与展示的顺序

```text
cases/phase5_cases.yaml
    ↓ write_manifest：解析、合并默认值、检查编号和覆盖
results/phase5_cases.json
    ↓ MATLAB：jsondecode → SimulationInput → sim
结果 JSON + 波形
    ↓ validate_results：按已提取指标复核
    ↓ render_report：组织配置、指标、判定、失败原因和链接
HTML 报告
```

MATLAB batch 当前读取 JSON。只改 YAML 再运行 `.m` 批处理，不会自动更新中间清单。Python 在这里负责配置与报告编排，并非 Simulink 的强制依赖。

### 2.3 入口文件的职责

| 文件 | 作用 |
| --- | --- |
| `python/run_phase5.py` | 依次调用清单生成、快速 MATLAB 批处理、复核与报告。 |
| `python/phase5_tools.py` | 提供 `write_manifest()`、`validate_results()`、`render_report()`，也支持对应子命令。 |
| `scripts/run_phase5_simulink_batch.m` | 读取 JSON，设置 `phase5_case` 和 `StopTime`，快速层使用 Fast Restart。 |
| `scripts/run_physical_validation_batch.m` | 映射物理及控制参数，运行最终三相模型，提取指标、判定与波形。 |
| `python/run_physical_report.py` | 读取已有物理结果，复核并生成 HTML；不启动物理仿真。 |

三个 `phase5_tools.py` 函数由 Python 入口调用，因此在 `.m` 文件中找不到它们的函数定义。配置解析器只支持该工程使用的小型 YAML 子集，不能据此认为它支持任意 YAML 语法。

### 2.4 物理批处理还会改变哪些条件

`SimulationInput` 除设置参考和事件外，还映射电压、频率、SCR、噪声、元件缩放与通信延迟。当前物理实现还有以下条件：

- 关闭网侧 Vdc→P 增益，由 DC/DC 调节母线。
- 故障时控制电流额度减半，为物理暂态留余量。
- `soc_limit`、`grid_voltage` 用例采用至少 SCR=50 的强网配置，隔离功能检查与弱网交互。
- 电压变化用 0.05 s 斜坡实现；频率变化采用对应阶跃配置。
- 故障工况同时配置上游电压包络与物理故障支路，支路参数按该验证目标选取。

所以 YAML 中的目标描述，还需沿批处理映射才能得到实际运行条件。保存的 TC13–TC15 单独覆盖 SCR 扰动，不能用强网下的 SoC 检查代替弱网稳定性验证。

## 3. 指标窗口与判定规则

### 3.1 有功、无功和末段平均

物理批处理对 P/Q 做约一个 50 Hz 周期的移动平均，再取最后约 10% 样点计算末段指标。存在恢复指令时，MATLAB 的期望值切换到恢复目标。列名 `p_final_W` 对应末段平均，不是最后一个原始瞬时样点。

若准备更严格的时域指标，应继续核对采样是否均匀、窗口是否包含完整周期，以及边界平滑如何处理。图示曲线与指标经过的处理也需对照。

### 3.2 电流峰值、平滑量与受控窗口

物理层先用 $\sqrt{i_d^2+i_q^2}$ 得到 dq 电流幅值，再按代码形成以下指标：

| 指标 | 实际计算 |
| --- | --- |
| `current_peak_A` | 从 0.05 s 起，未经周期平滑的 dq 电流幅值最大值。 |
| `current_limited_peak_A` | 对 dq 幅值平方作约一周波移动平均、开平方，再取最大值。 |
| `current_controlled_peak_A` | 在上项基础上，剔除故障投入和退出各前后 20 ms 窗口，再取最大值。 |
| `current_controlled_p95_A` | 同一受控窗口中平滑电流量的 95 分位值。 |
| `current_overlimit_fraction` | 受控窗口中超过用例限值 1.15 倍的样点比例。 |

这些量并非都为相电流 RMS，也不能互称同一种“峰值”。故障切换附近被排除的瞬态仍应单独检查。

### 3.3 通过条件要读完整规则

TC01 的 YAML 有功容差为 50 kW，但物理层执行 `max(p_tolerance_W,60000)`，实际至少采用 60 kW。物理层对无功、Vdc、PLL 也分别设置最小容差 75 kvar、500 V、0.20 Hz；特殊用例还按类型选择不同检查。

限流判定使用受控窗口 P95 不超过用例限值的 1.15 倍、超限样点比例不超过 2% 等条件，并检查饱和用例确实激活限制。它不等价于“任何时刻瞬时电流均未超限”。SoC 用例也检查禁止方向的功率与 SoC 边界，而不是照常考核原始功率目标。

### 3.4 Python 复核的独立性边界

`validate_results()` 根据 MATLAB 已提取的 JSON 指标重新应用 Python 规则，并写入 `python_pass` 和失败原因，最终通过状态结合两端判定。Python 没有独立重新求解三相电路，也没有从原始日志重建全部指标。

两套规则还应分别阅读：例如外层 anti-windup 的界限在 MATLAB 中依据用例功率设定，Python 中使用固定 1 MW 上界。共同通过说明当前指标满足两端已编码规则，无法自动排除共同的指标提取或模型假设问题。

## 4. 阅读已有报告

### 4.1 两份报告的身份

| 工程内文件 | 验证层 | 保存结果 |
| --- | --- | --- |
| `results/phase5_simulink_report.html` | 快速行为层 | TC01–TC30，30/30。 |
| `results/physical_validation_report.html` | 最终三相物理层 | TC01–TC30，30/30。 |

对应 JSON 均标记模型基线 v0.5.0，原始生成日期为 2026-08-21。此次整理仅查阅历史结果。不要把本次笔记日期写成仿真执行日期。

### 4.2 TC01：从 800 kW 目标到约 799.98 kW

物理 JSON 的 `p_final_W=799978.8704643146` W，即约 799.98 kW，末段误差约 −21.13 W；`vdc_final_V≈19957.25` V，PLL 末段约 49.999998 Hz。

阅读顺序是先核对清单和物理映射，再看目标、波形、窗口、容差和判定。接近目标的末段平均仍不能替代启动过程、峰值和持续振荡检查。

### 4.3 TC30：0.3648 s 的确切含义

TC30 先请求 2 MW / 1 Mvar，在 0.45–0.65 s 施加故障，0.80 s 将 P/Q 恢复目标改为零。物理结果 `recovery_time_s=0.3648` s。

代码使用 Vdc 曲线计算该值：从恢复起点 0.80 s 起，寻找进入目标 ±450 V 并持续留在带内直到仿真结束的最早时刻，再减去 0.80 s。因此对应约 1.1648 s。它没有直接表示所有 P/Q、电流和 PLL 都在 0.3648 s 内完全恢复，也不是单从故障清除时刻计时。

本例还有 `current_peak_A≈322.11` A、`current_controlled_p95_A≈68.78` A，两者的窗口和平滑处理不同。Vdc 末段平均约 20475.52 V，按物理层最终均值最小 500 V 容差判定；恢复时间计算仍使用该用例的 450 V 带宽。报告数字必须与各自定义一起阅读。

### 4.4 后续复核应保存什么

后续若修改参数并重跑，应记录源配置、展开后的清单、模型与代码版本、批处理映射、原始日志、指标规则和报告。要评价清零策略或 anti-windup 的改善，还需同一模型、同一工况和相同指标下的对照运行。

本次未新建实验结果，也未将已有 30/30 扩展为更大范围的验证结论。

## 5. 相关笔记与章节索引

### 5.1 项目接口

- [项目一模型地图与验证层边界](../bess/project01-model-map-and-learning-route.md#2-阶段模型与证据边界)
- [Simulink 信号、参数与测量日志](../tools/project01-simulink-parameters-and-signals.md)
- [故障限流与 anti-windup](../ibr-grid-integration/project01-fault-current-limits-and-recovery.md#4-电压饱和与积分恢复)
- [电池与 SoC 方向联锁](../bess/project01-battery-dcdc-and-dc-link.md#5-最终平均-dcdc-与-soc-联锁)
- [W48 项目拆解记录](../weekly/2026/2026-week-48.md)

### 5.2 验证基础与工程资料

- [仿真可信度、数值收敛与测试判据](simulation-credibility-and-test-criteria.md)
- [工程测试矩阵](https://github.com/Henry-Don/grid-connected-bess-control-validation/blob/main/docs/phase5_test_matrix.zh-CN.md)
- [工程验证摘要](https://github.com/Henry-Don/grid-connected-bess-control-validation/blob/main/docs/verification_summary.zh-CN.md)
