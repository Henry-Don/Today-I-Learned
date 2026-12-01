# 不平衡三相功率、序交叉项与直流母线纹波

本文采用 ABC 正相序、余弦参考、每相基波 RMS 复相量，公式中的 V、I 为相量简记。电流从变流器注入网络为正，P/Q 表示同方向注入；其他端口方向须相应调整。Fortescue 矩阵与序排列见[对称分量专题](../power-systems/symmetrical-components-zero-sequence-and-grounding.md)。

## 1. 平均复功率与瞬时二倍频功率

### 1.1 从单相瞬时功率到三相总功率

对基波 RMS 相量，任意相 $k\in\{a,b,c\}$ 的瞬时电压、电流为

$$
v_k(t)=\sqrt2\Re\{V_ke^{j\omega t}\},\qquad i_k(t)=\sqrt2\Re\{I_ke^{j\omega t}\}.
$$

应用 $2\Re(x)\Re(y)=\Re(xy^*)+\Re(xy)$，得到

$$
v_ki_k=\Re\{V_kI_k^*\}+\Re\{V_kI_ke^{j2\omega t}\}.
$$

三相相加：

$$
p(t)=\Re\left\{\sum_kV_kI_k^*\right\}+\Re\left\{e^{j2\omega t}\sum_kV_kI_k\right\}.
$$

平衡正序下，二倍频三项因 $1+a+a^2=0$ 抵消，总瞬时功率为 $3VI\cos\varphi$。不平衡时不一定抵消。

### 1.2 平均复功率中的各序正交性

定义三相基波复功率（注入电流方向）：

$$
\underline S=\sum_kV_kI_k^*=I_{abc}^HV_{abc}.
$$

由 $V_{abc}=FV_{012},I_{abc}=FI_{012}$，以及 $F^HF=3I$：

$$
\underline S=I_{012}^HF^HFV_{012}=3I_{012}^HV_{012}.
$$

所以

$$
\boxed{\underline S=3(V_0I_0^*+V_1I_1^*+V_2I_2^*)}.
$$

$$
P=3\Re(V_0I_0^*+V_1I_1^*+V_2I_2^*),\quad
Q=3\Im(V_0I_0^*+V_1I_1^*+V_2I_2^*).
$$

平均复功率没有不同序之间的交叉项，因为复内积正交。这里的 Q 是基波逐相复功率的虚部之和，不声称覆盖所有非正弦瞬时无功理论。

### 1.3 瞬时功率为何会出现不同序的交叉项

第二个求和不含复共轭：

$$
\sum_kV_kI_k=V_{abc}^{T}I_{abc}=V_{012}^{T}F^TFI_{012}.
$$

利用三次单位根可得

$$
F^TF=3\begin{bmatrix}1&0&0\\0&0&1\\0&1&0\end{bmatrix}.
$$

所以

$$
\boxed{\sum_kV_kI_k=3(V_0I_0+V_1I_2+V_2I_1)}.
$$

因此完整三相基波瞬时有功：

$$
\boxed{\begin{aligned}
p(t)={}&3\Re(V_0I_0^*+V_1I_1^*+V_2I_2^*)\\
&+3\Re\{(V_0I_0+V_1I_2+V_2I_1)e^{j2\omega t}\}.
\end{aligned}}
$$

在无零序功率贡献时：

$$
p(t)=\bar P+3\Re\{(V_1I_2+V_2I_1)e^{j2\omega t}\},\qquad
\boxed{\hat P_2=3|V_1I_2+V_2I_1|}.
$$

这是实际瞬时功率振荡，而非仅坐标变化造成的显示现象。它与同步 dq 中 100 Hz 的数学现象有关，但必须区分物理意义。

### 1.4 标幺基准下的二倍频算例

采用协调三相功率基准 $S_B=3V_{\mathrm{ph},B}I_B$，上述系数 3 在归一化后约掉：

$$
\underline S_{pu}=V_{0,pu}I_{0,pu}^*+V_{1,pu}I_{1,pu}^*+V_{2,pu}I_{2,pu}^*.
$$

同理 $p_{pu}(t)$ 中二倍频项也不再带 3。设 $V_1=1,V_2=0.2,I_1=1,I_2=I_0=0$（均为 pu，非零相量参考角取零），则

$$
\boxed{p_{pu}(t)=1+0.2\cos(2\omega t)}.
$$

以 1 MVA 基准换算为实际有功：$p(t)=1+0.2\cos(2\omega t)$ MW。50 Hz 电网对应 100 Hz 功率振荡，平均 1 MW，最小 0.8 MW，最大 1.2 MW，振幅 200 kW，峰峰值 400 kW。

