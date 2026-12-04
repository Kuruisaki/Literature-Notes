---
type: literature
subtype: monograph
title: "Tutorial on CFD Verification and Validation"
resource-type: web-tutorial
publisher: "NASA Glenn Research Center / NPARC Alliance"
curator: "John W. Slater"
source: "https://www.grc.nasa.gov/www/wind/valid/tutorial/tutorial.html"
source-updated: "2021-02-10"
created: "2026-11-27"
updated: "2026-11-27"
status: read
tags: [CFD, verification, validation, grid-convergence, GCI]
domain: [计算流体力学, 数值方法]
---

# NASA CFD 验证与确认教程阅读笔记

> **阅读目的**　理解 CFD 结果的可信度如何建立，并把迭代收敛、网格收敛和实验对比落实到客舱热环境计算。  
> **阅读范围**　已读教程 9 个正文专题，并查看术语表、参考文献和资源索引。主线沿用 AIAA G-077-1998；2021-02-10 是网页标注的最后更新日。

## 第 0 章　教程地图

**核心问题**　对于指定的工况、关注量和工程用途，需要什么证据才能判断一次 CFD 计算的结果可用？

| 阅读主线     | 对应原文        | 阅读重点                     |
| -------- | ----------- | ------------------------ |
| 定义问题与误差  | 教程第 1–3 节   | 从用途反推精度，识别误差与不确定性的来源     |
| 建立两类证据   | 教程第 4–5 节   | 代码验证、解验证、物理确认各自回答什么问题    |
| 执行数值检查   | 教程第 6–9 节   | 迭代、守恒、网格和时间步，其中空间收敛有完整算例 |
| 查定义与延伸材料 | 教程第 10–12 节 | 术语、原始出处和算例入口，见本文附录       |

## 第 1 章　先定义用途，再确定精度

