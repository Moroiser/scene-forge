# GitHub 开源项目调研：图像3D场景重建

> 调研日期：2026-05-06
> 目标：通过卫星图/普通照片重建三维场景结构

---

## 一、通用单图 → 3D 重建

### 1. TripoSR ⭐⭐⭐⭐⭐
- **GitHub**: https://github.com/VAST-AI-Research/TripoSR
- **来源**: VAST-AI + Stability AI
- **论文**: arXiv:2403.02151
- **原理**: 基于 LRM（Large Reconstruction Model）的 Transformer 前馈网络
- **输入**: 单张 RGB 图片
- **输出**: 带纹理的 3D Mesh
- **速度**: A100 上 <0.5 秒
- **显存**: ~6GB
- **许可**: MIT
- **评价**: 目前最快的单图 3D 重建方案，质量优秀，但偏向物体级（非大场景）

### 2. SPAR3D ⭐⭐⭐⭐
- **主页**: https://spar3d.github.io/
- **论文**: arXiv:2501.04689 (2025)
- **原理**: 先生成中间点云，再转 mesh，支持交互式编辑
- **输入**: 单张 RGB 图片
- **输出**: 3D 点云 → Mesh
- **特点**: 中间点云表示允许用户交互修改，SOTA 性能

### 3. Gen3DSR ⭐⭐⭐⭐
- **主页**: https://andreeadogaru.github.io/Gen3DSR/
- **原理**: 分治策略——先整体提取深度+语义，再逐物体精细重建
- **输入**: 单张 RGB 图片
- **输出**: 三角 Mesh 集合
- **特点**: 高度模块化，各模块可独立替换升级，无需端到端训练
- **评价**: 思路跟我们的需求很契合——先理解场景，再逐个重建

### 4. Flash3D ⭐⭐⭐⭐
- **论文**: arXiv:2406.04343
- **原理**: 从单目深度估计基础模型扩展为完整 3D 重建器，基于前馈高斯溅射
- **输入**: 单张图片
- **输出**: 3D Gaussian Splatting 场景表示
- **特点**: 泛化性强 + 高效，可直接做新视角合成

---

## 二、深度估计（核心基础模块）

### 5. Depth Anything V2 ⭐⭐⭐⭐⭐
- **GitHub**: https://github.com/DepthAnything/Depth-Anything-V2
- **发表**: NeurIPS 2024
- **模型大小**: Small(24.8M) / Base(97.5M) / Large(335.3M) / Giant(1.3B)
- **输入**: 单张 RGB 图片
- **输出**: 相对深度图（也支持 metric depth 版本）
- **集成**: HuggingFace Transformers / Apple Core ML
- **评价**: 当前最强单目深度估计基础模型，可作为 3D 重建管线的核心模块
- **相关扩展**:
  - Video Depth Anything（视频深度一致性）
  - Prompt Depth Anything（结合低分辨率 LiDAR 做 4K metric depth）

---

## 三、多视角重建（经典管线）

### 6. COLMAP ⭐⭐⭐⭐⭐
- **GitHub**: https://github.com/colmap/colmap
- **原理**: Structure from Motion (SfM) + Multi-View Stereo (MVS)
- **输入**: 多张未标定图片
- **输出**: 稀疏点云、稠密点云、相机位姿、Mesh
- **特点**: 摄影测量领域事实标准，精度最高，但速度慢
- **适用**: 有多角度照片时的最佳选择

### 7. OpenMVS ⭐⭐⭐⭐
- **GitHub**: https://github.com/cdcseacave/openMVS
- **原理**: 多视角立体稠密重建
- **输入**: COLMAP 输出的稀疏点云 + 相机参数
- **输出**: 稠密点云 + 纹理 Mesh
- **特点**: 跟 COLMAP 配合使用，企业级大规模处理能力

### 8. OpenSfM ⭐⭐⭐
- **GitHub**: https://github.com/mapillary/OpenSfM
- **来源**: Mapillary
- **原理**: Structure from Motion
- **输入**: 视频或图片集
- **输出**: 稀疏重建 + 相机位姿
- **适用**: 视频输入的场景

---

## 四、卫星图/航空影像专用

### 9. SAT2LoD2 (LOD2BuildingModel) ⭐⭐⭐⭐⭐ 【高度相关】
- **GitHub**: https://github.com/GDAOSU/LOD2BuildingModel
- **论文**: ISPRS Journal (2021) + ISPRS Congress (2022)
- **原理**: 卫星 DSM + 正射影像 → "分解-优化-拟合" → LoD-2 建筑模型
- **输入**: 卫星影像生成的 DSM + 正射影像
- **输出**: LoD-2 级别的 3D 建筑模型（带屋顶细节）
- **特点**:
  - 用深度学习做建筑检测
  - 网格化分解复杂建筑为基本矩形
  - 支持 OSM 数据辅助
  - 目前卫星→3D建筑最成熟的开源方案之一

