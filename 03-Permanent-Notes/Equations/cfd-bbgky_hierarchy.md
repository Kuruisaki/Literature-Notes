---
type: permanent
subtype: equation
source: web
status: 🟢成熟
created: "2026-12-03"
aliases: [BBGKY, BBGKY 方程组]
tags: [BBGKY, 气体动理学, 方程封闭]
domain: [统计物理, 流体力学, CFD]
related-equations: [Liouville 方程, Boltzmann 方程, Navier–Stokes 方程]
---

# BBGKY 层级方程：为什么描述一个分子需要知道两个分子的状态？

在 N–S 求解器里，静止气体的速度场可以处处为零，压力却仍然存在。从分子看，这很自然。穿过一个面的分子各自携带动量，朝相反方向运动的分子可以让平均速度相互抵消，却仍然在传递动量。要从分子算出这些通量，第一步是知道一个位置上，各种速度的分子分别有多少。

**BBGKY 回答的是下一步的问题：已知此刻的单分子分布，能算出它下一刻的变化吗？** 一个分子会被附近的分子改变速度，所以还需要知道两个分子以哪些位置和速度同时出现。要预测这一对的变化，又要考虑第三个分子。把这些依赖关系逐层写成方程，就是 BBGKY 层级。名称来自 Bogoliubov、Born、Green、Kirkwood 和 Yvon。[MIT 8.333，第 8 讲，式 III.27–30](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/resources/lecture-8/)

## 1. 单分子分布漏掉了什么？

想象一条直线上固定了两个起始位置，一左一右，各放一个分子。重复实验，每次都让两个分子以同样大小的速率运动。比较两种安排：

| 安排 | 一半实验 | 另一半实验 | 两者正在接近的概率 |
| --- | --- | --- | --- |
| 总是同向 | 左右两个都向右 | 左右两个都向左 | 0 |
| 总是反向 | 左边向右，右边向左 | 左边向左，右边向右 | 1/2 |

单看任一位置，向左和向右的概率都是一半。把所有实验汇总成该位置的速度直方图，两种安排完全一样。只有保留**同一次实验里两者怎样配对**，才能看出它们相遇的机会不同。这就是单分子分布 $P_1$ 和双分子联合分布 $P_2$ 的差别。

在三维里，一个分子的状态写作 $z_i=(\mathbf x_i,\mathbf v_i)$，包含位置和分子速度。$P_N(z_1,\ldots,z_N,t)$ 是全部 $N$ 个分子的联合概率密度。若只关心指定的 $s$ 个分子，就把其他分子的所有可能状态加起来：

$$
P_s(z_1,\ldots,z_s,t)
=\int P_N(z_1,\ldots,z_N,t)\,dz_{s+1}\cdots dz_N,
\qquad dz_i=d^3\mathbf x_i\,d^3\mathbf v_i .
$$

这个操作叫**取边缘分布**。本文约定每个 $P_s$ 对自己的全部变量积分都等于 1。积分消去了其余分子的坐标，它们对所观察分子的力仍会影响 $P_s$ 的演化。这里没有假设分子相互独立。[MIT 第 8 讲，式 III.16–18](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/resources/lecture-8/)

## 2. 读懂第一层方程

考虑质量相同、统计上可互换的经典分子。为看清各项，取周期区域，忽略外力，设分子间的力只依赖位置、可逐对相加，且速度分布在无穷远充分衰减。记 $\mathbf F_{12}$ 为分子 2 作用在分子 1 上的力，$m$ 为分子质量。对光滑的相互作用力，第一层写成

$$
\underbrace{\partial_t P_1+\mathbf v_1\cdot\nabla_{\mathbf x_1}P_1}_{\text{时间变化与空间输运}}
=-\nabla_{\mathbf v_1}\cdot
\underbrace{\left[(N-1)\int \frac{\mathbf F_{12}}{m}
P_2(z_1,z_2,t)\,dz_2\right]}_{\text{相互作用在速度空间造成的概率通量}} .
$$

可以按有限体积法的习惯来读。现在控制体有六个坐标，除了三个位置坐标，还有三个速度坐标。分子飞过空间中的面，贡献左侧的输运项。分子受力加速，从一个速度区间进入相邻区间，贡献右侧的通量。负散度仍表示净流出会使区间里的概率减少。式中输运速度 $\mathbf v_1$ 是分子自己的速度，同一位置允许有许多不同的 $\mathbf v_1$。

