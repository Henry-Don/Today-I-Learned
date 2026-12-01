# 负序控制、相电流约束与 IBR 不平衡响应

本文公式中的 V、I 为每相基波 RMS 序相量简记，序排列 `[0,1,2]`，电流取变流器向网络注入为正。空间矢量另用峰值尺度，不与 RMS 序相量直接混用。控制设计、参数辨识和动态验证仍属后续工作。

## 1. 正负序空间矢量与同步 dq

### 1.1 正序在正向旋转坐标系中为直流

幅值不变型 Clarke 的复空间矢量定义为 $v_{\alpha\beta}=v_\alpha+jv_\beta$，正序空间矢量可写作 $A_+e^{j\omega t}$。Park 变换采用 $v_{dq}=v_{\alpha\beta}e^{-j\theta}$，理想同步角 $\theta=\omega t$，则

$$
v_{dq}^{+}=A_+e^{j\omega t}e^{-j\omega t}=A_+.
$$

这里 $A_+$ 是空间矢量复幅值，不是未经缩放的 RMS 序相量。按幅值不变型 Clarke、余弦 RMS 相量约定，有 $A_+=\sqrt2V_1$；若使用相应峰值基准，pu 数值可一致。

### 1.2 负序为何表现为二倍频

负序空间矢量写作 $A_-e^{-j\omega t}$（上述约定下 $A_-=\sqrt2V_2^*$）。在正向 dq 坐标中：

$$
v_{dq}^{-}=A_-e^{-j\omega t}e^{-j\omega t}=A_-e^{-j2\omega t}.
$$

相对角速度是 $-\omega-(+\omega)=-2\omega$。类似两物体反向等速运动时相对速度翻倍。50 Hz 负序的各相仍为 50 Hz，而正序 dq 中表现为 100 Hz 振荡；不能混淆相量基波频率、空间矢量旋转方向和坐标系中的相对频率。

### 1.3 解析波形与 SRF-PLL

忽略零序（Clarke 的 $\alpha\beta$ 平面本身不包含零序）：

$$
v_{dq}=A_++A_-e^{-j2\omega t}.
$$

当 $A_+=1,A_-=0.2$（协调 pu 约定）时：

$$
v_d=1+0.2\cos(2\omega t),\qquad v_q=-0.2\sin(2\omega t).
$$

50 Hz 时振荡周期为 10 ms。此例为理想准确同步角下的解析曲线。普通 SRF-PLL 试图调节 $v_q\to0$，负序导致的 100 Hz 项可能干扰角度与频率估计；实际幅值取决于 PLL 带宽、滤波及闭环动态。

### 1.4 双同步旋转坐标系与序提取

正序坐标乘 $e^{-j\omega t}$，负序坐标乘 $e^{j\omega t}$：

$$
v_{dq,+}=A_++A_-e^{-j2\omega t},\qquad v_{dq,-}=A_-+A_+e^{j2\omega t}.
$$

分离对应序后，各自为直流。但仅做两次 Park 变换并不自动完成序分离；仍须处理交叉二倍频项。课程提及 DDSRF-PLL、双序电流环、DSOGI 序提取和静止坐标系谐振控制作为方法入口，未完成这些算法的设计或稳定性证明。

## 2. 负序电流目标与最大相约束

### 2.1 目标一：保持三相电流平衡

令负序电流参考 $I_{2,\mathrm{ref}}=0$，若 $I_0=0$ 且跟踪理想，则三相基波电流为正序平衡。优点是三相基波 RMS 幅值一致；代价可能是保留 $V_2I_1$ 造成的二倍频功率，需要 DC-link 或其他能量环节缓冲。本文用 ref 下标标记参考值，上标星号保留表示复共轭。

### 2.2 目标二：消除二倍频有功波动

无零序功率贡献、基波稳态相量模型下，令

$$
V_1I_2+V_2I_1=0\quad\Rightarrow\quad \boxed{I_{2,\mathrm{ref}}=-\frac{V_2}{V_1}I_1},\quad V_1\ne0.
$$

注意这里是 RMS 序相量定义下的复数关系，不要随意加共轭，或直接用于另一种空间矢量约定。若 $V_1$ 很小，该表达可能失去可行性，需要限流和不同策略。

案例 $V_1=1,V_2=0.2,I_1=1$，取 $I_2=-0.2$，有 $V_1I_2+V_2I_1=0$。但平均有功 pu 为

$$
P=\Re(V_1I_1^*+V_2I_2^*)=1-0.04=0.96.
$$

若要同时维持 1 pu 平均有功，还须重新协调正序电流参考，并检查最大相电流及调制限制。不存在“一条负序参考公式自动满足所有控制目标”的结论。

### 2.3 最大单相电流与总体 RMS 不是同一个指标

三相三线制理想端口 $I_0=0$：

$$
I_a=I_1+I_2,\quad I_b=a^2I_1+aI_2,\quad I_c=aI_1+a^2I_2.
$$

由三角不等式：

