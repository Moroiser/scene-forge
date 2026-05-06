# Rethinking Language Models for Building Outline Extraction from Remote Sensing Imagery

- **来源**: Amazon Last Mile (Amazon Science)
- **发表**: CVPR 2026 EarthVision Workshop
- **作者**: Kuanren Qian, Yang He, Mohamed Moustafa
- **链接**: https://cdn.amazon.science/aa/3c/d4ea78084f199eaf08743fc57e50/scipub-approval152134-45892548-rethinking-language-models-for-building-outline-extraction-from-remote-sensing-imagery.pdf
- **收录日期**: 2026-05-06

## 核心思路

把建筑轮廓提取重新定义为**"下一个坐标预测"问题**，用 decoder-only LLM 直接生成建筑多边形顶点坐标序列，完全不需要后处理。

## 模型架构：LPM（Large Polygon Language Model）

- **视觉编码器**: SAM2 预训练 encoder，多层级特征融合 + PSP 模块
- **语言解码器**: DistilledGPT2（82M 参数）
- **坐标 token 化**: 自定义 `<INDEX=i>` token（i=0~N-1），x/y 共享同一套 token，交替预测
- **序列化规则**:
  - 建筑排序：按到左上角最小距离排序
  - 顶点排序：每个建筑内顺时针排列，从离左上角最近的点开始
  - `<SEP>` 分隔不同建筑，`<SOS>`/`<EOS>` 标记起止

## 关键创新

1. **Triplet Loss 正则化** — 距离感知的 token 嵌入，让空间上更近的坐标 token 在嵌入空间中也更近
2. **高斯平滑损失** — 对坐标预测用高斯分布做 soft target，应对遥感标注噪声
3. **两阶段训练** — 先冻结 SAM2 和 GPT2 只训练融合模块，再端到端微调

## 实验结果

| 数据集 | IoU | PoLiS | 亮点 |
|--------|-----|-------|------|
| INRIA | 80.16% | 0.749 | PoLiS 比 Pix2Poly 好 61% |
| SpaceNet2 | 83.80% | 1.255 | — |
| CrowdAI | 95.11% | 0.328 | — |
| WHU | 88.69% | 0.648 | — |

- 跨域泛化明显优于 Pix2Poly
- 顶点数量接近最优（Nratio ≈ 1.0）
- 推理速度：2.09 fps/GPU，8 GPU 下 16.70 fps

## 对本项目的启发

- LLM 可以直接用于结构化几何生成任务，不仅是 NLP
- 坐标序列化策略（排序规则）对结果影响巨大
- 遥感 → 建筑轮廓 → 三维结构是一条可行路径
- 轻量级模型（82M）也能取得 SOTA，不必追求大模型
