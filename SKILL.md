---
name: operator-visualization
description: >
  生成一个算子代码流程可视化的html文件
---

## 1 算子功能，计算公式，输入输出

- 根据算子代码分析算子的功能、计算公式（如果有分支用箭头表示）、输入输出
- 如果给了模型框架代码，分析算子prefill和decode阶段的常用shape，模型中哪几层会用到该算子，各个shape会调几次，如果需要config.json可以搜索或拉取huggingface配置

## 2 cube核和vector核负责计算的任务，计算流程图，计算算法

- 分析cube核和vector核分别负责计算公式中的哪些部分
- 画出计算流程图（标出输入和输出，计算步旁边标上该步骤由aiv或者aic负责，并标上对应的算子代码位置，流程要准确、清晰，箭头方向不能错，每个输入在哪一步搬入了要在对应步标出，不能漏）
- 分析计算算法（主要是vector核负责的部分的计算算法，cube核一般就是矩阵乘）

## 3 分块策略

- 如何进行分块，stage数如何设置（写清楚BLOCK_M，BLOCK_N，BLOCK_K，MAD_M，MAD_N，MAD_K还有vecotr的等等分块，以及各个stage数是如何得到的，他们是根据什么参数计算出来的）
- 列出常用的shape的具体分块大小，stage数量

## 4 调度策略

- 各分块是如何分配给各个cube/vector核的
- 需不需要splitK，需要的话numKSplits如何计算
- 哪些分块驻留/复用、什么条件下不重复搬运
- 每个wave/phase算哪些分块
- 何时预取、预取多深（触发时机与stage深度）
- 列出常用shape的具体策略

## 5 同步策略

- 核内同步
- 核间同步

## 6 耗时估计

- mad、vec
- mte2、mte3

- 无法准确估计的耗时
  - 同步
  - bank冲突
  - L2cache优化

## 7 动画演示