$$
\boxed{\max(|I_a|,|I_b|,|I_c|)\le|I_1|+|I_2|}.
$$

而利用 $F^HF=3I$ 得

$$
\sqrt{\frac{|I_a|^2+|I_b|^2+|I_c|^2}{3}}=\sqrt{|I_1|^2+|I_2|^2}.
$$

后者是三相 RMS 的均方根，并非最大单相 RMS。$|I_1|=1,|I_2|=0.3$ 时总体约 1.044 pu，但相位合适时某相可达 1.3 pu。不能只依赖正序 dq 电流圆或总体均方值进行保护。

### 2.4 解析扫描：负序幅值及角度扫描

设 $I_1=1\angle0$，$I_2=r e^{j\theta}$，$I_0=0$，则

$$
\begin{aligned}
|I_a|&=\sqrt{1+r^2+2r\cos\theta},\\
|I_b|&=\sqrt{1+r^2+2r\cos(\theta-120^\circ)},\\
|I_c|&=\sqrt{1+r^2+2r\cos(\theta+120^\circ)}.
\end{aligned}
$$

扫描 $r=0\ldots0.6$ pu，$\theta=0\ldots360^\circ$。示例 $r=0.3,\theta=0$ 得 A 相 1.3 pu，B/C 相各 $\sqrt{0.79}\approx0.888819$ pu，总体 1.044031 pu。与本例 1.25 pu 最大单相 RMS 限值比较，A 相超限，但总体均方值没有超限。限值是课堂假设，不是实测保护动作阈值。

严格基波约束：

$$
\boxed{\max(|I_a|,|I_b|,|I_c|)\le I_{max}}.
$$

开关级模型还需检查各相瞬时峰值、开关纹波和保护动作，不能用基波 RMS 直接代替。

### 2.5 多目标控制的研究级抽象

实际可能需要维持平均 P、Q，消除功率纹波、平衡电流、提供正负序电压支撑、限制各相电流和母线电压。目标可能冲突。

教学示意（各量及权重须单位协调）：

$$
\min_{I_1,I_2} J=w_P(P-P^*)^2+w_Q(Q-Q^*)^2+w_r|\hat P_2|^2+w_n|I_2|^2
$$

约束包括 $\max(|I_a|,|I_b|,|I_c|)\le I_{max}$、$V_{dc,min}\le V_{dc}\le V_{dc,max}$，以及调制能力。仅为优化问题结构，不是已设计完成、已证明稳定或已验证的在线算法。实际 FRT 的优先级应由设备与并网要求明确。

## 3. 受控故障电流与 SCR 边界

### 3.1 传统电源的短路电流与变流器不是同一模型

同步电源的简化初始故障模型可写 $I_{fault}=E/Z_{th}$，如 $E=1,Z_{th}=j0.2$ 得 5 pu；详细同步机还涉及次暂态、暂态、稳态及直流偏移。

IBR/PCS 具有主动控制、调制与限流：

```text
P/Q reference -> 外环 / PLL / 电压控制 -> 电流参考
 -> Current limiter -> 电流环 -> PWM + 功率桥 -> Filter + Grid
```

教学设置 PCS 1.25 MVA，以 1 MVA 基准得到额定电压下示例 $I_{max}=1.25$ pu（约 65.608 A 的 11 kV 侧等效 RMS 电流）。外部电网计算 5 pu 不意味着 PCS 输出 5 pu。变流器的实际故障电流由算法、器件、保护与控制模式共同决定；不能把固定阻抗源模型不加说明地套给所有 GFL/GFM。

### 3.2 为什么 SCR 不能决定单相接地电流

在本课基准与简化工频正序短路模型中，SCR=5 对应 $|Z_1|=0.2$ pu。但

$$
I_a=\frac{3E_1}{Z_1+Z_2+Z_0+3Z_f}
$$

还依赖负序、零序、故障阻抗和接地结构。相同 SCR 不意味着不平衡故障响应相同。

课堂交互扫描固定 $Z_1=Z_2=j0.2$、$E_1=1$，令 $Z_0=jX_0$，$Z_f=0$：

$$
|I_{SLG}|=\frac3{0.4+X_0},\qquad |I_{3PH}|=5.
$$

| $X_0$ pu | SLG 电流幅值 pu | 3PH 电流幅值 pu |
|---:|---:|---:|
| 0.05 | 6.6667 | 5 |
| 0.2 | 5 | 5 |
| 0.5 | 3.3333 | 5 |
| 1.0 | 2.1429 | 5 |
| 2.0 | 1.25 | 5 |

只改变零序时，SCR 及三相短路结果保持不变；$X_0<0.2$ 时本例 SLG 大于 3PH。真实接地网络可能具有电阻、电容等，不限于这一纯感性扫描。

### 3.3 IBR 负序响应和保护

可能的控制策略包括正序无功电流支撑、负序电流注入、维持三相电流平衡，以及电流受限时削减有功/无功。选择会影响 PCC 电压、保护装置可见的序电流、半导体应力和故障清除后的恢复。不应把所有 GFL 或 GFM 归为相同序电流特性；具体响应取决于控制设计和适用接入要求。

