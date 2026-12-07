# Football Data — Export Package

This package contains cleaned, standardized football match datasets for multiple European leagues.

## Leagues & Seasons Covered

- **Premier League:** 2017–18 → 2024–25
- **LaLiga:** 2017–18 → 2024–25
- **Serie A:** 2017–18 → 2024–25
- **Ligue 1:** 2017–18 → 2024–25
- 

## Folder Structure
```
    PremierLeague/
        PremierLeague_2024-25.csv / parquet / sql
        PremierLeague_2023-24.csv / parquet / sql
        ..
        ..
        ..
        PremierLeague_2017-18.csv / parquet / sql
        
        PremierLeague_ALL_SEASONS.csv / parquet / sql
    LaLiga/
    SerieA/
    Ligue1/
```

## Notes
- Attendance column has been removed because it was empty.
- Each league folder contains:
  - Individual season files (CSV, Parquet, SQL)
  - One combined ALL_SEASONS file

## File Contents

- Individual season files (CSV, Parquet, SQL)
- One combined ALL_SEASONS file per league

## Notes

- Columns are consistent across all seasons
- Missing values are minimal (<1% for major stats)
- Fully validated and ready for analysis

## Example Usage (Python)

```python
import pandas as pd

df = pd.read_csv("export/PremierLeague/PremierLeague_ALL_SEASONS.csv")
print(df.head())