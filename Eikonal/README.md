# Eikonal

[下载 Eikonal.zip](https://github.com/simple291/PresenceGS-Datasets/releases/download/Eikonal/Eikonal.zip) · [逐文件 SHA-256](https://github.com/simple291/PresenceGS-Datasets/releases/download/Eikonal/Eikonal.files.sha256) · [附件校验值](SHA256SUMS) · [上游来源与论文](../SOURCES.md#eikonal)

压缩包共 1,893,449,781 字节（1.76 GiB），解压后文件合计 3,353,793,859 字节（3.12 GiB）。数据通过 [GitHub Releases](https://github.com/simple291/PresenceGS-Datasets/releases/tag/Eikonal) 分发。克隆仓库或下载 Source code 只能取得文档和清单。

| 场景 | 原尺寸照片 | 同机位低分辨率照片 | 视频帧 | 全部文件 |
|---|---:|---:|---:|---:|
| `Ball` | 96 | 96 | 115 | 327 |
| `Glass` | 97 | 97 | 84 | 296 |
| `WineGlass` | 102 | 102 | 112 | 332 |
| 合计 | 295 | 295 | 311 | 955 |

两组静态照片的文件名一一对应，共 295 个静态机位。901 张 JPG 以外的 54 个文件包含 COLMAP 模型、重建数据库、工程配置与位姿。高分辨率照片保留原有 EXIF 元数据，包括位置字段。

## 下载与解压

把 `Eikonal.zip` 和 `Eikonal.files.sha256` 下载到同一工作目录。在该目录运行以下命令。ZIP 内已有顶层 `Eikonal/`，选择 `Datasets/` 作为解压目标即可。

```shell
python -m zipfile -e Eikonal.zip Datasets
```

解压后保留同名的双层场景目录，例如 `Datasets/Eikonal/Ball/Ball/`。下表以 `Datasets/Eikonal/<场景>/<场景>/` 为起点，目录名中的空格和末尾下划线均须保留。

| 相对路径 | 内容 |
|---|---|
| `captured images/images_highres/images/` | 4032 × 3024 静态照片 |
| `captured images/images_lowres with poses/images/` | 672 × 504 静态照片 |
| `captured images/images_lowres with poses/poses_bounds.npy` | 静态机位的姿态与深度边界 |
| `captured images/images_lowres with poses/colmap_/sparse/0/` | 仅包含静态照片的 COLMAP 模型 |
| `captured video/images/` | 768 × 432 视频帧 |
| `captured video/poses_bounds.npy` | 照片和视频帧的联合位姿表 |
| `captured video/colmap_/sparse/` | `Ball` 和 `Glass` 的联合 COLMAP 模型 |
| `captured video/colmap_/sparse/0/` | `WineGlass` 的联合 COLMAP 模型 |

**读取视频时按文件名匹配机位。** 三个场景的联合位姿表依次有 211、181、214 行，均包含静态照片。只取视频帧时，请用联合模型的图像名与 `captured video/images/` 对应。特别注意 `Glass` 的 `captured video/colmap_/sparse/0/` 仅有 97 张静态照片，联合模型位于它的上一级。

## 校验

在 Windows PowerShell 中用 `Get-FileHash -Algorithm SHA256 .\Eikonal.zip` 核对[附件校验值](SHA256SUMS)。要在解压后逐一核验全部文件，可在下载目录运行以下 Python 代码。

```python
from hashlib import sha256
from pathlib import Path

rows = Path("Eikonal.files.sha256").read_text(encoding="utf-8").splitlines()
if len(rows) != 955:
    raise ValueError("Unexpected manifest size")
for row in rows:
    expected, name = row.split("  ", 1)
    digest = sha256()
    with (Path("Datasets") / name).open("rb") as stream:
        for block in iter(lambda: stream.read(1024 * 1024), b""):
            digest.update(block)
    if digest.hexdigest() != expected:
        raise ValueError(name)
print(f"Verified {len(rows)} files")
```

此发布保留原始采集结构，未添加训练、验证或测试划分。仓库根目录的 `download_datasets.py`、`datasets.json`、`SHA256SUMS` 和 `test_views.json` 继续对应论文固定批次。
