# 项目一：并网 BESS 模型地图与拆解路线

本系列整理 `grid-connected-bess-control-validation` 的反向拆解学习：从能量链读到控制程序，再追踪测试配置和报告证据。学习材料覆盖 2026-10-08 起的阶段讲解及后续追问，整理日期为 2026-11-28。工程路径、参数和结果按整理时的本地保存版本核对。

## 1. 工程目标与阅读主线

### 1.1 从功率交换到可重复验证

工程的主线是让储能变流器按要求与电网交换功率，并用可重复的仿真检查响应。额定规模为 1 MW / 2 MWh，交流接口为 11 kV、50 Hz；具体阶段的功率目标、限值和模型用途另行定义。

```text
电池 ⇄ 双向 DC/DC ⇄ DC Link ⇄ VSC ⇄ LCL ⇄ PCC ⇄ 等效电网
                          ↑              ↓
                  调制与控制指令 ← 电压、电流等测量

用例配置 → 模型与参数 → 仿真日志 → 指标与判定 → 报告
```

先沿物理端口寻找能量去向，再沿箭头寻找测量、参考和控制输出。最后追问每一个报告数字来自哪份日志、哪段计算、哪个考核窗口。

### 1.2 四类软件分别承担什么

| 工具 | 在本工程中的职责 |
| --- | --- |
| Simulink | 连接信号、算法、离散状态、工况输入和日志。 |
| Simscape Electrical / Battery | 求解已连接的电气网络及电池等效动态。 |
| MATLAB | 初始化参数、实现控制算法、逐例配置模型、提取指标和判定。 |
| Python | 展开用例默认值、检查清单、启动快速批处理、复核指标并编排 HTML。 |

模型图上的物理网络、控制程序和报告流程共同构成工程。理解其中一层后，仍需确认它与另外两层的接口。

## 2. 阶段模型与证据边界

### 2.1 按问题选择模型

以下文件均位于工程的 `models/`。

| 模型 | 主要学习问题 | 需要保留的边界 |
| --- | --- | --- |
| `bess_phase1_grid_base.slx` | 理想直流源、平均值 VSC、LCL、电网和 PCC 测量怎样连接？ | 固定正弦调制，没有 PLL 和电流闭环；额定 1 MW 不等于正在跟踪 1 MW。 |
| `bess_phase2_controlled.slx` | PLL、P/Q 换算和 dq 电流 PI 怎样生成调制？ | 直流侧仍被理想源钳位，不能据此证明真实母线稳压。 |
| `bess_phase3_battery_dcdc.slx` | 电池 RC、预设 PWM、SoC 估算和母线怎样接入？ | DC/DC 占空比预设；SoC 只估算和记录。 |
| `bess_phase4_protection.slx` | 电压故障、电流优先级、无功请求与回算怎样配合？ | 外部测试脉冲与内部检测状态不同；SoC 尚未接入实际方向联锁。 |
| `bess_phase5_integrated.slx` | 怎样快速运行 30 个工况并导出结果？ | `Integrated_BESS` 为独立行为模型，未读取旁边物理网络的传感器。 |
| `bess_final_coupled.slx` | 电池、平均 DC/DC、真实 DC Link 与交流网络怎样双向耦合？ | 查看 SoC 联锁和能量路径；仍需逐项检查控制实现。 |
| `bess_final_physical_validation.slx` | 同一 TC01–TC30 清单怎样作用于三相物理网络？ | VSC 和 DC/DC 采用平均表示，结果对应这套模型和验收规则。 |

### 2.2 阶段编号与模型复杂度

阶段 5 的主要增量是工况、自动化和报告。它的快速行为模型用简化状态方程表示功率、母线、电池及 PLL 响应，适合检查逻辑与流程。详细三相物理耦合在最终验证模型中完成。

判断模型可信度时，应列出实际包含的状态、耦合和激励。平均值三相网络可以保留 LCL 与能量暂态，省略逐次 PWM 开关；快速行为模型又进一步简化了电气响应。硬件谐波、热设计、保护配合和并网认证需要各自的模型与证据。

### 2.3 已有结果的身份