### 10. Sat-MVSF (武汉大学) ⭐⭐⭐⭐
- **主页**: https://gpcv.whu.edu.cn/data/3d/mvs.html
- **原理**: 深度学习 MVS 框架，从多视角卫星影像做 3D 重建
- **输入**: 多视角光学卫星影像
- **输出**: 地表 3D 重建

### 11. Sat-DN ⭐⭐⭐
- **论文**: arXiv:2502.08352 (2025)
- **原理**: 多分辨率哈希网格 + 渐进式学习 + 深度/法线约束
- **输入**: 多视角卫星影像
- **输出**: 隐式表面表示
- **特点**: 建筑轮廓清晰、平面分布正确

### 12. AIM2PC ⭐⭐⭐⭐ 【高度相关】
- **论文**: arXiv:2503.18527 (2025)
- **全称**: Aerial Image to 3D Building Point Cloud Reconstruction
- **原理**: 从单张航空影像重建完整建筑 3D 点云
- **输入**: 单张航空/卫星影像
- **输出**: 建筑 3D 点云
- **特点**: 关注完整建筑几何（不只是屋顶），填补了数据集空白

### 13. satelliteimage-3d-scene-reconstruction
- **GitHub**: https://github.com/sumitraut7/satelliteimage-3d-scene-reconstruction
- **原理**: 经典 SfM + MVS（用 COLMAP），从 Google Earth 卫星图重建
- **输入**: Google Earth 多视角卫星截图
- **输出**: 稀疏/稠密点云
- **评价**: 教学性质项目，适合理解流程

---

## 五、点云/网格处理工具

### 14. Open3D ⭐⭐⭐⭐⭐
- **GitHub**: https://github.com/isl-org/Open3D
- **功能**: 点云处理、Mesh 操作、3D 可视化、TSDF 融合
- **语言**: C++ / Python
- **定位**: 3D 数据处理的标准库

### 15. MURRE (浙大) ⭐⭐⭐⭐
- **主页**: https://zju3dv.github.io/murre/
- **原理**: SfM 引导的单目深度估计 → 多视角融合 → TSDF 重建
- **输入**: 多视角图片
- **输出**: 完整 3D 重建
- **特点**: 将 SfM 稀疏结果作为深度估计的条件引导，巧妙结合传统和深度学习

---

## 六、推荐技术路线

根据你的需求（从卫星图/普通照片重建三维场景），建议分阶段推进：

### 阶段一：快速验证（MVP）
```
输入: 单张图片
├─ Depth Anything V2 → 深度图
├─ 深度图 + 原图 → 点云（Open3D）
└─ 点云 → Mesh（Open3D / Poisson 重建）
```
**优点**: 最简单，能快速看到效果
**局限**: 单张图的深度是相对值，尺度不准

### 阶段二：物体级重建
```
输入: 单张图片
├─ TripoSR / SPAR3D → 直接出 3D Mesh
└─ 可选：Gen3DSR 的分治策略
```
**优点**: 一步到位，效果好
**局限**: 偏物体级，大场景效果待验证

### 阶段三：卫星图专用
```
输入: 卫星影像 + DSM
├─ SAT2LoD2 → LoD-2 建筑模型
├─ 或 AIM2PC → 建筑点云
└─ Open3D 后处理
```
**优点**: 专为卫星图设计，有建筑先验
**局限**: 需要 DSM 数据

### 阶段四：多视角精重建
```
输入: 多角度照片
├─ COLMAP → 稀疏重建
├─ OpenMVS → 稠密重建
└─ 或 MURRE → 端到端深度引导重建
```
**优点**: 精度最高
**局限**: 需要多张照片，计算量大

---

## 七、输入输出格式建议

| 格式 | 说明 | 适用场景 | 工具 |
|------|------|----------|------|
| **深度图 (Depth Map)** | 每像素一个深度值 | 单图快速预览、相对结构 | Depth Anything V2 |
| **点云 (Point Cloud)** | .ply / .pcd / .xyz | 3D 可视化、测量 | Open3D, COLMAP |
| **Mesh** | .obj / .glb / .fbx | 渲染、3D 打印、游戏 | TripoSR, OpenMVS |
| **DSM/DEM** | GeoTIFF | 地理信息分析 | 卫星图专用 |
| **LoD-2 模型** | CityGML / OBJ | 城市级建模 | SAT2LoD2 |
| **3D Gaussian** | .ply (自定义) | 实时渲染 | 3DGS 系列 |

**推荐起步**: 深度图 → 点云 → Mesh，这条路径最直观，工具链最成熟。
