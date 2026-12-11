---
type: permanent
subtype: method
aliases: [ALE, 任意拉格朗日–欧拉法, 任意拉格朗日–欧拉描述, Arbitrary Lagrangian–Eulerian]
created: "2026-12-11"
status: 🟢成熟
source: [学术专著章节, 方法论文, 数值基准]
tags: [ALE, 动网格, 动边界, 流固耦合, 几何守恒律]
domain: [CFD, 数值方法, 计算力学]
related-methods: ["[[cfd-immersed_boundary_method]]", "[[cfd-bc_implementation]]"]
---

# ALE 动网格方法：任意拉格朗日–欧拉描述

设一片翼型在来流中周期性俯仰。希望第一层流体网格始终贴着翼面，以便直接施加无滑移条件和计算壁面剪切；又希望远场网格固定，进出口位置不变。**ALE（Arbitrary Lagrangian–Eulerian）允许为网格指定一套独立于流体质点的运动。** 翼面上的节点随翼型走，远场节点固定，中间节点平滑移动。流体穿过这些移动网格面时，质量和动量通量都要按相对速度计算。[1，§§2–4]

这里有两个不同的选择。**ALE 规定怎样在移动坐标中写和推进方程；贴体或浸没规定怎样表示物理边界。** 本文讨论工程 CFD 中常用的贴体 ALE，并与固定背景网格的浸没边界法（IBM）对照。给定转角的翼型只需运动学输入；由气动力驱动的弹性翼还需要结构模型和界面耦合。[1，§6；5，§2]

## 1. 三种速度和一条导数关系

用 $\boldsymbol\chi$ 标记网格点，$\mathbf x=\mathcal A_t(\boldsymbol\chi)$ 给出该点在时刻 $t$ 的物理位置。另用 $\mathbf X$ 标记流体质点。两种标签可以在初始时刻重合，之后各有自己的轨迹。约定以下速度均在同一惯性系、同一物理位置计算。[1，§§2–3]

| 量 | 定义 | 在计算中决定什么 |
|---|---|---|
| 流体速度 $\mathbf u$ | 固定质点标签 $\mathbf X$ 时的位置变化率 | 物理动量、黏性应变率及流体对壁面的作用 |
| 网格速度 $\mathbf w$ | 固定网格标签 $\boldsymbol\chi$ 时的 $\partial_t\mathcal A_t$ | 网格面的位置和扫过的体积 |
| 相对速度 $\mathbf c=\mathbf u-\mathbf w$ | 同一处流体相对网格的速度 | 穿过移动网格面的对流输运，法向分量决定通量方向 |

设 $\phi$ 是温度等光滑场量。沿网格点和沿流体质点分别应用链式法则，得到

$$
\left.\partial_t\phi\right|_{\chi}
=\left.\partial_t\phi\right|_x+\mathbf w\cdot\nabla_x\phi,
\qquad
\frac{D\phi}{Dt}
=\left.\partial_t\phi\right|_{\chi}
+(\mathbf u-\mathbf w)\cdot\nabla_x\phi .
$$

取 $\mathbf w=0$ 就得到固定网格的欧拉形式；取 $\mathbf w=\mathbf u$ 就得到随物质运动的拉格朗日形式，此时跨网格面的对流通量为零。其余网格运动可用于维持界面贴合及单元质量。“任意”的范围受几何限制：映射应保持一一对应，对原本定向为正的单元，局部雅可比 $J=\det(\partial\mathbf x/\partial\boldsymbol\chi)$ 应保持正值。[1，§§2–5；3，§3]

## 2. 怎样在移动控制体上守恒

设 $K(t)$ 是一个随网格运动的流体单元，$\mathbf n$ 为外法向。对欧拉形式的质量守恒应用雷诺输运定理，得到

$$
\frac{d}{dt}\int_{K(t)}\rho\,dV
+\int_{\partial K(t)}\rho\,(\mathbf u-\mathbf w)\cdot\mathbf n\,dA=0.
$$

左边第一项是**当前单元内总质量**的变化，既含密度变化，也含单元体积变化。第二项是流体穿过移动控制面的净外流率。单元面向外扫过一团静止流体时，面上的相对通量为负，单元所含的质量增加。这个符号可用于核对有限体积代码。[1，§4.2]

动量方程也可直接写在这个控制体上。记 $\boldsymbol\sigma=-p\mathbf I+\boldsymbol\tau$ 为流体 Cauchy 应力，$\mathbf b$ 为单位质量体力，则

$$
\frac{d}{dt}\int_{K(t)}\rho\mathbf u\,dV
+\int_{\partial K(t)}\rho\mathbf u
       \big[(\mathbf u-\mathbf w)\cdot\mathbf n\big]\,dA
