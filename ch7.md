# 第7章 分子生成与构象：合法、合理、可用三道关

**一句话**：`molecular generation` 要同时过 `SMILES` 或 `molecular graph` 的合法性、三维 `conformation generation` 的合理性与性质验证的可用性三道关。

**为什么需要它**：生成一千个「看起来像分子」的字符串很容易，其中能稳定存在、构象合理、性质达标的是少数。药物发现要的是后者。生成模型若只优化形式合法，会大量产出化学上不稳定的结构，筛选成本反而上升。

**核心结构**：分子表示有三条路线——`SMILES` 字符串用自回归或语言模型生成；`molecular graph` 用 `graph generation` 逐边构造，天然保证价键合法；三维构象用 `diffusion model` 直接生成坐标，`GeoDiff` 是代表。`variational autoencoder` 把分子编码到 `latent space` 再解码，便于连续优化。`Junction Tree Variational Autoencoder` 在子结构层面生成，保证化学子片段合法。

**关键设计**：把「合法」与「合理」分开验证。合法看价键与 `SMILES` 语法，合理看三维构象的能量与稳定性，可用看目标 `molecular property`。`denoising` 式扩散生成提供多样性，但要把生成结果交给 `DFT` 或 `interatomic potential` 回验后再排序。

**拆解**

### 1. 字符串表示
`SMILES` 生成直接借用语言模型工具链，但字符串合法不等于结构合理，且对构象无能为力。

### 2. 图表示
`graph generation` 逐节点逐边生成，价键约束容易写进解码器；`Junction Tree Variational Autoencoder` 在子图上操作，减少无效结构。

### 3. 几何扩散
`GeoDiff` 用等变 `diffusion model` 生成三维构象，把 `denoising` 过程约束在物理合理的几何分布上；`conformation generation` 的质量直接决定后续性质预测。

### 4. 筛选与回验
生成候选经 `screening` 排序后，用 `DFT`、`interatomic potential` 或实验验证；`active learning` 决定哪些候选值得昂贵验证。

**今天怎么做**：搭三段流水线——生成、几何回验、性质排序；每段单独设通过率指标，不要只看生成数量。

<div class="chapend" markdown="1">

**容易误解的地方**：以为生成模型的 `accuracy` 高就等于候选可用。形式合法的分子大多没有合成价值，真正的瓶颈在合理性与可合成性。

**记住这一句**：合法只是入场券，合理才值得算，可用要靠实验；三道关缺一不可。

</div>
