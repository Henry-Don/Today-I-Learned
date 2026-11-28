# IBR and Grid Integration

这一层是仓库的核心深度之一，连接变流器控制、电力系统稳定性和 BESS 并网工程。

## Grid Following

- GFL 为何依赖 PLL
- [PLL、SRF-PLL 与 PCC 电压反馈](pll-and-srf-pll.md)
- dq 电流控制、P/Q 与 DC-link 外环
- 电流源外特性、限流和故障恢复

## Grid Forming

- 电压源外特性
- P-f 与 Q-V droop
- VSG、matching control 与 virtual oscillator 基础
- 虚拟惯量与虚拟阻抗
- 黑启动、孤岛运行和并联功率分配
- current limiting 与故障后控制恢复

## Stability and Interaction

- [SCR、PCC 电压与系统强度](../power-systems/pcc-grid-equivalent-and-scr.md)
- 相位跳变、电压/频率扰动与 FRT
- GFL/GFM 混合运行与多机交互
- 正负序电流优先策略
- protection-quality fault current
- impedance-based stability
- [频域稳定性、灵敏度与阻抗矩阵接口](frequency-domain-stability-and-impedance-interfaces.md)
- frequency scanning
- 多厂商控制交互

## Project Notes

- [项目一：SRF-PLL、dq 电流环与 GFL 控制程序](project01-gfl-control-implementation.md)
- [项目一：故障检测、限流优先级、无功支撑与恢复](project01-fault-current-limits-and-recovery.md)
- [项目一模型地图与其他专题](../bess/project01-model-map-and-learning-route.md)