本地快速层与物理层结果均记录 `project_version: v0.5.0`，各有 30 个用例通过。两份 JSON 的原始生成时间分别为 `2026-08-21T05:19:33Z` 和 `2026-08-21T05:26:58Z`。它们是学习时查阅的历史保存结果，本次整理没有重新运行仿真。

工程公开说明把文档发布版本列为 v0.5.1，模型与结果基线仍为 v0.5.0。学习日期、报告生成时间、文档版本和模型版本应分别记录。

## 3. 拆解时采用的检查方法

### 3.1 每到一个模块先问四件事

1. 它连接的是能量、门极驱动、测量还是普通数据？
2. 输入量的顺序、单位、参考方向和 RMS / 峰值口径是什么？
3. 参数从哪里来，保存的回调与当前测试脚本分别运行了什么？
4. 输出真正接到哪里，是否参与闭环、限制执行或只作记录？

例如，SoC 积分器的显示范围为 0–1，只说明估算输出受到数值约束。必须沿输出寻找 supervisor 和执行请求，才能判断是否禁止继续充放电。

### 3.2 从一个数字追到源头

以 TC01 的约 799.98 kW 为例，追踪顺序为：用例的 800 kW 目标 → 物理批处理的参数映射 → PCC 有功日志 → 周期平滑和末段平均 → JSON 指标 → MATLAB / Python 判定 → HTML 展示。

同理，变量名叫 `v_pcc_abc` 仍需核对传感器实际输出；本项目该日志记录 `[Vab,Vbc,Vca]`。报告列名叫“电流峰值”，还需核对是否经过平滑、是否剔除了故障切换窗口。

### 3.3 将基础原理与工程实例连接

此前的数学、电路和控制基础用于解释本工程的公式。项目系列保留阶段、文件、实际接线、参数差异和结果口径，基础笔记继续承载通用推导。项目中发现的旧参数问题应按具体文件记录，不能扩写成一般原理。

## 4. 相关笔记与章节索引

### 4.1 项目一专题阅读顺序

| 顺序 | 专题 | 回答的问题 |
| --- | --- | --- |
| 1 | 本篇模型地图 | 应该打开哪张模型，当前证据覆盖什么？ |
| 2 | [Simulink 端口、参数与日志](../tools/project01-simulink-parameters-and-signals.md) | 怎么读图，参数与测量如何进入程序？ |
| 3 | [并网功率级、调制与 LCL](../power-electronics/project01-grid-interface-and-lcl.md) | 电压、电流、滤波与电网参数是否自洽？ |
| 4 | [GFL 控制程序](../ibr-grid-integration/project01-gfl-control-implementation.md) | PLL 和电流 PI 每拍怎样计算？ |
| 5 | [电池、DC/DC 与直流母线](project01-battery-dcdc-and-dc-link.md) | 充放电、SoC 与母线能量怎样联系？ |
| 6 | [故障限流、无功支撑与恢复](../ibr-grid-integration/project01-fault-current-limits-and-recovery.md) | 控制请求怎样在约束下执行？ |
| 7 | [用例、批处理与报告证据](../verification-validation/project01-test-cases-and-report-pipeline.md) | 怎样从 YAML 追到可解释的验收结论？ |

### 4.2 基础知识与学习记录

- [BESS 功率、可用能量与放电时长](power-energy-duration-and-soc.md)
- [Clarke 与 Park 坐标变换](../foundations/electrical-engineering/clarke-and-park-transformations.md)
- [PCC 戴维南等效、短路比与电压变化](../power-systems/pcc-grid-equivalent-and-scr.md)
- [W48 项目拆解记录](../weekly/2026/2026-week-48.md)

### 4.3 工程资料入口

- [项目说明](https://github.com/Henry-Don/grid-connected-bess-control-validation/blob/main/README.zh-CN.md)
- [工程技术说明](https://github.com/Henry-Don/grid-connected-bess-control-validation/blob/main/docs/project_technical_guide.zh-CN.md)
- [需求追踪矩阵](https://github.com/Henry-Don/grid-connected-bess-control-validation/blob/main/docs/requirements_traceability.zh-CN.md)

这些链接提供工程导航；本系列中的阶段判断按 2026-11-28 核对的本地文件记录。
