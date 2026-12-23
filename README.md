# Marketing Campaign Data Cleaning

A pandas notebook that takes a deliberately messy marketing campaign dataset (2,020 rows, 12 columns) and fixes its problems one step at a time.

## What gets cleaned

| Problem | Example | Fix |
|---|---|---|
| Untidy headers | mixed case and spaces | Lowercase with underscores |
| Currency text in `spend` | `$102.82` | Strip symbols and convert to a number |
| Channel typos | `Facebok`, `Gogle`, `Tik_Tok`, `N/A` | Map to the correct name, or to missing |
| Mixed active flags | `Y`, `Yes`, `1`, `True`, `No`, `0`, `False` | Map every value to `True` or `False` |
| Mixed start dates | `2023-10-30`, `2023-11-24 00:00:00`, `22/02/2023` | Parse each format explicitly (slash dates are day first) |
| Repeated `clicks` column | appears twice | Keep the first one |
| End date before start date | 78 campaigns | Set the end date to 30 days after the start |
| Extreme `spend` values | `500000` | Cap at Q3 + 3 × IQR |
| Season hidden in the campaign name | `Q4_Summer_CMP-00001` | Extract into a new `season` column |

The notebook stops with an error if an active flag is not recognised or a date cannot be parsed, so bad values are not hidden.

After cleaning there are 1,195 active and 825 inactive campaigns, and no missing dates.

## Known gaps

- 19 fully duplicated rows are still in the data.
- 19 rows have negative `spend`.
- The cleaned data stays in memory. It is not saved to a file yet.

## Files

```
├── Marketing_Campaign_Data_Cleaning.ipynb   # the cleaning steps
├── marketing_campaign_messy_data.csv        # raw data
└── README.md
```

## How to run

```bash
git clone https://github.com/Badmosa/Data-Marketing_Campaign_Messy_Data.git
cd Data-Marketing_Campaign_Messy_Data
pip install pandas numpy jupyter
jupyter notebook Marketing_Campaign_Data_Cleaning.ipynb
```

The first cell reads the CSV from a path on my computer. Change it to:

```python
campaign_df = pd.read_csv("marketing_campaign_messy_data.csv")
```

Then run the cells from top to bottom.

## Author

**Badmos Adesola Ayomide**, Data Engineer
[LinkedIn](https://linkedin.com/in/badmosayomide) · [Portfolio](https://datascienceportfol.io/badmosayomide02)
