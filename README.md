# Image 3D Scene Reconstruction | 图像3D场景重建

> Reconstruct 3D scenes from satellite images or photos. 通过卫星图或普通照片重建3D场景结构。

## 项目状态

- **阶段：** MVP 验证中（DA3Metric-Large 已可用）
- **核心引擎**: DA3Metric-Large（Depth Anything 3），已安装，已下载模型
- **首次测试**: ✅ 2026-05-06 石塔照片 3D 重建成功（140K 点云，推理 ~1s）
- **创建时间：** 2026-05-06

## 核心想法

通过机器视觉、深度估计等技术，从一张或多张图片（卫星图、全景图、普通照片）中重建三维场景：

- **输入**：卫星图 / 城市全景图 / 房屋照片
- **输出**：三维模型 / 深度图 / 点云 / 场景结构
- **精度目标**：不追求完美精确，但要逐步逼近准确

## 应用场景

- 从卫星图重建城市建筑群的三维结构
- 从房屋外观照片估算房屋立体结构
- 从全景图恢复场景的空间布局
- 历史照片的三维场景还原

## 技术方向

| 技术 | 用途 | 代表方法 |
|------|------|----------|
| 单目深度估计 | 从单张图片推断深度 | MiDaS, DPT, Depth Anything |
| 多视角立体视觉 | 从多张图片重建三维 | MVS, NeRF, 3D Gaussian Splatting |
| 卫星图三维重建 | 从卫星影像生成 DSM/DEM | StereoSat, SatMVS3D |
| 点云处理 | 处理和优化三维点云 | Open3D, PCL |
| 神经辐射场 | 隐式三维表示 | NeRF, Instant-NGP |
| 3D 高斯溅射 | 实时三维渲染 | 3DGS, SuGaR |

## 可能的技术栈

- **深度估计**：Depth Anything V2, MiDaS, ZoeDepth
- **三维重建**：COLMAP, OpenMVS, NeRF/3DGS
- **点云处理**：Open3D, PCL
- **卫星图处理**：GDAL, rasterio
- **框架**：PyTorch, OpenCV

## 项目目录

```
image-3d-scene-reconstruction/
├── README.md           # 项目总览（本文件）
└── references/         # 参考资料（文献、论文笔记）
    ├── amazon-lpm-building-polygon.md  # LPM: LLM 直接生成建筑多边形
    ├── github-3d-recon-survey.md       # GitHub 开源项目调研（15个项目+技术路线）
    └── existing-assets-survey.md       # 现有资产盘点（YOLO项目+GPU环境）
```

## 待讨论

- [ ] 确定第一个 MVP 场景（卫星图？房屋照片？）
- [ ] 确定输入形式（单张 vs 多张）
- [ ] 确定输出格式（点云 / 网格 / 深度图 / NeRF）
- [ ] 调研现有开源方案
- [ ] 确定硬件需求（是否需要 GPU）

## Agent Handoff Log

| 时间 | Agent | 操作 |
|------|-------|------|
| 2026-05-06 03:52 | 小H | 创建项目目录和 README |
| 2026-05-06 12:23 | 小H | 创建 references/ 目录，收录 Amazon LPM 论文 |
| 2026-05-06 12:30 | 小H | GitHub 开源项目调研，收录 15 个项目到 github-3d-recon-survey.md |
| 2026-05-06 12:35 | 小H | 盘点现有资产：DA3Metric-Large 已可用，1060 6GB 可跑 |
| 2026-05-06 12:55 | 小H | 首次 MVP 测试成功：石塔照片→深度图+点云(140K)，GPU 推理 ~1s |