=\int_{\partial K(t)}\boldsymbol\sigma\mathbf n\,dA
+\int_{K(t)}\rho\mathbf b\,dV .
$$

每千克流体携带的动量仍是绝对速度 $\mathbf u$；每秒穿面的质量由相对法向速度决定。对常密度、常黏度的不可压缩牛顿流体，同一物理模型的速度形式为

$$
\rho\left[\left.\partial_t\mathbf u\right|_{\chi}
+((\mathbf u-\mathbf w)\cdot\nabla_x)\mathbf u\right]
=-\nabla_x p+\mu\nabla_x^2\mathbf u+\rho\mathbf b,
\qquad \nabla_x\cdot\mathbf u=0 .
$$

这里的梯度取在当前物理空间。网格允许局部压缩或膨胀，故 $\nabla\cdot\mathbf w$ 可以非零。压力校正应得到无散的物理速度；有限体积法同时应使**相对面通量与单元体积的变化**相平衡。把固定网格程序中每一个 $\mathbf u$ 都替换成 $\mathbf u-\mathbf w$ 会同时改错动量、应力和不可压缩约束。[1，§4]

## 3. 几何守恒律（GCL）：先让网格运动，观察均匀场

设 $V_K$ 是单元体积，为每一面定义朝该单元外侧为正的网格扫掠体积 $\Delta V_{g,f}$。对一个时间步，

$$
\Delta V_{g,f}
=\int_{t^n}^{t^{n+1}}\int_{f(t)}
\mathbf w\cdot\mathbf n\,dA\,dt,
\qquad
V_K^{n+1}-V_K^n=\sum_{f\subset\partial K}\Delta V_{g,f}.
$$

同一内部面在两个相邻单元的收支中符号相反。离散几何守恒律（DGCL）要求**流体格式实际使用的几何通量**与该格式中的体积更新时间离散一致。若均匀流是物理问题的解，网格自行变形后也应保持这个解。一个多级或多步格式要按自身的级权重或历史系数核算；仅用步末面速度乘以步末面积，通常不能还原整个时间步扫过的体积。DGCL 检验的是几何与流动离散的一致性，稳定性还受通量、步长和网格质量约束。[2，§§3–5]

**一维双精度复核。** 在单位长度区间取 32 个单元，物理速度 $u=0$，初始密度 $\rho_0=1.25$，截面积取 1。两端固定，内部面在一个周期内按下式运动（长度、时间均已无量纲化）：

$$
x_j(t)=j/32+0.04\sin(2\pi j/32)\sin(2\pi t),
\qquad j=0,\ldots,32,\quad 0\le t\le1.
$$

取 $\Delta t=0.01$。由相邻时间层面位置计算 $w_j=(x_j^{n+1}-x_j^n)/\Delta t$，以均匀初场开始，每步按相对速度 $-w_j$ 取上风密度，形成正向质量通量 $F_j=-w_j\rho_{\rm up}$。更新单元质量 $m_i^{n+1}=m_i^n-\Delta t(F_{i+1}-F_i)$，再除以新长度 $x_{i+1}^{n+1}-x_i^{n+1}$ 得到密度。

| 一周期内的检查量 | 本次复核结果 |
|---|---:|
| 所有单元、所有时间层的最大密度绝对误差 | $4.44\times10^{-16}$ |
| 周期结束后的全域总质量 | $1.25$ |
| 用同一网格运动、只更新体积并把每个单元质量锁定时的最大密度绝对误差 | $0.4160$ |

两种算法的全域总质量都能保持，只有局部密度检查揭示了漏掉扫掠通量的错误。诊断时还应查看**整个运动过程**：周期末网格回到原位，只比较初末两帧可能恰好看不到误差。这个例子只检验一维质量通量和网格几何。

## 4. 网格怎么动，壁面条件怎么给

**先处理壁面，再决定内部网格。** 设固壁物理速度为 $\mathbf v_b$。贴体网格须满足几何相容条件 $(\mathbf w-\mathbf v_b)\cdot\mathbf n=0$。若边界节点与固体表面材料点一一绑定，通常直接给 $\mathbf w=\mathbf v_b$。如果网格节点可以沿光滑表面重新分布，则切向网格速度还有自由度。黏性无滑移壁面的流体条件始终由物理壁速确定，即 $\mathbf u=\mathbf v_b$。例如，光滑圆柱绕自身轴旋转时，圆周几何位置不变，可以固定网格，同时给壁面流体施加非零切向速度。若圆柱横向振动，贴体网格的法向位置就必须随圆柱改变。[1，§6.1]

