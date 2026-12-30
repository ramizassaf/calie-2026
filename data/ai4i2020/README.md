# AI4I 2020 Predictive Maintenance Dataset

- Kaggle page: https://www.kaggle.com/datasets/stephanmatzka/predictive-maintenance-dataset-ai4i-2020
- Original source: UCI Machine Learning Repository, dataset 601 (DOI 10.24432/C5HS5C)
- Licence: CC BY 4.0 (as published on UCI by the author)
- Rows: 10,000
- Used in CALIE 2026 labs: 4, 5, 6, 13, 19

## Cite as

Matzka, S. (2020). AI4I 2020 Predictive Maintenance Dataset [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5HS5C

## Files in this folder

- `ai4i2020.csv`: the full dataset, identical to the Kaggle file

## Columns

| Column | Meaning | Unit |
| --- | --- | --- |
| UDI | row id |  |
| Product ID | serial number; first letter is the quality variant |  |
| Type | quality variant L (50%), M (30%), H (20%) |  |
| Air temperature [K] | ambient air temperature | K |
| Process temperature [K] | process temperature | K |
| Rotational speed [rpm] | spindle speed | rpm |
| Torque [Nm] | torque | N m |
| Tool wear [min] | minutes of tool use | min |
| Machine failure | 1 if any failure mode occurred | 0/1 |
| TWF | tool wear failure | 0/1 |
| HDF | heat dissipation failure | 0/1 |
| PWF | power failure | 0/1 |
| OSF | overstrain failure | 0/1 |
| RNF | random failure | 0/1 |

## Known issues (read before you start)

- The data are synthetic but modelled on a real milling process; the paper says so.
- 24 rows have two or more failure modes, so the five mode columns sum to 373 against 339 failed rows.
- 18 rows flag a random failure (RNF) but have Machine failure = 0, and 9 rows have Machine failure = 1 with no mode flagged. Decide how to count before you build a Pareto chart.
- Temperatures are in kelvin: subtract 273.15 for degrees Celsius.

The copy here is pinned so that the lab answer keys stay valid. It is byte-identical to the Kaggle file unless the file list says it is derived.
