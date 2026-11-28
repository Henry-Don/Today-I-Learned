# 项目一：Simulink 端口、参数初始化与测量日志

围绕并网 BESS 的实际模型，建立从物理端口到工作区参数、算法接口和日志的读图方法。模型阶段与阅读路线见[项目一总览](../bess/project01-model-map-and-learning-route.md)。

## 1. 先分清连接的含义

### 1.1 物理端口与信号箭头

本工程中蓝色连接通常属于电气物理网络，浅红线通常为 Simscape 物理信号，黑色箭头通常为 Simulink 数据。颜色只辅助阅读，判断应以端口类型、方向和实际连接点为准。DC/DC 的 `G` 是特殊门极接口，需按模块定义读取。

同一节点可用多条折线画出；理想导线连接的节点电位相同。两条线在图上交叉，还需检查是否真正形成分支。VSC 的 `~` 为三相组合端口，一根图示连接可表示三相网络。

### 1.2 Mux、物理信号转换与日志

| 模块 | 作用 | 阅读时的重点 |
| --- | --- | --- |
| `Mux` / `Demux` | 按顺序组合或拆分信号。 | Mux 不做加法；检查维度和排列。 |
| `PS-Simulink Converter` | 将物理测量信号转为 Simulink 数据。 | 检查转换后的单位。 |
| `Simulink-PS Converter` | 将数据指令转为物理信号。 | 区分调制、门极驱动和能量端口。 |
| `Scope` | 显示波形。 | 检查横轴时间、纵轴单位及信号来源。 |
| `To Workspace` | 将日志送到工作区或仿真输出对象。 | `out.v_dc_V` 是一份仿真记录；持久保存到磁盘需额外写文件。 |

### 1.3 Solver Configuration 与几种时间

`Solver_Config` 为所属 Simscape 物理网络提供初始化和求解配置，`f(x)=0` 图标提示其求解网络方程的角色。它与 Simulink 全局求解器设置处于不同层次。

阶段 1 保存的 `UseLocalSolver=off`。参数中虽保留 `LocalSolverSampleTime=0.001` s，局部求解器关闭时该时间未启用。不能看到这个数就认定全模型每 1 ms 执行一次。

| 时间 | 本项目例子 | 决定什么 |
| --- | --- | --- |
| 仿真终点 | 阶段 1 为 0.20 s | 一次仿真持续到何时。 |
| 求解步长 | 查看全局及已启用的局部设置 | 方程按怎样的数值步进求解。 |
| 控制采样周期 | 阶段 2 为 50 μs | 控制状态何时更新。 |
| 开关周期 | 阶段 3 为 0.5 ms | 预设 PWM 门极何时切换。 |

## 2. 参数脚本怎样作用于模型

### 2.1 执行、解析与单位

执行 `init_phase1.m` 中的 `L1_H = 2e-3;` 后，相应工作区才有变量。电感模块参数栏写 `L1_H`，单位选 H，解析后得到 2 mH。参数栏也可直接写 `0.002`。

打开脚本、将目录加入搜索路径和执行脚本是三个动作。手动关联时先运行初始化，再确认模块引用的是变量名，无需写引号或赋值语句。

两个脚本向同一工作区写同名变量时，后执行的赋值覆盖先前值。变量解析还涉及基础工作区、模型工作区或数据字典；普通函数的局部变量不会自动发布到基础工作区。

### 2.2 回调与测试入口要一起读

自动初始化可通过 `Model Properties → Callbacks → InitFcn` 指定脚本。阶段 1 保存的回调为 `init_phase1;`，要求脚本可在 MATLAB 搜索路径上找到。

阶段 2 保存的回调仍是 `init_phase1;`，其测试入口会先显式运行 `init_phase2.m`；后者开头又调用 `init_phase1`。因此“打开阶段 2 模型”与“通过阶段 2 测试脚本初始化并运行”需要分别检查。

在工程根目录准备阶段 2 阅读环境，可使用：

```matlab
addpath('scripts');
addpath('models');
run('scripts/init_phase2.m');
open_system('bess_phase2_controlled');
```

这些命令用于打开和检查模型。实际测试还会使用 `SimulationInput` 覆盖工况参数。

