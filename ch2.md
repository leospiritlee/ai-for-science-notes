# 第2章 表示决定上限：序列、图、构象、网格与函数空间

**一句话**：科学问题的 `representation learning` 不是选个编码器，而是决定哪些物理不变量被保留、哪些被丢掉。

**为什么需要它**：同一个分子可以写成 `SMILES` 字符串、画成 `molecular graph`、展开成三维 `molecular conformation`；同一个流体可以写成网格上的数值场，也可以看成两个函数空间之间的映射。选哪种表示，等于先决定了模型能看到什么。把三维问题压成二维拓扑，手性信息就没了；把网格当普通图片卷积，换网格就失效。后面再强的模型也补不回表示层丢掉的东西。

**核心结构**：五类表示对应五类任务。`sequence` 与 `multiple sequence alignment` 适合蛋白质，把进化信息编码进 `attention`；`molecular graph` 把原子当节点、键当边，适合 `property prediction`；三维构象保留几何，适合 `interatomic potential` 与 `conformation generation`；网格表示适合 `weather forecasting` 这类规则场；`function space` 表示适合学 `solution operator`，把 `PDE` 的解看成函数到函数的映射。每一类表示都自带归纳偏置：序列假设顺序有意义，图假设邻接有意义，几何假设距离与角度有意义。

**关键设计**：表示选择要匹配任务的不变量。预测与旋转无关的标量性质，用 `E(3)-Equivariant` 或 `SE(3)` 架构；预测矢量场，输出本身要随坐标变换；学 `PDE` 的解算子，要在 `function space` 上定义映射而不是固定维度的向量。表示一旦定错，训练再充分也只是在错的空间里逼近。

**拆解**

### 1. 序列表示
`amino acid` 串与 `MSA` 把进化共变写进输入，蛋白质结构预测的第一步就是把这条序列编码成成对表示。序列表示的优势是数据量大，劣势是几何要由模型自己重建。

### 2. 图表示
`molecular graph` 把化学结构自然编码成节点与边，`Neural Message Passing` 通过邻域聚合学到原子环境。图表示对键的合法性天然友好，但三维信息要靠额外坐标补。

### 3. 三维构象与几何
`SchNet`、`GemNet` 与 `GeoDiff` 直接在三维坐标上工作，把距离、角度与方向编码进消息。几何表示最贴近物理，代价是对构象质量敏感。

### 4. 网格与函数空间
规则网格让 `convolution` 与 `Fourier Neural Operator` 的 `spectral` 卷积高效；`DeepONet` 与 `neural operator` 则把输入输出都看成函数，跳出固定离散化。

**今天怎么做**：拿到问题先列不变量清单——哪些变换不该改变答案；再按清单选表示。若任务同时需要几何与拓扑，考虑多表示融合而不是硬压成一种。

<div class="chapend" markdown="1">

**容易误解的地方**：以为表示只是数据格式问题。表示其实是物理假设的载体，`graph neural network` 与 `transformer` 的差别不只是架构，更是「你认为什么结构是重要的」。

**记住这一句**：选表示就是选不变量；表示错了，模型只是在错误的空间里更精确地犯错。

</div>
