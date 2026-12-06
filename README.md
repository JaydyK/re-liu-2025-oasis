# [Re] Sex Difference in the Associations of Socioeconomic Status, Cognitive Function, and Brain Volume with Dementia in Old Adults

**Paper:** [Re Liu 2025 paper.pdf](Re%20Liu%202025%20paper.pdf)

A computational replication of Liu et al. (2025), *Journal of Dementia and Alzheimer's Disease*, 2(2), 9.
https://doi.org/10.3390/jdad2020009

The original analysis used SAS 9.4. This replication uses Python (pandas, scipy, statsmodels).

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

## Results summary
- Table 1: [X/47] reproduced
- Table 2: [16/16] reproduced
- Table 3: [X/12] reproduced, [X] partly (men's model)
- Sex interactions: reproduced when tested in separate models
- Figure 1: reproduced
- Figure 2 (pooled model): [5/7] reproduced, [2] partly
- The original did not report the GEE working correlation; an exchangeable structure reproduced Table 2 to two decimal places.

## Acknowledgements
Data were provided by OASIS. OASIS-2: Longitudinal: Principal Investigators: D. Marcus, R. Buckner,
J. Csernansky, J. Morris; P50 AG05681, P01 AG03991, P01 AG026276, R01 AG021910, P20 MH071616, U24 RR021382.
Marcus et al. (2010), Journal of Cognitive Neuroscience, 22, 2677–2684. https://doi.org/10.1162/jocn.2009.21407

Code was developed with the assistance of an AI tool (Claude, Anthropic) and verified by the author.

## Author
Jaydy Kim
