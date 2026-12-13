# 边界条件与水深对微纳米气泡水柱中氧气储存与再分配的影响

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24778548.svg)](https://doi.org/10.5281/zenodo.24778548)

> **概念 DOI：** [10.5281/zenodo.24778548](https://doi.org/10.5281/zenodo.24778548)，始终指向最新归档版本。
> 每次发布（Release）都会获得自己的版本 DOI，完整列表见
> [Zenodo 记录页](https://doi.org/10.5281/zenodo.24778548)。

## 简介

本仓库是论文《Combined effects of boundary condition and water depth on oxygen storage
and redistribution in a micro-nano bubble water column》（Journal of Water Process
Engineering 94, 2026, 111357）的原始数据。

其中包含论文图 2–9 与补充表 S1–S3 对应的数据工作簿，逐表说明见
[**数据工作簿**](#数据工作簿datadataxlsx)。

## 仓库内容

| 路径 | 说明 |
| --- | --- |
| `data/data.xlsx` | 工作簿，包含图 2–9 与补充表 S1–S3 的原始数据。 |
| `CITATION.cff` | 机器可读的引用信息（GitHub 上会显示 *Cite this repository* 按钮）。 |
| `.zenodo.json` | Zenodo 归档 GitHub 发布版本时使用的著录元数据。 |
| `LICENSE` | 本数据集的许可协议。 |

已发表的论文全文不在本仓库中分发，见 [**相关论文**](#相关论文)。

## 数据工作簿（`data/data.xlsx`）

共 11 个工作表，每个对应一张图或一张补充表。工作表名沿用论文的图号；表头行给出采样
时间或参数名，行标签标明水层（surface 表层 / middle 中层 / bottom 底层）或处理条件。

| 工作表 | 内容 |
| --- | --- |
| `fig2` | 两个子图：TGC–DO（a）与 TGC–BEO（b）。 |
| `fig3` | 表层、中层、底层 DO 相对于初始值的归一化值（%），采样覆盖 0–30 h。 |
| `fig4` | 版式同 `fig3`，对应第二种边界条件。 |
| `fig5` | 在 0、3、6、12、24、48、72 h 采样的时间序列。 |
| `fig6` | 采样网格同 `fig5`，对应第二种条件。 |
| `fig7` | 0–72 h 分层序列，呈现 24 h 之后的下降。 |
| `fig8` | 采样网格同 `fig7`，对应第二种条件。 |
| `fig9` | 0–72 h 各层平均气泡粒径（nm）及误差棒。 |
| `s1 T` | 水温随制备时间的变化，O₂ 与空气、150 与 250 mL/min 两组。 |
| `s2zeta` | Zeta 电位（mV）随静置时间的变化，分层给出标准误。 |
| `s3surface tension` | 表面张力（mN/m）随静置时间的变化，分层给出。 |

仅收录用于绘制各图表的数据值。原始仪器导出数据可向通讯作者索取。

## 相关论文

> Ma, J., Wang, X., Xu, Y., Peng, Z., & Liu, D. (2026). Combined effects of boundary
> condition and water depth on oxygen storage and redistribution in a micro-nano bubble
> water column. *Journal of Water Process Engineering*, 94, 111357.
> https://doi.org/10.1016/j.jwpe.2026.111357

该文以 CC BY 4.0 开放获取，可从出版方获取；本仓库仅存放其底层数据。

## 如何引用

引用数据集（概念 DOI，指向最新版本）：

```text
Ma, J., Wang, X., Xu, Y., Peng, Z., & Liu, D. (2026). Combined Effects of Boundary
Condition and Water Depth on Oxygen Storage and Redistribution in a Micro-Nano Bubble
Water Column [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24778548
```

若使用了论文中的结论，请一并引用该论文。机器可读的引用信息见 [`CITATION.cff`](CITATION.cff)。

## 许可

数据以 [CC BY 4.0](LICENSE) 发布；使用时请注明作者与上述 DOI。

## 联系

王星宇（Xingyu Wang）——可在本仓库提 issue，或联系通讯作者
（Yaqian Xu，湖北工业大学）。
