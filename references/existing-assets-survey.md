# 现有资产盘点：YOLO 项目 + 硬件环境

> 调研日期：2026-05-06

---

## 一、已有深度估计模型：DA3Metric-Large ⭐⭐⭐⭐⭐

**来源**: camera-yolo-operator 技能（ByteDance / Depth Anything 3）
**版本**: depth-anything-3 v0.1.1
**模型大小**: 1.3GB
**已下载**: ✅（`~/.cache/huggingface/hub/models--depth-anything--DA3Metric-Large/`）

### 能力远超"深度估计"

DA3Metric-Large 不只是输出深度图，它的 `Prediction` 输出包含：

| 字段 | 说明 | 用途 |
|------|------|------|
| `depth` | 米制深度图 [N, H, W] | 点云生成、距离测量 |
| `extrinsics` | 相机外参 [N, 4, 4] | 多视角对齐、SfM |
| `intrinsics` | 相机内参 [N, 3, 3] | 3D 投影 |
| `gaussians` | 3D Gaussian Splatting 参数 | 直接 3D 重建！ |
| `conf` | 置信度图 | 过滤不可靠区域 |
| `sky` | 天空 mask | 场景分割 |

### CLI 命令（已可用）

```bash
# 单张图片 → 3D 点云 + GLB
python3 -m depth_anything_3.cli image photo.jpg --export-dir output/ --export-format glb

# 多张图片 → 融合 3D 场景
python3 -m depth_anything_3.cli images ./photos/ --export-dir output/

# COLMAP 数据 → 深度引导重建
python3 -m depth_anything_3.cli colmap ./colmap_data/ --export-dir output/
```

### 关键参数

- `--process-res 504`: 处理分辨率（默认 504，1060 可用）
- `--num-max-points 1000000`: 最大点云点数
- `--conf-thresh-percentage 40`: 置信度过滤百分位
- `--export-format glb`: 输出格式（glb/ply）
- `--device cuda`: 设备

### 对 image-3d-scene-reconstruction 项目的意义

**DA3Metric-Large 就是我们的 MVP 核心引擎！** 单张图片直接出：
- 深度图 → 点云 → GLB 3D 模型
- 支持多图融合
- 支持 COLMAP 数据输入
- 内置 3DGS（3D Gaussian Splatting）能力

不需要额外装 Depth Anything V2，我们已经有更新更强的 V3。

---

## 二、GPU 环境

| 项目 | 值 |
|------|-----|
| GPU | NVIDIA GeForce GTX 1060 Mobile |
| 显存 | 6GB GDDR5 |
| CUDA | 12.2（驱动） / 12.1（PyTorch） |
| 驱动版本 | 535.288.01 |
| PyTorch | 2.5.1+cu121 |
| 当前占用 | ~139MiB（桌面），可用 ~5.8GB |

### 1060 能跑什么？

| 模型 | 能否运行 | 备注 |
|------|---------|------|
| DA3Metric-Large (depth) | ✅ 可以 | 默认 504 分辨率，~2-3GB 显存 |
| DA3Metric-Large (3DGS) | ⚠️ 可能吃紧 | 点云数量调低（50万以下） |
| TripoSR | ⚠️ 勉强 | 需要 ~6GB，可能需降低分辨率 |
| SPAR3D | ⚠️ 勉强 | 类似 TripoSR |
| COLMAP | ✅ 可以 | 主要吃 CPU 和内存 |
| YOLO26s | ✅ 可以 | 已在用 |

### 建议
- **MVP 阶段**: 直接用 DA3Metric-Large，504 分辨率足够验证效果
- **进阶**: 考虑降级到 DA3Metric-Base 或 Small 节省显存
- **精度提升**: 后期可考虑用服务器（无 GPU 限制）或云 GPU

---

## 三、已安装的关键依赖

```
depth-anything-3==0.1.1    # 深度估计 + 3D 重建
open3d                      # 点云处理
pycolmap                    # COLMAP Python 绑定
trimesh                     # Mesh 处理
ultralytics>=8.0.0          # YOLO
torch>=2.0.0                # PyTorch
opencv-python>=4.8.0        # 图像处理
```

⚠️ `gsplat`（3DGS 渲染）未安装，如需 3DGS 渲染需额外安装：
```bash
pip install git+https://github.com/nerfstudio-project/gsplat.git@0b4dddf04cb687367602c01196913cde6a743d70
```

---

## 四、结论

**不需要从零开始。** YOLO 项目的 DA3Metric-Large 已经是一个完整的单图→3D 重建管线：

```
单张图片 → DA3Metric-Large → 深度图 + 相机位姿 + 3DGS → GLB/PLY 输出
```

建议 MVP 路径：
1. 找一张房子/城市的图片
2. 跑 `python3 -m depth_anything_3.cli image photo.jpg`
3. 用 MeshLab/Blender 打开 GLB 看效果
4. 逐步优化（多图融合、分辨率、后处理）
