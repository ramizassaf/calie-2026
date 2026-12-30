# Steel Industry Energy Consumption (DAEWOO Steel, 2018)

- Kaggle page: https://www.kaggle.com/datasets/csafrit2/steel-industry-energy-consumption
- Original source: UCI Machine Learning Repository, dataset 851 (DOI 10.24432/C52G8C)
- Licence: CC BY 4.0 (UCI)
- Rows: 35,040
- Used in CALIE 2026 labs: 5, 6, 7, 15, 19

## Cite as

V E, S., Shin, C., & Cho, Y. (2021). Steel Industry Energy Consumption [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C52G8C

## Files in this folder

- `Steel_industry_data.csv`: the full 15-minute dataset, identical to the Kaggle file
- `steel_energy_daily.csv`: DERIVED: 365 daily totals built from the full file (each dd/mm/yyyy 00:00 row counted in that same date, where the file lists it)

## Columns

| Column | Meaning | Unit |
| --- | --- | --- |
| date | end of the 15-minute interval, day/month/year | dd/mm/yyyy hh:mm |
| Usage_kWh | active energy used in the interval | kWh |
| Lagging_Current_Reactive.Power_kVarh | lagging reactive energy | kVarh |
| Leading_Current_Reactive_Power_kVarh | leading reactive energy | kVarh |
| CO2(tCO2) | CO2 emitted in the interval | t CO2 |
| Lagging_Current_Power_Factor | lagging power factor | % |
| Leading_Current_Power_Factor | leading power factor | % |
| NSM | seconds since midnight | s |
| WeekStatus | Weekday or Weekend |  |
| Day_of_week | day name |  |
| Load_Type | Light_Load, Medium_Load or Maximum_Load |  |

## Known issues (read before you start)

- Dates are day/month/year. Excel with a US locale reads 01/02/2018 as 2 January: import with Data > From Text/CSV and set the locale to English (United Kingdom).
- Each day's reading stamped 00:00 is listed after 23:45 of the same date and closes that day (it means 24:00). Sorting by the date column as a true date-time moves it to the start of the day and breaks hourly profiles.
- Usage_kWh is energy per 15 minutes, not power. Sum it for daily energy; multiply by 4 for average kW.
- Load_Type is a label supplied with the data, not a threshold on Usage_kWh: the ranges overlap (Light_Load readings reach 140 kWh, Medium_Load ones fall to 2.5 kWh), and Maximum_Load holds about a third of the energy in January, February, November and December but about half from March to October. Do not infer load level from it.

The copy here is pinned so that the lab answer keys stay valid. It is byte-identical to the Kaggle file unless the file list says it is derived.
