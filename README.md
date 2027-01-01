# DGPCD · Dougong Point Cloud Dataset | 斗栱点云数据集

**Dougong** is a system of interlocking wooden blocks and arms that supports the eaves of traditional Chinese buildings. The three examples below show how a bracket set with one *qiao* and one *ang* varies by location.

[**斗栱**](https://www.dpm.org.cn/lemmas/241374.html)是中国传统木构建筑中承托屋檐的一组木构件，各构件通过榫卯层层咬合。下图展示了同为“单翘单昂”的斗栱在柱间、柱头和转角处的不同形态。

![Three point clouds from the dataset, shown at different scales. 从左至右为平身科、柱头科和角科，分别缩放展示。](images/dougong.jpg)

## Download | 数据下载

**[Baidu Netdisk · 百度网盘](https://pan.baidu.com/s/15HnsRlk7aPSSU3zgNmGJCA?pwd=7hix)**　`斗栱（原始）.7z`　·　Access code 提取码 `7hix`

For confidentiality reasons, I can currently share only **point clouds sampled from 3D models I created manually**. The download excludes field laser scans and photogrammetric data.

因数据保密，目前仅分享**本人手动建模后采样得到的斗栱点云**，不含现场激光扫描和摄影测量数据。

| Folder 目录 | Type 类型 | Position 位置 | Files 文件数 |
| --- | --- | --- | ---: |
| `psk` | Pingshenke 平身科 | Between columns 柱间 | 9 |
| `ztk` | Zhutouke 柱头科 | Above a column 柱头 | 7 |
| `zjk` | Jiaoke 角科 | At a corner 转角 | 5 |
| `qt` | Other 其他 | Various positions 其他位置 | 9 |

The **30 PLY files** contain **27 distinct sets of XYZ coordinates**. Of these files, 18 also include surface normals. None contain per-point component labels.

压缩包共有 **30 个 PLY 文件**，按 XYZ 坐标去重后为 **27 组点云**。所有文件都包含三维坐标，其中 18 个还包含法向量，均未提供逐点构件标签。

## Components | 斗栱由哪些构件组成？

The six component types below follow Figure 6 of the DGPCD paper.

以论文图 6 为例，可以从形状和位置区分这六类构件。

| Component 构件 | How to recognize it | 识别特征 |
| --- | --- | --- |
| **Dou 斗** | A block with two grooves that cross at right angles. | 顶面开十字槽，承接两个方向的构件。 |
| **Sheng 升** | A small block with a groove running in one direction. | 较小的木块，顶面开一字槽。 |
| **Gong 栱** | A curved arm that runs parallel to the eaves. | 弓形横木，沿屋檐方向布置。 |
| **Qiao 翘** | An arm that crosses the gong and projects outward. | 与栱交叉，向檐外挑出。 |
| **Ang 昂** | A projecting arm with a tip that slopes downward. | 向外伸出，前端斜向下。 |
| **Tou 头类** | Members with shaped ends, such as the *shuatou*. | 端部有特定造型的构件，如耍头。 |

<details>
<summary>View the six components · 查看六类构件示意图</summary>

<img src="images/components.jpg" width="540" alt="Gong and Qiao, Ang and Tou, Sheng and Dou. 从上到下依次为栱与翘、昂与头类、升与斗。">

Figure 6 · 图 6 © [Zhou, Dong & Hou (2024)](https://doi.org/10.1186/s40494-024-01293-3), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Reproduced without changes. 原图未修改。

</details>

## Paper | 相关论文

Caochenyu Zhou, Youqiang Dong & Miaole Hou (2024). [DGPCD: a benchmark for typical official-style Dougong in ancient Chinese wooden architecture](https://doi.org/10.1186/s40494-024-01293-3). *Heritage Science*, **12**, 201.
