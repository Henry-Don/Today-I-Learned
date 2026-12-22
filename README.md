# Today I Learned

面向 BESS、IBR、电力系统、变流器控制与模型验证的长期工程学习笔记。

本仓库以 BESS 和新能源并网为主要应用场景，围绕三条相互连接的能力主线组织内容：

- Power Systems
- Power Electronics and Converter Controls
- Engineering Automation and Model Validation

电池基础、EMS/PPC/SCADA、澳洲并网规则和工程软件分别作为系统知识、应用扩展、本地规则层和实现工具。仓库不按热门行业平均分配篇幅，而按这条技术主线积累可复用知识。

## Learning Map

| 学习层 | 目录 | 主要内容 |
| --- | --- | --- |
| 1 | [Foundations](foundations/README.md) | 数学、电路、信号与系统、控制基础 |
| 2 | [Power Systems](power-systems/README.md) | 潮流、短路、稳定性、保护、系统强度与网络阻抗 |
| 3 | [Power Electronics](power-electronics/README.md) | 功率器件约束、变流器、滤波器、调制与控制 |
| 4 | [BESS](bess/README.md) | Battery/BMS 基础、PCS、PPC、EMS、SCADA 与电站系统 |
| 5 | [IBR and Grid Integration](ibr-grid-integration/README.md) | GFL/GFM、PLL、弱电网、限流、频率扫描与控制交互 |
| 6 | [Australia Grid Connection](australia-grid-connection/README.md) | NEM、NER、GPS、模型提交与验收、测试与合规 |
| 7 | [Verification and Validation](verification-validation/README.md) | V 模型、需求追踪、回归测试、RMS/EMT 对比、HIL 与故障诊断 |

支撑内容：

- [Tools](tools/README.md)：MATLAB、Python、PSCAD、PSS®E、PowerFactory 与 HIL 工作流
- [Papers](papers/README.md)：论文与行业资料的结构化阅读记录
- [Experiments](experiments/README.md)：用于验证单一概念的小型可复现实验
- [Weekly TIL](weekly/README.md)：每周新理解、误区与下一步问题

## Current Notes

- [不平衡故障序网络与解析计算](power-systems/unbalanced-fault-sequence-networks.md)
- [负序控制与 IBR 不平衡响应](ibr-grid-integration/negative-sequence-control-and-unbalanced-response.md)
- [不平衡功率与直流母线纹波](power-electronics/unbalanced-power-and-dc-link-ripple.md)
- [序测量与 FRT 测试](verification-validation/unbalanced-fault-measurement-and-frt-tests.md)
- [2026-W49：对称分量、不平衡故障与 BESS 响应](weekly/2026/2026-week-49.md)
- [2026-W50：小信号分析与非线性系统线性化](weekly/2026/2026-week-50.md)
- [2026-W51：小信号线性化的课后追问与重讲](weekly/2026/2026-week-51.md)
- [2026-W52：小信号模态与工程验证回顾](weekly/2026/2026-week-52.md)