**为什么积分里恰好是 $P_2$？** 给定两个位置就能算出 $\mathbf F_{12}$，但平均这项力还得知道分子 1 处于 $z_1$ 时，邻居出现在各个 $z_2$ 的可能性。联合密度 $P_2$ 给出了这项权重。积分计入一个指定邻居的贡献，再乘 $N-1$，就计入所有可能的邻居。若把分子间的力关掉，右边立即为零，方程退化为沿直线运动的自由输运。[MIT 第 8 讲，式 III.26–29](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/resources/lecture-8/)

### 第二层为何还需要第三个分子？

从描述全部分子概率守恒的 **Liouville 方程**出发，对分子 $3,\ldots,N$ 的状态积分，就得到 $P_2$ 的方程。分子 1 和 2 之间的力可以直接用它们的位置计算。分子 3 也可能推分子 1 或 2，这两项就要按 $P_3(z_1,z_2,z_3,t)$ 加权。分子 3 代表了全部 $N-2$ 个组外分子中的一个，它们的贡献在统计上相同。

一般地，第 $s$ 层保留组内 $s$ 个分子的自由运动和彼此作用，每一项组外力多涉及一个分子，因此耦合到 $P_{s+1}$。到 $s=N$ 时再没有组外分子，层级在 $P_N$ 结束。**在上述粒子模型内，这一整组方程是精确的。** 计算困难发生在想提前停下来的时候。例如只求 $P_1$，就必须另想办法确定右端的双分子信息，这个问题称为**封闭**。[David Tong，第 2 章 §2.1.1](https://www.damtp.cam.ac.uk/user/tong/kintheory/two.pdf)

## 3. 怎样得到 Boltzmann 方程？

附件《Boltzmann 方程（BE）的经典推导》从某个速度区间的碰撞计数出发。碰撞前在区间内、碰撞后离开的分子贡献损失，反过来的贡献增益。BBGKY 补上了这个推导的起点：要统计一次碰撞，本来需要入射两分子的联合分布。把碰撞率写成两个单分子分布的乘积，需要以下物理条件。[管赵，2024](https://zhuanlan.zhihu.com/p/2387339710) · [Tong，§2.2.1、§2.2.3](https://www.damtp.cam.ac.uk/user/tong/kintheory/two.pdf)

1. **一次相遇可近似成孤立的二体散射。** 在短程相互作用的稀薄气体中，分子相互作用的距离远小于平均自由程，即分子两次碰撞间平均飞过的距离。一次相遇期间第三个分子的干扰通常很小。用弹性硬球作例子，给定入射速度和接触方向，就能由碰撞规则确定出射速度。硬球的冲击通过接触面上的通量处理。
2. **用碰前分布估计相遇频率。** 对即将碰撞的分子对，在碰撞尺度上把两者的位置近似记为同一宏观位置 $\mathbf x$，用 $P_1(\mathbf x,\mathbf v,t)P_1(\mathbf x,\mathbf v_*,t)$ 近似入射双分子密度。这就是**分子混沌假设**。附件概括为“两分子的速度独立”，读时应补上“碰前”这个限定。一对分子刚发生弹性碰撞时，出射速度共同受这次碰撞的动量和能量守恒约束，可以带有关联。[Tong，式 2.21–2.24](https://www.damtp.cam.ac.uk/user/tong/kintheory/two.pdf) · [Govind Menon，第 3 章，硬球接触通量](https://www.dam.brown.edu/people/menon/publications/notes/uc-notes.pdf)

从这里起改用分子**数密度** $f=NP_1$，使 $f\,d^3\mathbf x\,d^3\mathbf v$ 表示小格里的期望分子数。无外力时，稀薄气体的 Boltzmann 方程写成

$$
\partial_t f+\mathbf v\cdot\nabla_{\mathbf x}f=Q(f,f).
$$

$Q$ 就是给定速度区间内的碰撞增益减去损失。以损失为例，需要把“遇到具有速度 $\mathbf v_*$ 的伙伴有多频繁”和“相遇后如何散射”都算进去。前者给出两个分布的乘积和相对速率，后者由散射截面给出。对伙伴速度和散射方向求和，右端就只含一个未知函数 $f$。两体散射保留了碰撞的作用，碰前因子分解提供了封闭所需的统计信息。[MIT 第 8 讲，§III.D](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/resources/lecture-8/)

## 4. 回到 N–S 求解器里的动量通量

已知 $f(\mathbf x,\mathbf v,t)$，就能把同一位置上的分子按质量、动量等加权，对全部速度积分。这称为**取速度矩**。对于质量为 $m$ 的单组分稀薄气体，质量密度和动量密度分别为

$$
\rho=m\int f\,d^3\mathbf v,\qquad
\rho\mathbf u=m\int \mathbf v f\,d^3\mathbf v .
$$

再看法向为 $y$ 的一个面。一个分子携带的 $x$ 向动量是 $mv_x$，它穿过该面的速率带有因子 $v_y$，所以单位面积上的 $x$ 向动量通量为

$$
m\int v_xv_y f\,d^3\mathbf v
=\rho u_xu_y+\underbrace{m\int c_xc_y f\,d^3\mathbf v}_{\Pi_{xy}},
\qquad \mathbf c=\mathbf v-\mathbf u .
$$

第一项就是熟悉的对流通量。第二项来自分子相对平均流动的热运动，$\Pi_{xy}$ 是**压力张量的剪切分量**。用常见的 N–S 记号 $\boldsymbol\Pi=p\mathbf I-\boldsymbol\tau$，就有 $\Pi_{xy}=-\tau_{xy}$。例如在 $u_x$ 随 $y$ 增大的平行剪切流里，热运动使分子把较快一侧的 $x$ 向动量带向较慢一侧。牛顿流体本构把它写成 $\Pi_{xy}=-\mu\,\partial_y u_x$，其中 $\mu$ 是动力黏度。[MIT 8.333，第 11 讲，一阶流体力学](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/resources/lecture-11/)

**从 $f$ 算出通量可以直接积分，从 $\rho,\mathbf u,T$ 预测通量还需要近似。** 设 $\mathrm{Kn}=\lambda/L$，其中 $\lambda$ 为平均自由程，$L$ 为宏观场显著变化的长度。当 $\mathrm{Kn}\ll1$ 且气体接近局部平衡时，最低阶的局部 Maxwell 分布在各方向给出一样的压强，剪切应力和热流为零，得到 Euler 方程。保留偏离局部平衡的一阶修正，出现与速度梯度有关的黏性应力和与温度梯度有关的 Fourier 热流，得到可压缩 Navier–Stokes–Fourier 方程。这样也能看出，**二体碰撞占主导**和**用 N–S 描述流动**是两次不同的尺度判断。前者比较相互作用距离和自由程，后者比较自由程和宏观梯度尺度。[MIT 第 8 讲，§III.D](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/resources/lecture-8/) · [MIT 第 11 讲](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/resources/lecture-11/)

## 资料来源

- Mehran Kardar，MIT 8.333 *Statistical Mechanics I*，2013。第 8 讲用两种归一化推导了层级方程，第 11 讲把速度矩与宏观输运联系起来。[第 8 讲](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/resources/lecture-8/) · [第 11 讲](https://ocw.mit.edu/courses/8-333-statistical-mechanics-i-statistical-mechanics-of-particles-fall-2013/resources/lecture-11/)
- David Tong，*Lectures on Kinetic Theory*，2012。第 2 章 §2.1–2.2 对照阅读层级方程与碰前分子混沌假设。[剑桥大学讲义](https://www.damtp.cam.ac.uk/user/tong/kintheory/two.pdf)
- Govind Menon，*A Quick Introduction to Kinetic Theory*。第 3 章从两个硬球的例子推到多个硬球，给出了接触面上含双分子密度的通量。[布朗大学讲义](https://www.dam.brown.edu/people/menon/publications/notes/uc-notes.pdf)
- 管赵，《Boltzmann 方程（BE）的经典推导》，2024-10-22。所给附件中的碰撞增益、损失可与第 3 节对读。[知乎原文](https://zhuanlan.zhihu.com/p/2387339710)

## 知识关联

- [[cfd-liouville_equation|Liouville 方程]] 给出全体分子在相空间中的概率守恒，对部分分子的状态积分得到 BBGKY 层级。
- [[Boltzmann 方程]] 用二体散射和碰前统计描述稀薄气体，使单分子分布可以独立演化。
- [[Navier–Stokes 方程]] 追踪分布的低阶速度矩。当局部平衡近似适用时，动量通量中的非平衡部分可以用速度梯度计算。