| 内部网格运动 | 构造方式 | 选择时要核对的量 |
|---|---|---|
| 给定解析映射 | 活塞通道 $0\le x\le L(t)$ 可取 $x=\chi L(t)$、$0\le\chi\le1$，于是 $w=\chi\dot L$ | $L(t)>0$；端点位置、网格速度和面通量是否与解析式相符 |
| 调和延拓 | 在参考流体域逐分量求 $\nabla_\chi^2\mathbf d_m=0$，动壁给位移，固定边界给零位移，用 $\mathbf x=\boldsymbol\chi+\mathbf d_m$ 更新坐标 | 实现简洁。凹角、窄隙和强剪切区应检查最小 $J$ 与单元倾斜 |
| 伪弹性或双调和延拓 | 把网格当作辅助弹性体传递边界位移，或用四阶平滑问题延拓位移 | 权衡求解成本和单元变形。伪弹性刚度是网格参数，应与实体材料参数区分 |
| 重划网格与重映射 | 质量降到不可接受时，在同一物理时刻重建网格，并把旧解转到新网格 | 检查重映射前后的守恒量、场变量极值及额外耗散；不可压缩速度还要检查离散散度 |

同一种延拓方程也有两种用法：在初始构形上求总位移，或在上一步变形后的网格上求增量。循环载荷下，两者可能给出不同的路径。边界完成一个周期时，应检查内部节点是否回到合理位置，以及最差单元质量是否逐周期下降。对于重映射，最简单的一阶守恒做法是在同一物理域内用新旧单元交叠体积加权旧单元平均值；普通节点插值不保证积分守恒。直接 ALE 可在移动控制体上完成更新，采用“拉格朗日步—网格重整—重映射”的算法则显式包含场量转移。[1，§5；3；4]

## 5. 一个时间步怎样推进

以**贴体、不可压缩、有限体积**实现为例。输入包括旧网格上的流场、时间步、边界条件，以及给定的运动轨迹或能返回界面位移的结构求解器。

1. **确定界面运动。** 给定运动可由轨迹直接求壁面位置与速度。双向流固耦合（FSI）中先预测结构位移，再用流体载荷修正。在无滑移、无界面附加力的条件下，物理界面满足速度连续和牵引平衡；若两侧法向各自向外，则 $\boldsymbol\sigma_f\mathbf n_f+\boldsymbol\sigma_s\mathbf n_s=0$。
2. **移动网格并检查映射。** 将壁面位移延拓至内部，更新节点、单元体积和面几何。监视最小雅可比、最差非正交性和近壁第一层高度。仅检查单元总体积，可能漏掉高阶单元内部的局部翻折。
3. **按同一套几何形成面通量。** 为每个共享面构造方向一致的扫掠体积；用相对通量更新质量和动量。显式对流的局部步长尺度取决于 $|(\mathbf u-\mathbf w)\cdot\mathbf n|$ 与当前网格尺度。若求解可压缩流动，特征速度还要计入声速。
4. **求解流场并交换载荷。** 在更新后的几何上施加物理边界条件，完成速度和压力求解。若采用分区强耦合，在本时间步内迭代界面位移和载荷，直至界面残差与流体、结构求解误差均满足设定要求；也可在整体式系统内联立求解。ALE 和耦合求解策略可以分别选择。
5. **验收当前步。** 输出场量和目标载荷，记录逐单元 DGCL 残差、全域质量收支、界面速度误差和网格质量。若在此步重划网格，应单独记录转移前后的积分差，以便和物理时间推进误差区分。[1–5]

## 6. 贴体 ALE 与浸没边界法怎样选

| 问题 | 贴体 ALE | 固定背景网格 IBM |
|---|---|---|
| 壁面在什么位置？ | 是流体网格的边界面，边界节点按几何要求运动 | 由独立的标记、曲面或其他几何表示给出，可穿过背景单元 |
| 怎样处理无滑移和壁面载荷？ | 在贴体边界直接给壁速，沿边界积分流体牵引；结果依赖近壁分辨率及单元质量 | 通过界面力、虚点重构或切割通量施加壁面条件；载荷取决于所选变体及离散方式 |
| 多周期运动的代价在哪里？ | 每步更新几何。靠近壁面的细长单元可能扭曲，需平滑或重划 | 背景网格可固定，每步更新标记权重、流固分类或切割几何。窄隙和界面穿越仍要求足够分辨率 |
| 优先考虑什么应用？ | 单个连续变形界面，关注剪切、压力和界面功，且整个周期能维持贴体网格质量 | 多个相对运动物体或大位移使贴体网格维护昂贵，可接受所选界面表示的分辨率代价 |

