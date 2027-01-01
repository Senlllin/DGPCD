# DGPCD · Dougong Point Cloud Dataset

**English** · [简体中文](README.zh-CN.md)　|　[Download](#download) · [Paper](#paper) · [Citation](#citation)

DGPCD is a point cloud dataset of **dougong**, the interlocking wooden blocks and arms that support the eaves of traditional Chinese timber buildings. The three point clouds below show how the same arrangement of one *qiao* and one *ang* changes with its position on the building.

![Three examples from the download, shown at different scales, from left to right between columns, above a column and at a corner.](images/dougong.jpg)

## Download

**[Baidu Netdisk](https://pan.baidu.com/s/15HnsRlk7aPSSU3zgNmGJCA?pwd=7hix)** · `斗栱（原始）.7z` · Access code `7hix`

For confidentiality reasons, this release contains only **point clouds sampled from 3D models built manually by the author**. Field laser scans and photogrammetric data remain confidential.

**If you use this dataset, you must cite the [DGPCD paper](#citation).**

| Folder | Bracket type | Position | PLY files |
| --- | --- | --- | ---: |
| `psk` | Pingshenke | Between columns | 9 |
| `ztk` | Zhutouke | Above a column | 7 |
| `zjk` | Jiaoke | At a corner | 5 |
| `qt` | Other types | Various positions | 9 |

The 30 PLY files contain **27 distinct sets of XYZ coordinates**. Eighteen files also include surface normals. None contain per-point component labels.

## How to identify dougong

Look at the columns in the photo. The *pingshenke* sits between them, the *zhutouke* sits above a column, and the *jiaoke* extends along both sides of the corner.

<img src="images/positions.jpg" width="620" alt="Three bracket positions outlined on a timber building, with a 3D model of each type.">

*Figure 5. Bracket positions and corresponding 3D models.*

The paper groups the wooden parts into six classes.

| Component | How to recognize it |
| --- | --- |
| **Dou** | A block with two grooves that cross at right angles. |
| **Sheng** | A smaller block with a single groove. |
| **Gong** | A curved arm running parallel to the eaves. |
| **Qiao** | An arm that crosses the gong and projects outward. |
| **Ang** | A projecting arm with a downward-sloping tip. |
| **Tou** | A member with a shaped end, such as the *shuatou*. |

<img src="images/components.jpg" width="480" alt="Six examples arranged in pairs, gong and qiao, ang and tou, sheng and dou.">

*Figure 6. The six component classes used in the paper.*

## Paper

*Heritage Science* published the [open-access DGPCD paper](https://doi.org/10.1186/s40494-024-01293-3) on June 13, 2024. Overlapping wooden parts hide surfaces from scanners and cameras. The authors combined laser scans, multi-view photographs and 3D models to build a benchmark for identifying bracket types and reconstructing missing parts of point clouds.

<img src="images/sources.jpg" width="570" alt="Laser scanning, multi-view photography and manual 3D modeling in the full study.">

*Figure 3. The study used three data sources. The public point clouds come only from 3D modeling (bottom row).*

<details>
<summary>View the paper’s point cloud completion experiment</summary>

<img src="images/completion.jpg" width="760" alt="Incomplete input, PCN, 3D-Capsule and PF-Net predictions, and ground truth for three bracket types.">

*Figure 12. Each row compares the incomplete input, three model predictions and the reference point cloud. The experiment used both measured and simulated data.*

</details>

## Citation

**You must cite the following article when using this dataset.**

Zhou, C., Dong, Y., & Hou, M. (2024). [DGPCD: a benchmark for typical official-style Dougong in ancient Chinese wooden architecture](https://doi.org/10.1186/s40494-024-01293-3). *Heritage Science, 12*, Article 201.

[BibTeX](DGPCD.bib) · [DOI 10.1186/s40494-024-01293-3](https://doi.org/10.1186/s40494-024-01293-3)

Figures 3, 5, 6 and 12 © [Zhou, Dong & Hou (2024)](https://doi.org/10.1186/s40494-024-01293-3). Reproduced without changes under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
