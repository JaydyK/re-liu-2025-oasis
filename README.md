# [Re] Sex Difference in the Associations of Socioeconomic Status, Cognitive Function, and Brain Volume with Dementia in Old Adults

[![ReScience C submission](https://img.shields.io/badge/ReScience%20C-submitted%20%23166-E2583E)](https://github.com/ReScience/submissions/issues/166)
[![Python](https://img.shields.io/badge/Python-pandas%20%7C%20statsmodels-3776AB?logo=python&logoColor=white)](requirements.txt)
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JaydyK/re-liu-2025-oasis/blob/main/analysis.ipynb)
[![License: MIT](https://img.shields.io/badge/License-MIT-lightgrey.svg)](LICENSE)

**Paper:** [Re Liu 2025 paper.pdf](Re%20Liu%202025%20paper.pdf) · **Status:** submitted to ReScience C ([submission #166](https://github.com/ReScience/submissions/issues/166))

A computational replication of Liu et al. (2025), *Journal of Dementia and Alzheimer's Disease*, 2(2), 9.
https://doi.org/10.3390/jdad2020009

The original analysis used SAS 9.4. This replication uses Python (pandas, scipy, statsmodels).

## At a glance

| Original result | Reproduced? |
|---|---|
| Table 1: sample characteristics (n = 150) | ✅ All values, to within rounding |
| Table 2: brain volume and cognition models | ✅ 16 / 16, to two decimal places |
| Table 3: odds ratios by sex | ✅ 9 / 12 (all 6 for women, 3 of 6 for men) |
| Sex interactions | ✅ When each is tested in a separate model |
| Figure 1 | ✅ Reproduced |
| Figure 2: pooled model | ✅ 5 / 7, with 2 partly reproduced |

The original did not report the GEE working correlation; an exchangeable structure reproduced Table 2 to two decimal places. Most differences sit right at the significance threshold. Full details are in the paper.

<p align="center">
  <img src="fig2.png" width="600" alt="Odds ratios for dementia from the pooled model (replication of the original Figure 2)">
</p>

## Data
This repository does **not** include data. The OASIS-2 longitudinal demographic file
(`oasis_longitudinal_demographics-8d83e569fa2e2d30.xlsx`) is available free from
https://sites.wustl.edu/oasisbrains/home/oasis-2 after accepting the OASIS Data Use Agreement
at https://sites.wustl.edu/oasisbrains/home/access/

## How to run
1. Request OASIS access and download the data file (see above).
2. Open `analysis.ipynb` in Google Colab or Jupyter.
3. In the Settings cell, set `PATH` to your copy of the file and `OUT` to a folder for figures.
4. Run all cells. Required packages are in `requirements.txt`.

## Repository contents
| File | What it is |
|---|---|
| `analysis.ipynb` | Full replication analysis |
| `Re Liu 2025 paper.pdf` | The replication paper |
| `Re-Liu-2025-LaTeX/` | LaTeX source of the paper |
| `fig1.png`, `fig2.png`, `fig3_by_sex.png` | Figures produced by the notebook |
| `metadata.yaml` | ReScience C submission metadata |
| `requirements.txt` | Python packages |

## Acknowledgements
Data were provided by OASIS. OASIS-2: Longitudinal: Principal Investigators: D. Marcus, R. Buckner,
J. Csernansky, J. Morris; P50 AG05681, P01 AG03991, P01 AG026276, R01 AG021910, P20 MH071616, U24 RR021382.
Marcus et al. (2010), Journal of Cognitive Neuroscience, 22, 2677–2684. https://doi.org/10.1162/jocn.2009.21407

Code was developed with the assistance of an AI tool (Claude, Anthropic) and verified by the author.

## Author
Jaydy Kim · [jaydyk.github.io](https://jaydyk.github.io)
