# 并网 BESS 模型架构、精细程度与读图方法

理解并网 BESS 模型，可以沿能量路径、控制信号和验证证据三条线阅读。本篇归纳模型拆解与建模时可复用的检查方法，具体文件和历史结果作为末尾案例说明。

## 1. 能量链与系统边界

### 1.1 从电池端读到电网端

带双向 DC/DC 的一种常见结构为：

```text
电池 ⇄ 双向 DC/DC ⇄ DC Link ⇄ VSC ⇄ LCL ⇄ PCC ⇄ 等效电网
                          ↑              ↓
                  调制与控制指令 ← 电压、电流等测量
```

电池储存能量，DC/DC 调节两侧的平均功率与电压关系，母线电容缓冲功率差，VSC 完成 AC/DC 转换，滤波器与网络共同决定交流电流动态。具体系统也可能采用电池直连 DC Link、其他滤波结构或额外升压变压器。

先沿物理端口确认正负极、三相接口、接地和功率方向，再沿信号箭头寻找测量、参考和控制输出。画面中的模块位置不能替代实际连接关系。

### 1.2 明确容量与计量位置

1 MW / 2 MWh 描述功率与能量规模，不能独立确定当前输出、可用能量和运行时长。还需说明功率是在电池端、PCS 端还是 PCC 计量，能量是否包含 SoC 窗口、效率和辅助用电。

交流电压还要区分线电压与相电压、RMS 与峰值。若使用 11 kV 线电压 RMS，后续电流基准、滤波参数和 dq 量必须使用协调口径。

## 2. 控制、测量与执行职责

### 2.1 从参考到功率交换

GFL 控制通常由电压测量估计同步角度，将 P/Q 目标换算为 dq 电流目标，再由电流闭环计算交流电压或调制指令。VSC 执行电压指令，实际电流由电路响应产生。

直流母线满足能量平衡。若 DC/DC 已负责稳压，网侧可主要承担 P/Q 跟踪；若由网侧调节 Vdc，就需要协调 d 轴有功请求。分析时要检查各环实际启用的增益和执行通道。

### 2.2 测量、状态估计与保护执行

传感器给出电压、电流等原始量，PLL 和 SoC 估算器由这些量生成状态估计。要形成保护，还需要决策和执行路径。

例如，SoC 显示值限制在 0–1，说明估算受到数值约束。只有进一步检查方向禁止、功率请求限制及电池实际响应，才能评价充放电联锁是否发挥作用。

### 2.3 仿真工具的分工

| 工具 | 可承担的职责 |
| --- | --- |
| Simulink | 信号连接、控制算法、离散状态、工况和日志。 |
| Simscape Electrical / Battery | 电气物理网络及电池等效动态。 |
| MATLAB | 参数初始化、控制实现、逐例配置、指标提取与判定。 |
| Python | 配置展开、流程编排、判定复核与报告。 |

具体职责由实现决定。例如，Python 可以只负责报告，MATLAB 也可以独立准备完整工况。

## 3. 模型精细程度与适用问题

### 3.1 行为模型、平均物理模型与开关模型

| 表示方式 | 保留什么 | 适合检查什么 |
| --- | --- | --- |
| 快速行为模型 | 用状态方程或近似响应表示功率、频率、母线和 SoC。 | 工况注入、控制逻辑、接口与批量流程。 |
| 三相平均物理模型 | 电池、母线、滤波器和电网耦合，变流器采用平均表示。 | 能量平衡、三相暂态、LCL 与控制相互作用。 |
| 开关模型 | 显式表示开关动作及相关电路动态。 | 开关纹波、调制和相应高频现象，范围仍取决于元件模型。 |

平均值 VSC 省略逐次 PWM 通断，仍可保留外接 LCL 的动态。行为模型若未读取物理网络测量，其输出也不能因位于同一张图中就视为该网络的响应。

### 3.2 按问题增加模型复杂度

一种逐步建模路线是：开环功率级 → 同步与电流闭环 → 电池和母线 → 约束与故障 → 自动化测试。它帮助逐层定位问题，不要求每一步都构建更精细的物理网络。

模型是否适用，应核对实际状态、耦合、输入激励与测量位置。硬件谐波、热设计、保护配合和并网认证需要各自的模型与证据。

### 3.3 数值设置也属于模型说明

仿真终点、连续求解步长、局部求解器、控制采样周期和开关周期分别控制不同过程。只有已启用的配置才决定实际执行；保存的备用值不能直接当作运行值。

