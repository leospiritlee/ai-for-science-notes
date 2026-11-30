# 第9章 神经天气预测：快是优势，守恒是软肋

**一句话**：从 `GraphCast` 到 `GenCast`、`FourCastNet` 与 `Pangu-Weather`，神经天气模型把 `medium-range` 预报变成一次前向，但极端事件与物理守恒仍需单独验证。

**为什么需要它**：传统 `numerical weather prediction` 要解全球 `PDE`，跑一次中期预报在超算上要很长时间；神经模型训练完成后一次 `inference` 就能给出 `global weather` 预报，速度优势巨大。这让集合预报与高频更新变得可行。但速度不代替可靠性：平均指标好看的模型，可能在极端天气与长期漂移上显著弱于业务系统。

**核心结构**：`GraphCast` 在网格上用 `graph neural network` 做确定性中期预报；`GenCast` 用 `diffusion model` 生成 `ensemble forecasting`，给出概率分布而不是单一路径；`FourCastNet` 用自适应 `Fourier Neural Operator` 在频域做全局建模；`Pangu-Weather` 用三维 `transformer` 分层处理。训练数据来自 `reanalysis` 资料，评测要同时看平均技能、极端事件与集合离散度。

**关键设计**：把「平均指标」与「可信度」分开。预报技能看与 `reanalysis` 的误差，`predictability` 看集合是否覆盖真实结果，`calibration` 看概率是否可信。神经模型若不满足物理守恒，长期积分会漂移；`physics-informed` 约束与保守变量设计是缓解手段。

**拆解**

### 1. 网格与图
全球网格天然是图，`message passing` 在局部邻域传播信息，多步覆盖全球；`attention` 与 `spectral` 卷积补足长程依赖。

### 2. 确定性与集合
确定性预报给一条路径，集合预报给分布；`GenCast` 的扩散式集合能表达不确定性，但离散度要校准才可信。

### 3. 与数值模式分工
神经模型擅长快与统计技能，`NWP` 擅长物理一致与极端事件；工程上更常见的是混合而非替代。

### 4. 验证分层
按区域、季节与极端事件分层看 `benchmark`，不要被总体平均误差掩盖；`reanalysis` 本身也有误差，不是绝对真值。

**今天怎么做**：把平均误差、极端事件命中率与集合 `calibration` 做成三张图一起看；没有集合与分层验证的预报不要上线。

<div class="chapend" markdown="1">

**容易误解的地方**：以为 `weather prediction` 的均方误差低就能替代业务数值模式。极端事件、物理守恒与长期漂移是另一套指标，通常更关键。

**记住这一句**：快是神经天气模型的入场券，可信才是它的上岗证；平均技能不等于业务可用。

</div>
