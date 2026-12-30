# Concrete Compressive Strength

- Kaggle page: https://www.kaggle.com/datasets/maajdl/yeh-concret-data
- Original source: UCI Machine Learning Repository, dataset 165 (DOI 10.24432/C5PK67)
- Licence: CC BY 4.0 (UCI)
- Rows: 1,030
- Used in CALIE 2026 labs: 6, 13

## Cite as

Yeh, I.-C. (1998). Concrete Compressive Strength [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5PK67

## Files in this folder

- `Concrete_Data_Yeh.csv`: the full dataset, identical to the Kaggle file

## Columns

| Column | Meaning | Unit |
| --- | --- | --- |
| cement, slag, flyash, water, superplasticizer, coarseaggregate, fineaggregate | mix ingredients | kg per m3 |
| age | age at test | days |
| csMPa | compressive strength | MPa |

## Known issues (read before you start)

- Strength is strongly non-linear in age; a straight-line model on age alone fits poorly.
- Some mixes repeat with different ages, so rows are not independent mixes.

The copy here is pinned so that the lab answer keys stay valid. It is byte-identical to the Kaggle file unless the file list says it is derived.