## 4. 序耦合与周期稳定性研究入口

### 4.1 三种坐标变换与自然模态的区别

| 变换 | 典型输入 | 核心用途 |
|---|---|---|
| Fortescue | 同一频率的三相复相量 | 正序、负序、零序分解 |
| Clarke | 瞬时 abc 实数信号 | 静止 $\alpha\beta0$ 坐标 |
| Park | 瞬时静止坐标信号 | 同步旋转 dq(0) 坐标 |
| 动态特征向量变换 | 状态向量 | 分解自然模态（若条件允许） |

序分量不等于 dq 分量，也不一定是状态空间自然模态。具有循环对称性的工频阻抗矩阵可由 Fortescue 对角化，但这不是对任意受控动态系统的稳定性证明。

### 4.2 一般 IBR 序耦合模型

PLL、外环、限流、调制、坐标及网络不对称可能导致序间耦合。研究级示意：

$$
\begin{bmatrix}\Delta V_1\\\Delta V_2\end{bmatrix}=
\begin{bmatrix}Z_{11}(s)&Z_{12}(s)\\Z_{21}(s)&Z_{22}(s)\end{bmatrix}
\begin{bmatrix}\Delta I_1\\\Delta I_2\end{bmatrix}.
$$

非对角元素描述序间相互影响。具体阻抗模型需先定义同步坐标、参考方向、扰动频率与镜像频率的对应关系，不能直接把这类小信号动态阻抗当作三个互不相关的工频序阻抗。课程未完成通用序阻抗辨识、广义 Nyquist 或镜像频率推导。

### 4.3 为什么不平衡运行点可能是一条周期轨迹

平衡 dq 稳态常为常量，适当线性化可得 $\Delta\dot x=A\Delta x$，再以 $\lambda_i(A)$ 判断局部稳定性。不平衡时 dq 中可能持续出现二倍频，稳态可能为周期轨迹。沿该轨迹线性化：

$$
\boxed{\Delta\dot x=A(t)\Delta x},\qquad A(t+T_p)=A(t).
$$

固定时刻 $A(t)$ 的特征值不足以完整判断周期时变系统稳定性。$T_p$ 必须取所建线性化系统的真实周期，不能不经验证直接指定为 10 ms。

### 4.4 Floquet 单周期传播矩阵

对周期线性扰动系统，基本状态转移矩阵满足

$$
\dot\Phi(t,0)=A(t)\Phi(t,0),\qquad \Phi(0,0)=I.
$$

定义单周期状态转移矩阵（Monodromy Matrix）：

$$
\boxed{M=\Phi(T_p,0)}.
$$

其特征值 $\mu_i=\lambda_i(M)$ 称为 Floquet Multipliers。对于该周期线性系统，全部 $|\mu_i|<1$ 则零扰动解指数稳定（系数满足相应周期性及正则性条件）。这与每周期状态递推的单位圆判据联系紧密，但对象是周期时变系统，而非通常的 LTI 采样离散化。

对自治非线性极限环的轨道稳定性问题，可能存在沿轨道的平凡单位乘子，需另作横向稳定性分析；不把该问题与本课周期线性零扰动判据混淆。该段为判据适用范围的整理说明。

### 4.5 进一步研究专题（未完成一般证明或设计）

DDSRF/DSOGI 序提取及控制器设计、负序电压支撑、限流与非线性混合系统、动态 dq/序阻抗模型、镜像频率耦合、广义 Nyquist、Harmonic State Space、Harmonic Transfer Function、Floquet 稳定性与 EMT 数值验证。课堂只建立研究入口，不宣称已完成完整算法、证明或合规测试。

## 5. 相关笔记与章节索引

### 5.1 基础、功率与验证

- [对称分量与接地](../power-systems/symmetrical-components-zero-sequence-and-grounding.md)
- [经典不平衡故障计算](../power-systems/unbalanced-fault-sequence-networks.md)
- [PLL 与 SRF-PLL](pll-and-srf-pll.md)
- [不平衡功率与母线纹波](../power-electronics/unbalanced-power-and-dc-link-ripple.md)
- [故障电流优先级与 anti-windup](fault-current-priority-and-anti-windup.md)
- [序测量与 FRT 测试](../verification-validation/unbalanced-fault-measurement-and-frt-tests.md)
- [状态空间、特征值与自然模态](../foundations/control/state-space-eigenvalues-and-modes.md)
- [频域稳定性与阻抗分析接口](frequency-domain-stability-and-impedance-interfaces.md)

### 5.2 参考与研究边界

IBR 负序响应与保护的关联可进一步参阅 [PNNL-36069 报告](https://www.pnnl.gov/publications/impact-inverter-based-resources-grid-protection-review-negative-sequence-current)。本篇只建立控制与周期稳定性研究入口，未完成双序控制器、动态阻抗辨识或 Floquet 数值验证。
