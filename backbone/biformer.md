# BiFormer

> BiFormer: Vision Transformer with Bi-Level Routing Attention

<img src="https://s2.loli.net/2023/04/01/dUeFPrIaXg8mZEK.png" alt="image-20230401160002020"  />

## 摘要

attention是[ViT](vit.md)里面起到重要作用的工具，用来捕获长距离依赖，（之前可能用RNN去处理长距离依赖）；但是注意力机制也带了很大的计算开销，需要占用大量内存来进行计算。一些方法也被提出来降低注意力机制的算力要求，主要是将和内容无关的稀疏性引入到注意力中，像一些局部稀疏化注意力机制的方法，axial stripes，dilated windows等。

和这些方法不同，作者提出的BiFormer采用了双层路由注意力机制（Bi-Level Routing Attention, BRA），通过内容感知的方式动态分配计算资源。对于每个查询（query），首先在粗粒度的区域级别过滤掉不相关的键值对，然后在剩余的候选区域（路由区域）的并集上应用细粒度的token-to-token注意力。这种方法既节省了计算和内存，又只涉及GPU友好的密集矩阵乘法运算。

## 介绍

### axial stripes

将注意力权重限制在沿着输入张量的不同轴向形成的条纹区域，这样可以减少注意力权重的数量，从而降低计算量。

### dilated Windows

通过使用dilated convolution 膨胀卷积来扩大注意力操作的视野，以减少注意力权重的数量和计算量。膨胀卷积通过在卷积核的元素之间插入空洞（跳过某些像素），可以在不增加参数的情况下扩大感受野，应用到注意力窗口中可以让模型在固定窗口大小下捕获更广范围的上下文信息。