CFD 可以用于辨识流动结构、计算方案之间的增量，或给出工程量的绝对值。三类任务对精度的要求不同。差值有时会抵消部分共同误差，抵消程度取决于两个算例的误差是否接近。为每个关注量（Quantity of Interest，QoI）分别设定要求，例如区域平均温度和局部温度剖面可能需要不同精度。 [NASA 概览](https://www.grc.nasa.gov/www/wind/valid/tutorial/overview.html)

分析流程从明确目标、工况和所需物理出发，依次确定几何与流域、初始和边界条件、网格、计算模型和求解策略。求解期间监测收敛，之后按统一定义提取目标量，选择对应参照做比较，并通过敏感性分析复查关键假设。归档输入、设置与后处理定义，才能解释结果变化来自哪里。 [NASA CFD 分析流程](https://www.grc.nasa.gov/www/wind/valid/tutorial/process.html)

## 第 2 章　从哪一层寻找偏差

教程沿用 AIAA 的术语。不确定性源于知识不足，例如入口湍流条件无法准确测得。误差指原则上可以识别的偏差或缺陷，例如离散误差或程序实现错误。局部误差可以通过对流和扩散传播，因而不同区域的误差对同一积分量可能相互抵消。 [NASA 误差与不确定性](https://www.grc.nasa.gov/www/wind/valid/tutorial/errors.html)

| 偏差来源 | 例子 | 可以取得的证据 |
| --- | --- | --- |
| 物理与几何近似 | 湍流闭合、热边界理想化、几何简化 | 实验对比，或逐项改变假设作敏感性分析 |
| 迭代截断 | 提前停止定常迭代，或每个时间步求解不足 | 继续迭代或收紧容限，检查 QoI 的变化 |
| 空间与时间离散 | 网格过粗、时间步过大 | 系统加密或减小时间步，观察 QoI 的变化 |
| 浮点舍入 | 差分量很小，有限精度开始影响比较 | 怀疑舍入主导时，用更高精度复算 |
| 编程与使用错误 | 边界通量实现错误、输入单位或后处理设置错误 | 代码核查、基准算例和设置复核 |

## 第 3 章　验证与确认需要什么证据

| 活动 | 要回答的问题 | 主要依据 |
| --- | --- | --- |
| 代码验证（Code Verification） | 方程、模型和算法是否按预期实现？ | 解析解或高精度数值参考解，结合一致性检查、网格加密和精度阶检查 |
| 解验证（Solution / Calculation Verification） | 给定算例的迭代和离散误差有多大？ | 残差与 QoI 历史、守恒检查、空间和时间收敛研究 |
| 物理确认（Validation） | 在指定用途下，模型能在多大程度上再现实测量？ | 先完成解验证，再在可比工况下对照实验数据，记录实验不确定性 |

不同代码的比较可用于交叉核查，证据强度取决于参考解的可靠性和数值方法的独立性。不同来源的误差有可能相互抵消，所以即便一次模拟与实验吻合，也需要先弄清本次计算的数值误差。 [NASA 验证评估](https://www.grc.nasa.gov/www/wind/valid/tutorial/verassess.html)

物理确认可以从单一物理机制、关键耦合现象、子系统再到完整系统逐级开展。复杂系统的试验更贴近用途，边界条件和局部测量却可能更难确定。对比时应报告测量误差条，并明确结论覆盖的工况、关注量和用途。超出已确认范围的计算属于预测。用一组实验调参属于校准，记录结果时应注明该数据参加过调参。 [NASA 确认评估](https://www.grc.nasa.gov/www/wind/valid/tutorial/valassess.html) · [NASA 术语表](https://www.grc.nasa.gov/www/wind/valid/tutorial/glossary.html)

## 第 4 章　迭代收敛、解的一致性与时间收敛

| 检查 | 操作 | 读数方式 |
| --- | --- | --- |
| 迭代收敛 | 同时观察各方程的归一化残差和各 QoI 的迭代历史 | 教程把残差下降 3–4 个数量级作为定常求解的常见参考。各 QoI 的收敛速度可能不同，停止条件应同时考虑重点 QoI 的允许变化。 [NASA 迭代收敛](https://www.grc.nasa.gov/www/wind/valid/tutorial/iterconv.html) |
| 解的一致性 | 对控制体积分，按实际边界通量、源项和蓄积项核对守恒 | 稳态、无质量源的流动应满足净质量通量趋近零。偏差可以提示解尚未收敛，或需要检查模型设置和通量计算。 [NASA 解的一致性](https://www.grc.nasa.gov/www/wind/valid/tutorial/consistency.html) |
| 时间收敛 | 对物理瞬态计算比较不同时间步下的目标量，同时检查每步迭代收敛 | 时间步长会影响可解析的物理时间尺度。工程实施时，可在相同物理时刻比较瞬时量，或在可比的窗口比较统计量。 [NASA 时间收敛](https://www.grc.nasa.gov/www/wind/valid/tutorial/tempconv.html) |

## 第 5 章　空间收敛、Richardson 外推与 GCI

### 5.1 先设计可比的网格序列

固定物理问题、边界条件、离散格式和 QoI 的提取定义，按同一方法系统加密网格。除全局尺寸外，壁面法向间距、关键边界和几何细节处的间距也需要记录。教程建议至少用三套网格估计观测阶并检查收敛趋势，建议加密比 $r\ge 1.1$，以便把空间离散效应与迭代、舍入等影响区分开。每套网格先充分收敛。 [NASA 空间收敛](https://www.grc.nasa.gov/www/wind/valid/tutorial/spatconv.html)

### 5.2 对一个关注量计算

令 $f_1,f_2,f_3$ 为同一个 QoI 在细、中、粗网格上的计算值。假设 $h_2/h_1=h_3/h_2=r>1$，且三组结果处于由主导误差项 $Ch^p$ 描述的单调渐近区，则

$$
p=\frac{\ln\!\left((f_3-f_2)/(f_2-f_1)\right)}{\ln r},
\qquad
f_{h=0}\approx f_1+\frac{f_1-f_2}{r^p-1}.
$$

网格收敛指数（Grid Convergence Index，GCI）按相邻两套网格中的较细网格报告。以下以百分数表示。

$$
\mathrm{GCI}_{12}
=F_s\frac{\lvert(f_2-f_1)/f_1\rvert}{r^p-1}\times 100\%,
\qquad
\mathrm{GCI}_{23}
=F_s\frac{\lvert(f_3-f_2)/f_2\rvert}{r^p-1}\times 100\%.
$$

教程给出的安全因子为三套及以上 $F_s=1.25$，两套 $F_s=3.0$。只有两套网格时，需另行给出 $p$ 的依据。可检查 $\mathrm{GCI}_{23}/(r^p\mathrm{GCI}_{12})$ 是否接近 1。读数时需要注意，用同一组三网格拟合 $p$ 再计算这个比值时，两者共享输入。有更多网格时可核对相邻组的观测阶和外推值是否稳定。遇到差值异号、$p$ 异常、网格级差明显不等、点值接近间断或归一化分母接近零，应先解释收敛趋势和尺度选择，再决定采用什么误差估计。GCI 描述指定 QoI 的离散误差带，物理模型与实测的差异需要另行评估。 [NASA 空间收敛](https://www.grc.nasa.gov/www/wind/valid/tutorial/spatconv.html)

### 5.3 复算教程中的进气道压力恢复算例

| 网格 | 归一化间距 $h/h_1$ | 压力恢复系数 |
| --- | ---: | ---: |
| 细 | 1 | 0.97050 |
| 中 | 2 | 0.96854 |
| 粗 | 4 | 0.96178 |

代入网页表格数据，复算得到 $p\approx1.786$、$f_{h=0}\approx0.97130$、$\mathrm{GCI}_{12}\approx0.1031\%$ 和 $\mathrm{GCI}_{23}\approx0.3562\%$，与网页所附 Fortran 算例输出在上述精度下一致。细网格的 $0.1031\%$ 对应压力恢复系数约 $0.0010$ 的绝对量级。 [NASA 空间收敛](https://www.grc.nasa.gov/www/wind/valid/tutorial/spatconv.html) · [NASA 算例输入](https://www.grc.nasa.gov/www/wind/valid/tutorial/prD.do) · [NASA 算例输出](https://www.grc.nasa.gov/www/wind/valid/tutorial/prD.out)

## 附录与参考资料

- 教程网页列出的维护人为 John W. Slater，并注明材料仍在编写中。迭代和网格部分更具操作细节，时间收敛页只说明了步长敏感性。 [NASA Glenn / NPARC Alliance 教程首页](https://www.grc.nasa.gov/www/wind/valid/tutorial/tutorial.html)
- 回查 Verification、Validation、Calibration、Prediction 等定义。 [NASA 术语表](https://www.grc.nasa.gov/www/wind/valid/tutorial/glossary.html)
- 追溯定义和 GCI 的来源，包括 AIAA G-077-1998 和 Roache 的 V&V 著作。 [NASA 参考文献表](https://www.grc.nasa.gov/www/wind/valid/tutorial/bibliog.html)
- 查找 NPARC V&V Archive 与其他 CFD 数据入口。 [NASA 资源索引](https://www.grc.nasa.gov/www/wind/valid/tutorial/links.html)

## 全篇总结

判断 CFD 结果是否可用，应针对具体用途和 QoI，说明数值误差有多大，再说明与物理观测符合到什么程度。对于网格研究，最有用的报告包括**加密序列、各网格 QoI、收敛趋势、离散误差估计及其适用条件**。

### 迁移到客舱热环境 CFD

以下为基于教程的工程应用，需用实际项目数据核查。

1. **统一监测定义。** 可同时使用客舱体积平均温度、固定物理位置的中纵面或中横面面积平均温度，以及与试验测点可对齐的局部温度。整体均值可能掩盖局部梯度和振荡。各套网格使用相同监测位置、范围与平均方式。
2. **为每套网格判定收敛。** 同时查看能量和流动方程残差、QoI 的窗口内波动和均值漂移，以及计入实际源项后的质量与能量收支。允许不同网格使用不同迭代步数。若局部温度仍持续振荡，先量化末段波动并判断其会否淹没跨网格差异。定常求解的迭代历史按迭代步解释。判断物理周期需有物理时间步上的证据。
3. **把体单元目标换算为有效加密比。** 在相同三维流体域内，用有限体积网格的平均单元体积尺度 $h=(V/N)^{1/3}$，其中 $V$ 为流体域体积，$N$ 为流体体单元数。相邻两级的有效加密比为 $r=(N_{\mathrm{细}}/N_{\mathrm{粗}})^{1/3}$。计划中的 60、130、290、640、1400 万体单元，按从粗到细换算，得到约 1.294、1.307、1.302、1.298。正式计算应使用实际网格数据，并检查风口、近壁首层和关键几何处的分辨率是否有可比的加密规律。出现表面重构引起的风口面积或壁面形状变化时，应先量化几何差异，再解释结果变化。
4. **按证据记录结论。** 约 2000 万体单元的计算可作为数值对照。完整的物理确认需要在可比工况下与独立实验数据对比，例如固定测点温度和速度，并记录测量不确定性。温度误差带宜同时给出绝对量级（K），便于与项目允差直接比较。

### 与现有笔记的关联

- [[cfd-verification_vs_validation|CFD 中的 Verification 与 Validation]]补充代码验证、制造解和两类证据的判别。
- [[cfd-simulation_closure|CFD/CSD 仿真结果解释与闭环验证方法]]扩展守恒审计、场数据后处理和与试验对照的应用。
