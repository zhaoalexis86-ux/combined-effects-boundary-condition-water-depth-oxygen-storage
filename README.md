# Combined Effects of Boundary Condition and Water Depth on Oxygen Storage and Redistribution in a Micro-Nano Bubble Water Column

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24778548.svg)](https://doi.org/10.5281/zenodo.24778548)

> **Concept DOI:** [10.5281/zenodo.24778548](https://doi.org/10.5281/zenodo.24778548) — always
> resolves to the latest archived version. Each release gets its own version DOI; the full
> list is on the [Zenodo record page](https://doi.org/10.5281/zenodo.24778548).

## Overview

Source data for the article *Combined effects of boundary condition and water depth on
oxygen storage and redistribution in a micro-nano bubble water column* (Journal of Water
Process Engineering 94, 2026, 111357).

Micro-nano bubbles (MNBs) are attractive oxygen carriers for water oxygenation, but how
water depth and the gas-exchange boundary affect the persistence of MNB-associated oxygen
was previously poorly quantified. The experiments followed oxygen storage after
hydrodynamic-cavitation MNB aeration for 72 h at three depths (1.0 m ultra-pure water),
comparing two gases (O₂, air), two gas flow rates (150, 250 mL/min) and two boundary
conditions (semi-sealed, unsealed). Dissolved oxygen (DO) was measured with optodes, total
stored oxygen (TSO) by membrane inlet mass spectrometry, and bubble-entrained oxygen (BEO)
was estimated as TSO − DO.

## Repository contents

| Path | Description |
| --- | --- |
| `data/data.xlsx` | Workbook with the source data behind Figures 2–9 and Supplementary Tables S1–S3. |
| `CITATION.cff` | Machine-readable citation metadata (GitHub shows a *Cite this repository* button). |
| `.zenodo.json` | Deposit metadata used by Zenodo when a GitHub release is archived. |
| `LICENSE` | Licence of the deposited data. |

The published article itself is not redistributed here; see
[**Associated article**](#associated-article).

## Data workbook (`data/data.xlsx`)

Eleven worksheets, one per figure or supplementary table. Sheet names follow the figure
numbering of the article; header rows carry the sampling times or parameter names, and the
row labels identify the layer (surface / middle / bottom) or the treatment.

| Sheet | Contents |
| --- | --- |
| `fig2` | Two panels: TGC vs DO (a) and TGC vs BEO (b). |
| `fig3` | DO in the surface, middle and bottom layers normalised to the initial value (%), sampled over 0–30 h. |
| `fig4` | Same layout as `fig3` for the second boundary condition. |
| `fig5` | Time series sampled at 0, 3, 6, 12, 24, 48 and 72 h. |
| `fig6` | Same sampling grid as `fig5` for the second condition. |
| `fig7` | Layer-resolved series over 0–72 h showing the decline after 24 h. |
| `fig8` | Same sampling grid as `fig7` for the second condition. |
| `fig9` | Mean bubble size (nm) with error bars by layer over 0–72 h. |
| `s1 T` | Water temperature versus preparation time, for O₂ and air at 150 and 250 mL/min. |
| `s2zeta` | Zeta potential (mV) with standard error versus standing time, by layer. |
| `s3surface tension` | Surface tension (mN/m) versus standing time, by layer. |

Only the values used to draw the figures and tables are included. Raw instrument exports can
be requested from the corresponding author.

## Associated article

> Ma, J., Wang, X., Xu, Y., Peng, Z., & Liu, D. (2026). Combined effects of boundary
> condition and water depth on oxygen storage and redistribution in a micro-nano bubble
> water column. *Journal of Water Process Engineering*, 94, 111357.
> https://doi.org/10.1016/j.jwpe.2026.111357

The article is open access under CC BY 4.0 and is available from the publisher; this
repository holds only the underlying data.

## How to cite

Cite the dataset (concept DOI, latest version):

```text
Ma, J., Wang, X., Xu, Y., Peng, Z., & Liu, D. (2026). Combined Effects of Boundary
Condition and Water Depth on Oxygen Storage and Redistribution in a Micro-Nano Bubble
Water Column [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24778548
```

If you use the results themselves, please cite the article as well. Machine-readable
metadata is in [`CITATION.cff`](CITATION.cff).

## Licence

Data released under [CC BY 4.0](LICENSE); please attribute the authors and the DOI above.

## Contact

Xingyu Wang — open an issue in this repository, or contact the corresponding author
(Yaqian Xu, Hubei University of Technology).
