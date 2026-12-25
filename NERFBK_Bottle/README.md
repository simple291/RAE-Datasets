# NERFBK_Bottle · NeRFBK 实拍透明瓶

[下载完整 ZIP](https://github.com/simple291/PresenceGS-Datasets/releases/download/NERFBK_Bottle/NERFBK_Bottle.zip) · [逐文件校验表](https://github.com/simple291/PresenceGS-Datasets/releases/download/NERFBK_Bottle/NERFBK_Bottle.files.sha256) · [附件 SHA-256](https://github.com/simple291/PresenceGS-Datasets/blob/main/NERFBK_Bottle/SHA256SUMS) · [发布页](https://github.com/simple291/PresenceGS-Datasets/releases/tag/NERFBK_Bottle)

300 个视角，同一帧的 JPG、PNG、相机和掩码共用四位编号。固定划分为 **243 训练、27 验证、30 测试**。本场景单独发布，论文固定 24 景中的 `nerfbk-cup` 是另一组实拍数据。

## 文件与用途

将 ZIP 解压到 `Datasets/`。以下路径均相对于 `Datasets/NERFBK_Bottle/`。

| 路径 | 内容 |
|---|---|
| `raw/images/0001.jpg` … `0300.jpg` | 300 张 1080×1920 原始 JPG，保留本地上游图像的文件名和全部字节。 |
| `images/0001.png` … `0300.png` | 300 张 540×960 去畸变 RGB，直接取自实验归档。 |
| `masks/` | 243 张训练视角的代理轮廓，像素与实验 PNG 对齐。 |
| `evaluation_only/masks/` | 57 张验证与测试轮廓，仅供评测。全部轮廓均为项目生成的代理掩码，透明区域也可在轮廓内。 |
| `adaptation_manifest.json` | 按帧列出原图、校正图、掩码路径、划分、COLMAP 编号、相机模型和完整 `w2c`、`K`。已去掉本地路径。 |
| `poses.json` | 实验相机文件原样保留。`train` 为 243 帧，`query` 依次为 27 帧验证和 30 帧测试。按 `id` 查找图像。 |
| `split.json` | 原样保留的三组有序帧 ID。 |

## 如何使用相机

推荐直接读取 `images/` 和对应的 `frames[].K`、`frames[].w2c`。坐标轴为相机向右、向下、向前，使用列向量。世界坐标沿用项目 COLMAP 重建的尺度。对深度为正的点，投影示例如下。

```python
import json
from pathlib import Path
import numpy as np

root = Path("Datasets/NERFBK_Bottle")
data = json.loads((root / "adaptation_manifest.json").read_bytes())
frame = data["frames"][0]
image_path = root / frame["image"]
K = np.asarray(frame["K"], dtype=np.float64)
W = np.asarray(frame["w2c"], dtype=np.float64)
R, t = W[:3, :3], W[:3, 3]
C = -R.T @ t

def project(X_world):
    x = R @ np.asarray(X_world, dtype=np.float64) + t
    if x[2] <= 0:
        raise ValueError("Point behind camera")
    p = K @ x
    return p[:2] / p[2]
```

- **实验 PNG** 使用针孔模型，`fx = fy = 745.7312809608301`，主点 `(269.5, 479.5)`，左上像素中心为 `(0, 0)`。`poses.json` 中 `K` 顺序为 `[fx, fy, cx, cy]`，`R` 是世界到相机旋转，`C` 是世界坐标系中的相机中心，平移为 `t = -R @ C`。
- **标定时的缩小图** 为 540×960。`source_camera_params` 是该尺寸下 COLMAP 的 `SIMPLE_RADIAL` 参数 `[f, cx, cy, k]`。主点为 `(270, 480)`，`k = -0.007006365510272755`。图像经去畸变后得到上述实验 PNG。
- **原始 JPG** 仍含镜头畸变。`raw_camera` 按 COLMAP 坐标约定把缩小图的焦距和主点乘 2，径向系数不变，左上像素中心为 `(0.5, 0.5)`。该参数由已有标定换算，未经原分辨率独立拟合。原图与实验图共享外参。勿将 PNG 的针孔内参或掩码直接用于原图。

项目用全部 300 帧进行 COLMAP 标定，使用单个 `SIMPLE_RADIAL` 相机。保留归档数值的完整精度，未重估、重排或归一化外参。验证和测试视角参与过相机标定，评测属于固定标定下的留出视角评测。上游的喷粉表面扫描模型未包含在本包中。

## 校验

将两个附件与本目录的 [SHA256SUMS](https://github.com/simple291/PresenceGS-Datasets/raw/refs/heads/main/NERFBK_Bottle/SHA256SUMS) 放在同一下载目录，按以下顺序执行。第二次校验从 `Datasets/` 开始，覆盖全部 904 个文件。

```sh
sha256sum -c SHA256SUMS
unzip NERFBK_Bottle.zip -d Datasets
(cd Datasets && sha256sum -c ../NERFBK_Bottle.files.sha256)
```

## 来源与许可

原始影像来自 Fondazione Bruno Kessler 的 3D Optical Metrology 单位（3DOM-FBK）发布的 [NeRFBK · Bottle](https://github.com/3DOM-FBK/NeRFBK)。本项目添加缩图、相机重建、去畸变、代理掩码、视角划分和配对清单。原始影像和本包改编数据按 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 分享。请注明来源和改动，仅限非商业使用，改编数据沿用相同许可。

请按[上游说明](https://github.com/3DOM-FBK/NeRFBK#license)引用 Ziyang Yan、Gabriele Mazzacca、Simone Rigon、Elisa Mariarosaria Farella、Pawel Trybala、Fabio Remondino 的[数据论文](https://doi.org/10.5194/isprs-archives-XLVIII-1-W3-2023-219-2023)及 Fabio Remondino 等人的[重建评估论文](https://doi.org/10.3390/rs15143585)。
