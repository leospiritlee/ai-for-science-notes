# 第6章 分子表示与性质预测：几何越准，回归越稳

**一句话**：从 `Neural Message Passing` 到 `SchNet`、`Directional Message Passing` 与 `GemNet`，分子性质预测的进步主线是把三维几何更准确地写进消息。

**为什么需要它**：`quantum chemistry` 里一个能量或力的标签要靠 `DFT` 算很久，而药物与材料筛选要扫几十万候选。用 `surrogate model` 替代昂贵计算是科学智能最直接的商业价值，但前提是表示要足够准——把原子邻域的几何压扁，能量预测就会系统性偏差。

**核心结构**：`Neural Message Passing` 把原子当节点、键当边，通过多轮邻域聚合得到分子表示；`SchNet` 用连续滤波把距离编码进卷积；`Directional Message Passing` 与 `GemNet` 引入方向与角度，捕捉键角与二面角的影响；`interatomic potential` 直接预测能量与力，服务于 `molecular dynamics`。这条线的基本假设是：局域环境决定局域性质，远程作用通过多轮传递覆盖。

**关键设计**：几何信息要通过 `E(3)-Equivariant` 或方向基函数进入模型，不能靠坐标的裸拼接。力和能量要一起学，力是能量的负梯度，把两者放进同一个可微框架能保证物理一致性。数据分布要覆盖目标化学空间，训练在有机小分子上的模型拿去预测 `crystal structure` 会失效。

**拆解**

### 1. 拓扑消息传递
`molecular graph` 上的 `message passing` 学原子环境，适合二维性质；但手性与构象差异会被压掉。

### 2. 距离与连续滤波
`SchNet` 把距离作为连续函数输入，保留了键长的连续变化，比离散键类型更贴近物理。

### 3. 方向与角度
`Directional Message Passing` 与 `GemNet` 显式编码方向，让键角与角度依赖可学；这是从「谁挨着谁」到「怎么摆着」的升级。

### 4. 能量与力的一致性
`interatomic potential` 若同时输出能量与力，应保证力是能量的梯度；否则 `molecular dynamics` 里会出现能量不守恒。

**今天怎么做**：先确认候选化学空间与训练 `dataset` 是否同分布，再选几何表示；若要做动力学，优先选能量力一致的可微势。

<div class="chapend" markdown="1">

**容易误解的地方**：以为图模型天然懂三维。`molecular graph` 只编码连接关系，几何要靠坐标与方向显式补上，补的方式决定精度上限。

**记住这一句**：性质预测的天花板是几何表示；把角度和方向写进消息，才谈得上物理可信。

</div>
