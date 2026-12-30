# Steel Plates Faults

- Kaggle page: https://www.kaggle.com/datasets/uciml/faulty-steel-plates
- Original source: UCI Machine Learning Repository, dataset 198 (DOI 10.24432/C5J88N)
- Licence: CC BY 4.0 (UCI)
- Rows: 1,941
- Used in CALIE 2026 labs: 6

## Cite as

Buscema, M., Terzi, S., & Tastle, W. (2010). Steel Plates Faults [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5J88N

## Files in this folder

- `faults.csv`: the full dataset, identical to the Kaggle file

## Columns

| Column | Meaning | Unit |
| --- | --- | --- |
| X_Minimum ... SigmoidOfAreas | 27 geometric and luminosity features of each fault | pixels, ratios |
| Pastry, Z_Scratch, K_Scatch, Stains, Dirtiness, Bumps, Other_Faults | one-hot fault type; exactly one is 1 per row | 0/1 |

## Known issues (read before you start)

- The fault type is spread over seven 0/1 columns. Turn them into one Fault_Type column before a Pareto chart.
- The column for K-type scratches is spelled K_Scatch in this file, as in the original.

The copy here is pinned so that the lab answer keys stay valid. It is byte-identical to the Kaggle file unless the file list says it is derived.