- [三角函数与复数](foundations/mathematics/trigonometry-and-complex-numbers.md)
- [矩阵与坐标变换](foundations/mathematics/matrices-and-coordinate-transformations.md)
- [微分方程与动态系统基础](foundations/mathematics/differential-equations-and-dynamic-systems.md)
- [Laplace 变换与传递函数](foundations/mathematics/laplace-transform-and-transfer-functions.md)
- [极点、零点、带宽与稳态误差](foundations/control/poles-zeros-bandwidth-and-steady-state-error.md)
- [控制系统频域分析：Bode、反馈与稳定裕度](foundations/control/control-frequency-domain-analysis.md)
- [状态空间、特征值与自然模态](foundations/control/state-space-eigenvalues-and-modes.md)
- [状态反馈、PI 增广与小信号稳定性](foundations/control/state-space-feedback-and-small-signal-stability.md)
- [非线性系统的小信号线性化](foundations/control/nonlinear-small-signal-linearization.md)
- [正弦稳态与相量](foundations/electrical-engineering/sinusoidal-steady-state-and-phasors.md)
- [复功率与 BESS PCS 的 P-Q 能力](foundations/electrical-engineering/complex-power.md)
- [Clarke 与 Park 坐标变换](foundations/electrical-engineering/clarke-and-park-transformations.md)
- [并网变流器电流动态](power-electronics/converter-current-dynamics.md)
- [LCL 谐振、模态形状与能量稳定性](power-electronics/lcl-resonance-modal-stability.md)
- [平均值 VSC 调制、电压口径与 LCL 参数核算](power-electronics/vsc-modulation-and-lcl-parameter-checks.md)
- [恒功率负载与 Boost 变流器的工作点线性化](power-electronics/dc-converter-and-cpl-linearization.md)
- [PI 电流环频域设计、时延与级联控制](power-electronics/current-loop-frequency-domain-design.md)
- [对称分量、零序与接地](power-systems/symmetrical-components-zero-sequence-and-grounding.md)
- [三相标幺基准、阻抗换算与变压器](power-systems/three-phase-per-unit-and-transformer-bases.md)
- [PCC 戴维南等效、短路比与电压变化](power-systems/pcc-grid-equivalent-and-scr.md)
- [BESS 功率、可用能量与放电时长](bess/power-energy-duration-and-soc.md)
- [并网 BESS 模型架构、精细程度与读图方法](bess/bess-model-architecture-and-fidelity.md)
- [电池 RC、双向 DC/DC 与直流母线能量](bess/battery-rc-dcdc-and-dc-link-energy.md)
- [PLL 与 SRF-PLL](ibr-grid-integration/pll-and-srf-pll.md)
- [GFL 控制信号流与离散实现](ibr-grid-integration/gfl-control-signal-flow-and-implementation.md)
- [故障电流优先级、无功支撑与 Anti-windup](ibr-grid-integration/fault-current-priority-and-anti-windup.md)
- [频域稳定性与阻抗分析接口](ibr-grid-integration/frequency-domain-stability-and-impedance-interfaces.md)
- [2026-W37：三角、复数、相量与复功率](weekly/2026/2026-week-37.md)
- [2026-W38：坐标变换与变流器电流动态](weekly/2026/2026-week-38.md)
- [2026-W39：Laplace、极点零点与 PI 基础](weekly/2026/2026-week-39.md)
- [2026-W40：三角复数、坐标变换与并网控制回顾](weekly/2026/2026-week-40.md)
- [2026-W41：并网接口、频率响应与 PI 回顾](weekly/2026/2026-week-41.md)
- [2026-W42：控制频域分析、Bode 与控制环设计](weekly/2026/2026-week-42.md)
- [2026-W43：状态空间、特征值与 LCL 模态稳定性](weekly/2026/2026-week-43.md)
- [2026-W44：状态空间与自然模态回顾](weekly/2026/2026-week-44.md)
- [2026-W45：数值计算、数字控制与仿真验证](weekly/2026/2026-week-45.md)
- [2026-W46：测量链、ADC 与噪声](weekly/2026/2026-week-46.md)
- [2026-W47：三相功率、标幺值与 BESS 短路比](weekly/2026/2026-week-47.md)
- [2026-W48：并网 BESS 建模、控制实现与自动验证](weekly/2026/2026-week-48.md)
- [数值积分、误差与求解器稳定性](foundations/mathematics/numerical-integration-and-solver-stability.md)
- [采样、混叠与精确 ZOH 离散系统](foundations/control/sampling-zoh-and-discrete-time-systems.md)
- [数字 PI、零阶保持与控制执行时序](power-electronics/digital-pi-zoh-and-control-timing.md)
- [测量噪声、ADC 量化与采样抖动](foundations/electrical-engineering/measurement-noise-quantization-and-jitter.md)
- [Simulink 模型层级、求解器与 PI-RL 实验计划](tools/simulink-model-levels-solvers-and-experiment-plan.md)
- [Simulink 与 Simscape：端口、参数初始化和测量日志](tools/simulink-ports-parameters-and-logging.md)
- [仿真可信度、数值收敛与测试判据](verification-validation/simulation-credibility-and-test-criteria.md)
- [小信号模型验证](verification-validation/small-signal-model-validation.md)
- [配置驱动的仿真测试、指标复核与报告证据链](verification-validation/configuration-driven-simulation-and-reporting.md)

## Repository Structure

```text
Today-I-Learned/
├── foundations/
│   ├── mathematics/
│   ├── control/
│   └── electrical-engineering/
├── power-systems/
├── power-electronics/
├── bess/
├── ibr-grid-integration/
├── australia-grid-connection/
├── verification-validation/
├── tools/
├── papers/
├── experiments/
└── weekly/
    └── 2026/
```

只有在确有内容时才增加下一层目录，避免用大量空目录代替知识。完整的软件、仿真模型、依赖、测试和发布版本放在独立工程仓库；这里保存原理、推导、实验结论以及到工程项目的索引。

## Writing Conventions

- 虚数单位写作 $j$，避免与电流符号 $i$ 混淆。
- 瞬时量使用小写，例如 $v(t)$ 和 $i(t)$；相量使用带下划线的大写，例如 $\underline{V}$ 和 $\underline{I}$。
- 除非另有说明，相量采用 RMS 值，正弦稳态采用余弦参考。
- 复功率采用被动符号约定：$\underline{S}=\underline{V}\underline{I}^{*}=P+jQ$。
- 理论笔记至少说明定义、推导、工程意义、适用条件、符号约定、常见误区和相关主题。
- 工程学习笔记按可复用的知识主题归类；具体工程放在案例小节，注明配置、实现差异和结果边界。
- 公式使用 GitHub 支持的数学语法；避免不受支持的宏，并让行内公式与中文标点之间保留空格。
