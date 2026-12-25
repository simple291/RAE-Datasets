# synthetic2_all · 透明杯与水瓶

[下载完整 ZIP（541.30 MiB）](https://github.com/simple291/PresenceGS-Datasets/releases/download/synthetic2_all/synthetic2_all.zip) · [逐文件 SHA-256](https://github.com/simple291/PresenceGS-Datasets/releases/download/synthetic2_all/synthetic2_all.files.sha256) · [附件校验值](SHA256SUMS) · [固定测试视角](test_views.json) · [来源](../SOURCES.md#合成数据原始包)

六个光线追踪场景共 **576 张 RGB 图像，504 训、72 测**。每个场景给出两圈已标定的相机，以及同一机位下更换房间纹理前后的结果。适合分别检查玻璃折射、液体吸收、内部物体和不透明标签的重建效果。

| 场景 ID | 主要内容 | 宽 × 高 | 训练 / 测试 |
|---|---|---:|---:|
| `bottle_label` | 空瓶、瓶盖和环绕瓶身 300° 的标签 | 448 × 640 | 84 / 12 |
| `bottle_marbles` | 无标签瓶、瓶盖和四颗弹珠 | 448 × 640 | 84 / 12 |
| `bottle_water` | 收腰瓶、水、瓶盖和正面标签 | 448 × 640 | 84 / 12 |
| `cup_label` | 锥形玻璃杯和外壁标签 | 512 × 512 | 84 / 12 |
| `cup_straw` | 直筒玻璃杯、条纹吸管和两个球 | 512 × 512 | 84 / 12 |
| `cup_tea` | 约三分之二杯茶、吸管和杯底的球 | 512 × 512 | 84 / 12 |

![六个合成场景的多视角图像、真值分区及换房间纹理结果](overview.jpg)

## 下载与读取

从[独立发布页](https://github.com/simple291/PresenceGS-Datasets/releases/tag/synthetic2_all)下载 ZIP 和逐文件清单。ZIP 共 567,598,183 字节，展开后 7,548 个文件合计 665,561,034 字节。将两个附件放在同一工作目录，按下列命令解压。需要校验时参阅[通用校验步骤](../README.md#原始包校验)。

```shell
python -m zipfile -e synthetic2_all.zip Datasets
```

以 `Datasets/synthetic2_all/cup_tea/` 为例。每景有 96 个机位，按文件名排序，第 8、16、…、96 张用于测试，其余用于训练。没有预设验证集。拟合时读取 `poses.json` 的 `frames[].split`，仅使用 `train`。下列文件与目录都相对于场景目录。

| 路径 | 内容 |
|---|---|
| `image/01_000008.png` | 第一个测试机位的 RGB |
| `image_mask/01_000008.png.png` | 整体二值轮廓，包含透明区域和杯垫。文件名保留双扩展名 |
| `poses.json` | 内参 K、逐帧文件名、训练测试划分、w2c、c2w 和相机中心 centre |
| `sparse/0/` | COLMAP PINHOLE 文本相机、位姿和物体初始点云 `points3D.ply` |
| `background_init/points3D.ply` | 背景阶段的 64,000 个初始点。需要替换点云时请操作场景副本 |
| `pose_check.json`、`scene_meta.json` | 投影一致性、场景参数、房间纹理与测试帧信息 |
| `eval_gt/` | 所有机位的评测真值，仅供评测 |

使用 OpenCV / COLMAP 坐标系。世界 z 轴向上，相机 x 向右、y 向下、z 向前，世界到相机的变换为 `x_cam = R x_world + t`，像素中心位于整数加 0.5 的位置。

## 评测分区

以下后缀添加到图像主文件名，例如 `eval_gt/01_000008_L.png`。每个机位有 8 张区域掩码和 3 张彩色参考图。

| 后缀 | 含义 |
|---|---|
| `_S`、`_G`、`_P`、`_H` | 物体轮廓、首次命中玻璃或液体、首次命中不透明物体、孔洞。本批 H 为空 |
| `_T`、`_I`、`_K` | 首次命中玻璃后，光路最终到达房间、物体的不透明部分或杯垫 |
| `_L` | 首次命中玻璃且光路穿过液体，可与其他光路分区重叠 |
| `_bgonly`、`_swap`、`_swap_bgonly` | 原房间空背景、更换房间纹理后重新追踪的图像、新房间空背景 |

`image_mask/` 是生成器提供的真实轮廓，与对应的 `_S.png` 完全一致。使用这些掩码监督训练时，请报告为已知轮廓设置。各分区按子像素覆盖率分别阈值化，边界处可有重合。

## 复现实验时的区别

本包保留生成时的目录和文件名。论文固定 24 景中的第 22–24 景对应 `bottle_label`、`cup_label` 和 `cup_tea`。需要适配后的目录、`adaptation_manifest.json` 或 `split.json` 时，请选用[论文测试批次](../README.md#论文测试批次)。

ZIP 内的 `README.txt` 记录了完整生成参数。`preview/` 含逐场景预览。生成脚本模拟折射、全反射和介质吸收，仅在第一界面叠加菲涅尔反射，不含阴影、焦散或互反射。内物体初始点来自真实位置加噪声，不能代表真实折射场景中的运动恢复结构误差。

预生成数据可直接读取。`scripts/` 保留原开发脚本，重新生成需另备 RAE 工程的 `scene/colmap_loader.py` 和脚本依赖，并按原工程目录配置路径。生成器会清理同名输出目录，重新生成时请指定新的输出位置。