## 4. 从读图到证据追踪

### 4.1 每个模块的四个检查点

1. 连接的是电能、门极驱动、物理测量还是普通数据？
2. 输入的顺序、单位、方向、RMS / 峰值口径是什么？
3. 参数来自哪个工作区、回调或测试覆盖项？
4. 输出参与闭环、执行限制，还是只作显示与记录？

### 4.2 从报告数字追到原始信号

通用追踪顺序为：需求 → 用例目标 → 参数映射 → 模型响应 → 日志 → 指标窗口 → 判定规则 → 报告。

例如，800 kW 目标对应的末段平均约为 799.98 kW，还要追问平均窗口、滤波、容差和暂态表现。变量名含 `abc` 不足以说明记录的是相电压，报告列名含“峰值”也不足以说明是否平滑或剔除切换窗口。

### 4.3 记录版本与学习结论的边界

模型版本、配置版本、指标规则、结果生成时间和笔记日期应分别记录。旧参数中的单位问题按具体实现保存；通用结论保留推导条件，避免把某次回归通过扩写为更大范围的性能保证。

## 5. 案例：分层 BESS 仿真模型

### 5.1 不同模型分别回答什么

以下案例来自 `grid-connected-bess-control-validation`，按 2026-11-28 核对的本地文件记录；文件均在该工程 `models/`。

| 模型 | 主要用途与边界 |
| --- | --- |
| `bess_phase1_grid_base.slx` | 理想直流源、平均 VSC、LCL 与电网；固定调制，无电流闭环。 |
| `bess_phase2_controlled.slx` | PLL、P/Q 换算与 dq 电流环；理想源仍钳位母线。 |
| `bess_phase3_battery_dcdc.slx` | 电池 RC、预设 PWM、SoC 估算与母线；SoC 只记录。 |
| `bess_phase4_protection.slx` | 电压故障、无功请求、参考限流和回算；SoC 尚未进入实际方向联锁。 |
| `bess_phase5_integrated.slx` | 独立 `Integrated_BESS` 行为模型做快速回归，未读取旁边物理网络传感器。 |
| `bess_final_coupled.slx` | 电池、平均 DC/DC、真实母线与交流网络双向耦合，加入 SoC 请求联锁。 |
| `bess_final_physical_validation.slx` | 将同一批用例映射到三相物理网络，VSC 与 DC/DC 仍为平均表示。 |

### 5.2 保存结果与资料来源

快速层与物理层 JSON 均标记模型基线 v0.5.0，各有 30 个用例通过，原始生成时间分别为 `2026-08-21T05:19:33Z` 和 `2026-08-21T05:26:58Z`。公开说明的文档版本为 v0.5.1，模型与结果基线仍为 v0.5.0。本次学习整理未重跑仿真。

- [案例工程说明](https://github.com/Henry-Don/grid-connected-bess-control-validation/blob/main/README.zh-CN.md)
- [案例技术说明](https://github.com/Henry-Don/grid-connected-bess-control-validation/blob/main/docs/project_technical_guide.zh-CN.md)
- [案例需求追踪矩阵](https://github.com/Henry-Don/grid-connected-bess-control-validation/blob/main/docs/requirements_traceability.zh-CN.md)

## 6. 相关笔记与章节索引

### 6.1 模型各部分的知识接口

- [Simulink 端口、参数与日志](../tools/simulink-ports-parameters-and-logging.md)
- [VSC 调制与 LCL 参数核算](../power-electronics/vsc-modulation-and-lcl-parameter-checks.md)
- [GFL 控制信号流与离散实现](../ibr-grid-integration/gfl-control-signal-flow-and-implementation.md)
- [电池 RC、DC/DC 与母线能量](battery-rc-dcdc-and-dc-link-energy.md)
- [故障电流分配与 anti-windup](../ibr-grid-integration/fault-current-priority-and-anti-windup.md)
- [配置驱动的仿真与报告](../verification-validation/configuration-driven-simulation-and-reporting.md)

### 6.2 基础与学习记录

- [BESS 功率、可用能量与放电时长](power-energy-duration-and-soc.md)
- [PCC 戴维南等效、短路比与电压变化](../power-systems/pcc-grid-equivalent-and-scr.md)
- [W48 建模、控制实现与自动验证](../weekly/2026/2026-week-48.md)
