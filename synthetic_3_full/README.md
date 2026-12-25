# synthetic_3_full · 镂空与细结构

[下载完整 ZIP（1.56 GiB）](https://github.com/simple291/PresenceGS-Datasets/releases/download/synthetic_3_full/synthetic_3_full.zip) · [逐文件 SHA-256](https://github.com/simple291/PresenceGS-Datasets/releases/download/synthetic_3_full/synthetic_3_full.files.sha256) · [附件校验值](SHA256SUMS) · [固定测试视角](test_views.json) · [来源](../SOURCES.md#合成数据原始包)

七个不透明物体场景共 **840 张 RGB 图像，735 训、105 测**。物体放在铺有桌布的圆桌上，相机从三圈不同高度拍摄。每帧同时提供保留孔洞和填实孔洞的掩码，便于测量粗轮廓对细杆、枝叶和镂空区域的影响。

| 场景 ID | 主要内容 | 宽 × 高 | 训练 / 测试 |
|---|---|---:|---:|
| `flowers` | 花瓶、九枝花、细茎和叶片 | 1200 × 1600 | 105 / 15 |
| `hollow_sculpture` | 多层镂空套球、中轴与底座 | 1200 × 1600 | 105 / 15 |
| `plastic_basket` | 长方形收纳篮、竖槽、提手孔和内部物体 | 1600 × 1200 | 105 / 15 |
| `potted_plant` | 盆栽、分叉树枝和密集叶片 | 1200 × 1600 | 105 / 15 |
| `relief_art` | 带透孔和双面浮雕的圆盘、木座 | 1200 × 1600 | 105 / 15 |
| `trash_bin` | 菱形金属网桶和三个纸团 | 1200 × 1600 | 105 / 15 |
| `woven_basket` | 编织篮、绞股提手和水果 | 1200 × 1600 | 105 / 15 |

![七个场景的多视角图像、镂空区域与更换房间和桌布后的结果](overview.jpg)

## 下载与读取

从[独立发布页](https://github.com/simple291/PresenceGS-Datasets/releases/tag/synthetic_3_full)下载 ZIP 和逐文件清单。ZIP 共 1,669,840,791 字节，展开后 7,211 个文件合计 2,078,207,179 字节。将两个附件放在同一工作目录，按下列命令解压。需要校验时参阅[通用校验步骤](../README.md#原始包校验)。

```shell
python -m zipfile -e synthetic_3_full.zip Datasets
```

以 `Datasets/synthetic_3_full/woven_basket/` 为例。按文件名排序，第 8、16、…、120 张用于测试，其余 105 张用于训练。没有预设验证集。拟合时按 `poses.json` 中的 `frames[].split` 选择 `train`。下列路径均相对于场景目录。

| 路径 | 内容 |
|---|---|
| `image/01_000008.png` | 第一个测试机位的 RGB |
| `image_mask/01_000008.png.png` | 保留真实镂空的物体轮廓，与对应的 `_S.png` 一致 |
| `image_mask_filled/01_000008.png.png` | 填实孔洞的粗掩码，覆盖 S 和 H 的并集。两种掩码的文件名均保留双扩展名 |
| `poses.json` | 宽、高、内参 K、逐帧文件名、训练测试划分、w2c、c2w 和相机中心 centre |
| `sparse/0/` | COLMAP PINHOLE 文本相机、位姿和 16,000 点的物体初始点云 `points3D.ply` |
| `background_init/points3D.ply` | 房间和圆桌等背景的初始点云。需要替换时请操作场景副本 |
| `pose_check.json`、`scene_meta.json` | 投影一致性、生成参数、相机与测试帧信息 |

相机仰角约为 8°、26° 和 46°。使用 OpenCV / COLMAP 坐标系，世界 z 轴向上，相机 x 向右、y 向下、z 向前，`x_cam = R x_world + t`。像素中心位于整数加 0.5 的位置。请按各场景标定读取分辨率，`plastic_basket` 为横图。

## 评测真值

`eval_gt/` 仅用于评测。下表的后缀添加到图像主文件名，例如 `eval_gt/01_000008_depth.png`。

| 机位范围 | 后缀 | 含义 |
|---|---|---|
| 全部 120 个 | `_S`、`_alpha` | 二值物体轮廓与 8 位亚像素覆盖率。覆盖率值大于等于 128 的像素属于 S |
| 全部 120 个 | `_H` | 视线穿过物体包络且未命中物体的区域，可看到背景 |
| 全部 120 个 | `_P`、`_G` | 与透明场景评测兼容。全部物体均不透明，因此 P 与 S 相同，G 为空 |
| 仅 15 个测试机位 | `_bgonly`、`_swap`、`_swap_bgonly` | 原背景、换房间和桌布纹理后的图像、换纹理后背景。空背景保留物体投影 |
| 仅 15 个测试机位 | `_depth` | 16 位物体表面深度。正值除以 1000 得相机坐标 z，0 表示没有物体 |

报告结果时请注明使用了哪种训练掩码。H 的定义随物体而变，篮筐使用不开孔的外形，浮雕使用圆盘板，雕塑使用外层球。枝叶和花卉使用花盆或花瓶及周围几何包络，缝隙边界取决于这一约定。个别机位的 H 可以为空。

## 生成说明

ZIP 内含原始 `README.txt` 和逐场景 `preview/`。这些图像由程序对距离场做光线步进求交生成，含软阴影和环境光遮蔽，采用 2 × 2 超采样。光照使用一盏平行光与环境光，不含互反射或焦散。

预生成数据可直接读取。`scripts/` 中的生成、预览、打包及调度脚本按原工程归档。重新生成需要另备 RAE 工程的 `scene/colmap_loader.py` 与脚本依赖。`run_synth3.sh` 使用原机器的目录和双卡配置，运行前请先调整。生成器会清理同名输出目录，重新生成时请指定新的输出位置。