**用同一根运动圆柱判断。** 若只做小幅横向振动且关心壁面剪切，可先评估整周期内贴体第一层网格能否维持。若多根圆柱互相穿行，背景网格 IBM 能省去每次随体变形的工作，但最小间隙内仍要有足够网格解析挤压流。相对位移的大小、最小间隙、目标输出量，比单看“是否有运动”更能决定选型。各类 IBM 的施力与通量细节见 [[cfd-immersed_boundary_method|浸没边界法]]。[1，§6；3；6，§V]

## 7. 从几何检查到流固耦合基准

| 层次 | 设置 | 能检验什么 |
|---|---|---|
| 几何与自由流保持 | 保持物理外边界和均匀初场相容，仅在内部移动网格；同时检查局部场量和扫掠体积 | 通量符号、时间层和几何更新是否一致。第 3 节给出最小可复核例子 |
| 给定运动 | 对同一个振荡壁面，固定物理轨迹，改变内部网格延拓、空间分辨率及时间步 | 比较力、相位和全周期质量收支。网格路径带来的差异应随一致加密而收敛 |
| 双向 FSI | 圆柱后附弹性板的 Turek–Hron 基准。先分别验证刚性流场和结构子问题，再求耦合振动 | 同时检查流体、结构、界面载荷与网格移动；端点振幅和频率可揭示只看平均阻力容易遗漏的误差 |

**FSI2 的具体对照。** 原算例在长 $2.5$ m、高 $0.41$ m 的二维通道内放置直径 $0.1$ m 的固定圆柱，后接长 $0.35$ m、厚 $0.02$ m 的弹性板。入口采用抛物线分布，平均速度 $1$ m/s，流体运动黏度 $10^{-3}$ m²/s，按柱径计 $Re=100$。固液密度比为 10，结构泊松比为 0.4，杨氏模量为 $1.4\times10^6$ Pa。复现时还需按原文设置板根连接、材料本构、入口启动过程和出口参考压力。[5，§2、表 12]

原文表 14 的参考行给出板端中点 A 的横向（$y$ 向）位移 **$1.23\pm80.6$ mm，频率约 $2.0$ Hz**。其中 $1.23$ mm 是最后一个周期内最大、最小值的中点，$80.6$ mm 是半峰峰值。比较时应取同一观测点和统计窗口，分别报告均值定义、振幅、频率及网格和时间步敏感性。这组数值来自作者的数值基准，本笔记实际运行的检查为第 3 节的一维算例。[5，§3、表 14]

## 来源与延伸阅读

1. J. Donea、A. Huerta、J.-Ph. Ponthot、A. Rodríguez-Ferran（2004），*Arbitrary Lagrangian–Eulerian Methods*，收录于 *Encyclopedia of Computational Mechanics*，卷 1，第 14 章，413–437。第 2–4 节给出运动学与守恒方程，第 5–6 节讨论网格更新和边界条件。[作者团队提供的全文](https://www.lacan.upc.edu/?serve_pdf=2004-TECM-DHPR-blanc.pdf)
2. C. Farhat、P. Geuzaine、C. Grandmont（2001），*The Discrete Geometric Conservation Law and the Nonlinear Stability of ALE Schemes for the Solution of Flow Problems on Moving Grids*，Journal of Computational Physics 174，669–694。适合核对逐单元几何收支、常状态保持与特定离散格式的稳定性条件。[期刊 DOI](https://doi.org/10.1006/jcph.2001.6932)
3. A. Shamanskiy、B. Simeon，*Mesh moving techniques in fluid-structure interaction: robustness, accumulated distortion and computational efficiency*，Computational Mechanics，2020 年在线发表。对比调和、双调和及弹性延拓，并研究循环变形的畸变累积。[期刊全文](https://doi.org/10.1007/s00466-020-01950-x)
4. J. K. Dukowicz、J. W. Kodis（1987），*Accurate Conservative Remapping (Rezoning) for Arbitrary Lagrangian-Eulerian Computations*。讨论重整后质量、动量和能量的守恒转移。[期刊 DOI](https://doi.org/10.1137/0908037)
5. S. Turek、J. Hron（2006），*Proposal for Numerical Benchmarking of Fluid-Structure Interaction between an Elastic Object and Laminar Incompressible Flow*。几何、边界条件、统计口径与 FSI1–3 参考结果应配套使用。[作者所在单位提供的原文](https://riemann.mathematik.uni-dortmund.de/papers/TurekHron2006.pdf)
6. R. Mittal、J. H. Seo（2023），*Origin and evolution of immersed boundary methods in computational fluid dynamics*。第 V 节说明弥散和锐利界面实现的差异，供与贴体 ALE 对照。[开放全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC10704961/)

[[cfd-bc_implementation|CFD 边界条件施加方法]]可用于核对流体壁速、牵引和外边界条件。[[cfd-verification_vs_validation|数值验证与物理确认]]进一步说明了与数值基准对照、与物理实验对照分别能支持哪些结论。