### 2.3 脚本里有变量不代表模块使用了它

阶段 1 的 `Grid_11kV` 用 `S_sc_grid_VA=50e6` 和 `X_R_grid=15` 定义电网等效。脚本同时保存 `R_grid_Ohm=0.05`、`L_grid_H=1e-3`，但这张模型未引用后两者。

`P_rated_W=1e6` 被 PCC 测量模块的额定功率栏引用，当前输出选择 SI，未启用其标幺换算。开环固定调制也没有接收 1 MW 跟踪目标。判断参数作用，应追到模块的当前选项和实际引用。

## 3. 测量与控制接口

### 3.1 PCC 日志的实际内容

| 日志 | 记录量 |
| --- | --- |
| `v_pcc_abc` | 三条瞬时线电压 `[Vab,Vbc,Vca]`。 |
| `i_pcc_abc` | 三相瞬时电流。 |
| `p_pcc_W`、`q_pcc_var` | 三相总有功、无功，需同时检查传感器方向和项目约定。 |

测量通常沿“传感器 → PS2SL → Scope / Log”传递。线电压不能直接当相对中性点电压送入原有相电压 Clarke 公式；本项目控制程序先做去零序相电压重构。

### 3.2 阶段 2 的十个输入与九个输出

`Grid_Following_Control` 使用 `phase2_control_l2.m`，输入 Mux 的六组信号合计十个值：

```text
[Vab,Vbc,Vca, Ia,Ib,Ic, Vdc, P_ref,Q_ref,Vdc_ref]
```

输出九个值按 `[3 1 1 1 1 1 1]` 拆分：

```text
[mA,mB,mC, theta,omega,id,iq,idRef,iqRef]
```

`mabc` 经 `Modulation_PS` 接回 VSC，并保留日志。其余值用于诊断，四个 dq 电流量通过 `DQ_Diagnostics_Mux` 合并。`PLL_Frequency_Log` 的原始单位是 rad/s，换算 Hz 用 $f=\omega/(2\pi)$。

### 3.3 DWork 输出与本拍计算

阶段 2 接口的 `Outputs` 读取已保存的 DWork，`Update` 根据本拍输入计算下一份状态。输出因此具有一拍延迟，可打断直接代数环，也会引入实际离散延迟。

阅读最终平均 DC/DC 程序时同样要检查这两部分：`raw` 和 `current` 是更新中的计算量，真实输出来自 DWork。只看变量名或注释，不能判断本拍送给受控源的值。

## 4. 从波形到指标

### 4.1 均方根与时间窗口

对均匀采样、包含整数个稳态周期的信号，可用

$$
x_{\mathrm{rms}}=\sqrt{\frac1N\sum_{k=1}^{N}x_k^2}.
$$

阶段 1 smoke test 取最后约 20% 的样点，检查数据有限、三相幅值大致平衡及基本量级。样点比例不保证恰好覆盖整数个稳态周期。变步长输出用于严谨时间平均时，应使用时间加权积分或均匀重采样。

### 4.2 三种常见读图误判

1. 将线电压瞬时峰值与 11 kV 线电压 RMS 直接比较，误以为过压。
2. 将预设故障脉冲日志当作电压测量触发的内部检测状态。
3. 将 Scope 中的信号、工作区记录与已写盘的结果文件视为同一份证据。

每次检查先记录信号源、单位、处理方法和窗口，再解释数值。

## 5. 相关笔记与章节索引

### 5.1 项目接口

- [项目一模型地图与拆解路线](../bess/project01-model-map-and-learning-route.md)
- [控制器的逐拍计算](../ibr-grid-integration/project01-gfl-control-implementation.md#2-阶段-2-的数据与执行顺序)
- [用例配置到 HTML 报告](../verification-validation/project01-test-cases-and-report-pipeline.md#2-从-yaml-到-matlab-仿真)

### 5.2 基础知识接口

- [Simulink 模型层级、求解器与 PI-RL 实验计划](simulink-model-levels-solvers-and-experiment-plan.md)
- [数字 PI、零阶保持与控制执行时序](../power-electronics/digital-pi-zoh-and-control-timing.md)
- [仿真可信度、数值收敛与测试判据](../verification-validation/simulation-credibility-and-test-criteria.md)
