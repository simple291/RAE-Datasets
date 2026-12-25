# PresenceGS-Datasets

[NeRFBK 实拍透明瓶](#nerfbk-实拍透明瓶) · [合成数据原始包](#合成数据原始包) · [Eikonal 原始数据](#eikonal) · [论文固定 24 景](#论文测试批次) · [数据来源与引用](SOURCES.md)

仓库原名 `RAE-Datasets`。全部数据通过 [GitHub Releases](https://github.com/simple291/PresenceGS-Datasets/releases) 发布。[ZIP 校验总表](ARCHIVES.sha256) 覆盖 28 个压缩包，其中 24 个属于论文测试批次，另有 4 个独立数据包。

## NeRFBK 实拍透明瓶

[下载 NERFBK_Bottle.zip](https://github.com/simple291/PresenceGS-Datasets/releases/download/NERFBK_Bottle/NERFBK_Bottle.zip)（390.80 MiB） · [相机与目录说明](NERFBK_Bottle/README.md) · [逐帧相机](NERFBK_Bottle/adaptation_manifest.json) · [固定划分](NERFBK_Bottle/split.json) · [附件 SHA-256](NERFBK_Bottle/SHA256SUMS) · [逐文件校验表](https://github.com/simple291/PresenceGS-Datasets/releases/download/NERFBK_Bottle/NERFBK_Bottle.files.sha256)

`NERFBK_Bottle` 共 **300 个视角**，243 训练、27 验证、30 测试。解压到 `Datasets/` 后，`NERFBK_Bottle/raw/images/` 保留 1080×1920 原始 JPG，`NERFBK_Bottle/images/` 保留 540×960 校正 PNG。实验位姿和内参按原精度保存。两套图像共享外参，内参与畸变处理见场景说明。验证和测试掩码仅供评测。

[透明瓶独立发布页](https://github.com/simple291/PresenceGS-Datasets/releases/tag/NERFBK_Bottle)提供完整数据。论文固定 24 景的编号和划分保持不变，`download_datasets.py` 仍只管理该批次。

## 合成数据原始包

两个 ZIP 共 **13 个场景、1,416 个机位**，合计 1,239 个训练视角和 177 个固定测试视角，无单独验证集。点击数据集名称查看预览、相机、掩码和评测真值说明。

| 数据集 | 内容 | 场景 | 训练 / 测试 | 完整 ZIP | 校验 |
|---|---|---:|---:|---|---|
| [`synthetic2_all`](synthetic2_all/README.md) | 透明杯与水瓶、液体、标签和内部物体 | 6 | 504 / 72 | [541.30 MiB](https://github.com/simple291/PresenceGS-Datasets/releases/download/synthetic2_all/synthetic2_all.zip) | [SHA-256](synthetic2_all/SHA256SUMS) |
| [`synthetic_3_full`](synthetic_3_full/README.md) | 不透明镂空与细结构，含两套掩码及测试深度 | 7 | 735 / 105 | [1.56 GiB](https://github.com/simple291/PresenceGS-Datasets/releases/download/synthetic_3_full/synthetic_3_full.zip) | [SHA-256](synthetic_3_full/SHA256SUMS) |

请从 [Releases](https://github.com/simple291/PresenceGS-Datasets/releases) 下载数据附件，解压到 `Datasets/` 即可保留各自的顶层目录。克隆仓库只会取得说明、预览和清单。两个原始包均按 `poses.json` 划分视角，`eval_gt/` 仅用于评测。

若要复现论文固定 24 景，请使用下方的[论文测试批次](#论文测试批次)。其中第 22–24 景来自 `synthetic2_all`，采用适配后的目录结构。第 21 景 `synthetic-glass` 是另一只玻璃杯。原始包与论文批次分别发布，`download_datasets.py` 只管理论文批次。

### 原始包校验

从同一个发布页下载 `.zip` 和 `.files.sha256` 两个附件。在解压前，可用 PowerShell 的 `Get-FileHash -Algorithm SHA256` 对照上表中的附件校验值。Linux 用户可在附件目录运行 `sha256sum -c SHA256SUMS`，请先将对应数据集目录里的 `SHA256SUMS` 保存到这里。

按数据集说明解压后，目录示例为 `Datasets/synthetic2_all/cup_label/image/` 或 `Datasets/synthetic_3_full/flowers/image/`。在下载目录运行以下 Python 代码可逐文件检查解压结果，将 `name` 设为要检查的包名。

```python
from hashlib import sha256
from pathlib import Path

name = "synthetic2_all"  # 或 synthetic_3_full
counts = {"synthetic2_all": 7548, "synthetic_3_full": 7211}
rows = Path(f"{name}.files.sha256").read_text(encoding="utf-8").splitlines()
if len(rows) != counts[name]:
    raise ValueError("Unexpected file count")
for row in rows:
    expected, relative = row.split("  ", 1)
    path = Path("Datasets") / relative
    if sha256(path.read_bytes()).hexdigest() != expected:
        raise ValueError(f"Checksum mismatch: {path}")
print(f"Verified {len(rows)} files")
```

## Eikonal

[下载 Eikonal.zip](https://github.com/simple291/PresenceGS-Datasets/releases/download/Eikonal/Eikonal.zip)（1.76 GiB） · [目录结构、相机与校验方法](Eikonal/README.md) · [独立发布页](https://github.com/simple291/PresenceGS-Datasets/releases/tag/Eikonal)

包含 `Ball`、`Glass`、`WineGlass` 三个场景，共 955 个文件。解压到 `Datasets/` 后得到 `Datasets/Eikonal/`，保留原始目录、文件名和大小写。请使用上面的 ZIP 下载 Eikonal。下文的下载脚本和固定测试划分仅适用于论文批次。

## 论文测试批次

论文固定测试批 `paper-test24-v1` 用于比较 PresenceGS（历史实验名 RAE-Fable）与 ObjectGS。共 **24 个场景，2,593 个训练、205 个验证、322 个固定测试视角**。场景 1–21 的编号、文件和划分沿用原发布；22–24 是本次纳入的合成场景。[本次发布](https://github.com/simple291/PresenceGS-Datasets/releases/tag/paper-test24-v1) · [原 21 景发布](https://github.com/simple291/PresenceGS-Datasets/releases/tag/paper-test21-v1) · [固定测试视角](test_views.json) · [数据来源与许可](SOURCES.md)

### 场景

点击名称下载对应场景的 ZIP。完整下载量约 2.97 GiB。

| 数据集 | 场景 ID | 训练 | 验证 | 测试 |
|---|---|---:|---:|---:|
| [百岁山](https://github.com/simple291/PresenceGS-Datasets/releases/download/paper-test21-v1/baisuishan.zip) | `baisuishan` | 81 | 9 | 6 |
| [NERFBK 杯子](https://github.com/simple291/PresenceGS-Datasets/releases/download/paper-test21-v1/nerfbk-cup.zip) | `nerfbk-cup` | 233 | 26 | 28 |
| [CO3D 水瓶 38_1742_5308](https://github.com/simple291/PresenceGS-Datasets/releases/download/paper-test21-v1/co3d-38-1742-5308.zip) | `co3d-38-1742-5308` | 177 | 0 | 25 |
| [蜂蜜 honey_video](https://github.com/simple291/PresenceGS-Datasets/releases/download/paper-test21-v1/honey.zip) | `honey` | 50 | 0 | 6 |
| [H03 金属鸟笼 23-19819-29334](https://github.com/simple291/PresenceGS-Datasets/releases/download/paper-test21-v1/uco3d-h03-birdcage.zip) | `uco3d-h03-birdcage` | 158 | 21 | 21 |
| [粉色白边镂空篮 9-9955-3006](https://github.com/simple291/PresenceGS-Datasets/releases/download/paper-test21-v1/uco3d-pink-basket.zip) | `uco3d-pink-basket` | 152 | 19 | 20 |
| [黄色长槽沥水篮 116-50670-77607](https://github.com/simple291/PresenceGS-Datasets/releases/download/paper-test21-v1/uco3d-yellow-basket.zip) | `uco3d-yellow-basket` | 144 | 18 | 19 |
| [H01 白色购物篮 12-10308-28681](https://github.com/simple291/PresenceGS-Datasets/releases/download/paper-test21-v1/uco3d-h01-shopping-basket.zip) | `uco3d-h01-shopping-basket` | 158 | 21 | 21 |
| [葡萄果篮 Basket](https://github.com/simple291/PresenceGS-Datasets/releases/download/paper-test21-v1/lf-basket.zip) | `lf-basket` | 120 | 15 | 15 |
| [Africa](https://github.com/simple291/PresenceGS-Datasets/releases/download/paper-test21-v1/lf-africa.zip) | `lf-africa` | 120 | 15 | 15 |
| [Ship](https://github.com/simple291/PresenceGS-Datasets/releases/download/paper-test21-v1/lf-ship.zip) | `lf-ship` | 124 | 16 | 16 |
| [Plant](https://github.com/simple291/PresenceGS-Datasets/releases/download/paper-test21-v1/lf-plant.zip) | `lf-plant` | 120 | 15 | 15 |
| [Thinplant](https://github.com/simple291/PresenceGS-Datasets/releases/download/paper-test21-v1/lf-thinplant.zip) | `lf-thinplant` | 114 | 14 | 15 |
| [Torch](https://github.com/simple291/PresenceGS-Datasets/releases/download/paper-test21-v1/lf-torch.zip) | `lf-torch` | 106 | 13 | 14 |
| [figurines 红色玩具椅](https://github.com/simple291/PresenceGS-Datasets/releases/download/paper-test21-v1/objectgs-figurines-chair.zip) | `objectgs-figurines-chair` | 123 | 0 | 4 |
| [耳机 Headphones](https://github.com/simple291/PresenceGS-Datasets/releases/download/paper-test21-v1/objectgs-headphones.zip) | `objectgs-headphones` | 31 | 0 | 5 |
| [teatime 茶杯与咖啡杯](https://github.com/simple291/PresenceGS-Datasets/releases/download/paper-test21-v1/objectgs-teatime.zip) | `objectgs-teatime` | 59 | 0 | 3 |
| [bouquet 花束](https://github.com/simple291/PresenceGS-Datasets/releases/download/paper-test21-v1/lerf-bouquet.zip) | `lerf-bouquet` | 102 | 0 | 15 |
| [v_004 三瓶](https://github.com/simple291/PresenceGS-Datasets/releases/download/paper-test21-v1/trade-v004.zip) | `trade-v004` | 56 | 0 | 8 |
| [flower 曝光组 2](https://github.com/simple291/PresenceGS-Datasets/releases/download/paper-test21-v1/hdrnerf-flower.zip) | `hdrnerf-flower` | 29 | 3 | 3 |
| [合成玻璃杯](https://github.com/simple291/PresenceGS-Datasets/releases/download/paper-test21-v1/synthetic-glass.zip) | `synthetic-glass` | 84 | 0 | 12 |
| [合成标签瓶](https://github.com/simple291/PresenceGS-Datasets/releases/download/paper-test24-v1/bottle_label.zip) | `bottle_label` | 84 | 0 | 12 |
| [合成标签杯](https://github.com/simple291/PresenceGS-Datasets/releases/download/paper-test24-v1/cup_label.zip) | `cup_label` | 84 | 0 | 12 |
| [合成茶杯](https://github.com/simple291/PresenceGS-Datasets/releases/download/paper-test24-v1/cup_tea.zip) | `cup_tea` | 84 | 0 | 12 |
| **合计** | **24 个场景** | **2593** | **205** | **322** |

### 下载与校验

使用 Python 3.9 或以上版本。场景和文件大小可离线查询。

```shell
git clone https://github.com/simple291/PresenceGS-Datasets.git
cd PresenceGS-Datasets
python -m pip install requests
python download_datasets.py --list
python download_datasets.py --dataset bottle_label --dataset cup_label --dataset cup_tea --output Datasets
```

省略 `--dataset` 会下载全部 24 个场景。使用 `--tag paper-test21-v1` 可只下载原 21 景。`--download-only` 仅缓存 ZIP，`--cache` 可指定缓存目录。下载脚本支持断点续传，对照固定清单校验每包的字节数和 SHA-256，再还原到 `Datasets/<场景 ID>/`。也可以从上表直接下载 ZIP，用仓库根目录的校验表手动核对。[包清单](datasets.json) · [SHA-256](SHA256SUMS)

### 文件与评测

每个场景包含原尺寸 RGB、逐帧相机内外参、可用掩码，以及训练时的前景与背景初始点云。`adaptation_manifest.json` 中的相对路径定位各类输入，`split.json` 记录固定划分。数据包还包含逐文件 SHA-256。合成玻璃杯及新增三个场景的材质分区、空背景与换背景真值单列在 `evaluation_only/`，仅用于评估。

微调实验使用训练视角更新参数，验证视角用于选择配置。报告结果时按 `test_views.json` 使用相同的相机和原图尺寸，先在场景内对逐视角指标等权平均，再对所报告批次的场景等权汇总，并注明批次版本。实际调整应记录模型版本、配置及所用验证视角。验证集为 0 的场景可从训练集另留验证帧，并记录帧 ID。

LF Ship 的 156 张轮廓中，9 张来自历史掩码，147 张通过原始网格提示与 SAM2 补齐，细索边缘可能有误分。teatime 以玻璃茶杯和咖啡杯的并集作为前景，3 个测试视角都有 RGB，完整并集参考掩码仅 `test_0` 有效。各来源的署名、引用、适配和使用条件见[来源说明](SOURCES.md)。