$\boxed{I_2=0\not\Rightarrow\hat P_2=0}$：只要 $V_2I_1\ne0$ 就可能存在二倍频功率。保持平衡电流与消除功率波动是不同目标。瞬时功率超出额定平均功率也不自动证明设备过载，需检查实际电流、热、直流电压和硬件限制。

## 2. 从能量守恒到 DC-link 纹波

### 2.1 电容储能与功率平衡

$$
E_{dc}=\frac12C_{dc}V_{dc}^2,\qquad \dot E_{dc}=C_{dc}V_{dc}\dot V_{dc}.
$$

若以直流母线电容为能量边界，定义 $P_{dc,in}$ 为输入功率、$P_{ac,out}$ 为由母线经变流器输出的对应功率、$P_{loss}$ 为该边界内损耗，则

$$
\boxed{C_{dc}V_{dc}\dot V_{dc}=P_{dc,in}-P_{ac,out}-P_{loss}}.
$$

本课采用简化功率平衡：交流侧功率被等效为变流器端口功率，忽略滤波器等中间储能元件的动态及损耗。若在 PCC 测量 P，严格能量平衡必须补入滤波器/变压器储能变化及相应损耗，不能直接把不同位置的瞬时功率视为相等。

### 2.2 恒定直流输入下的小信号推导

忽略损耗，设 $P_{dc,in}=P_0$，$P_{ac,out}=P_0+\hat P_2\cos(2\omega t)$，其中 $\hat P_2$ 为功率振幅，而非峰峰值。

$$
C_{dc}V_{dc}\dot V_{dc}=-\hat P_2\cos(2\omega t).
$$

在 $V_{dc}=V_{dc,0}+\widetilde v_{dc}$ 附近，小纹波条件 $|\widetilde v_{dc}|\ll V_{dc,0}$ 下忽略二阶项 $\widetilde v_{dc}\dot{\widetilde v}_{dc}$：

$$
C_{dc}V_{dc,0}\dot{\widetilde v}_{dc}=-\hat P_2\cos(2\omega t).
$$

积分取周期振荡部分（积分常数由工作点/初值确定）：

$$
\widetilde v_{dc}=-\frac{\hat P_2}{2\omega C_{dc}V_{dc,0}}\sin(2\omega t).
$$

因此

$$
\boxed{\hat V_{dc,2}\approx\frac{\hat P_2}{2\omega C_{dc}V_{dc,0}}},\qquad V_{dc,pp}\approx2\hat V_{dc,2}.
$$

大功率纹波、大电容、不同直流电压对纹波的影响可直接从比例关系看出；该式不适用于任意大振荡或存在未建模的直流输入动态。实际电池/DC-DC、母线控制、滤波储能均可能改变功率不平衡。

### 2.3 200 kW 功率振荡的解析算例

教学设定 $C_{dc}=20$ mF = 0.02 F，$V_{dc,0}=1000$ V，$f=50$ Hz，$\hat P_2=200000$ W。

$$
\hat V_{dc,2}=\frac{200000}{2(2\pi\times50)(0.02)(1000)}\approx15.9155\ \mathrm V.
$$

峰峰值约 31.8310 V，占 1000 V 的 3.1831%。这是小信号近似，不是实测，也不是硬件规范。

### 2.4 解析扫描的可复现定义

固定基波 50 Hz、$V_{dc,0}=1000$ V，电容扫描 5–50 mF，功率振幅扫描 0–300 kW。用上式计算峰值和峰峰值；电压波形为 $1000-\hat V_{dc,2}\sin(2\omega t)$。例如同为 200 kW 时，电容增加一倍，近似纹波减半。扫描极端组合时应先检查小信号条件是否仍满足，不能机械推广近似结果。

## 3. 相关笔记与章节索引

### 3.1 功率、能量与电流约束

- [复功率与 PCS 的 P-Q 能力](../foundations/electrical-engineering/complex-power.md)
- [电池、DC/DC 与母线能量](../bess/battery-rc-dcdc-and-dc-link-energy.md)
- [负序控制与最大相电流](../ibr-grid-integration/negative-sequence-control-and-unbalanced-response.md#2-负序电流目标与最大相约束)
- [序测量与故障测试](../verification-validation/unbalanced-fault-measurement-and-frt-tests.md)

### 3.2 算例与适用条件

200 kW、20 mF、1000 V 算例与解析扫描来自 2026-12-01 授课，采用恒定直流输入及小纹波近似。本文未运行仿真；PCC 与变流器端口瞬时功率不能无条件互换。
