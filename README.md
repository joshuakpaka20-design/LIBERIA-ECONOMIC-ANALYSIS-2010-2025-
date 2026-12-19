# Liberia Economic Analysis 2010-2025 (Power BI)

An interactive Power BI dashboard analysing 16 years of Liberia's economy: GDP, growth and inflation, trade, digital development and income per person.

![Dashboard screenshot](images/dashboard.png)
<!-- Add a screenshot of your dashboard at images/dashboard.png -->

## Key findings

| Area | Finding |
|---|---|
| GDP | $2.0B (2010) to $5.25B (2025), 2.6x larger, about 6.6% a year. Stalled at $3.2-3.4B from 2013 to 2020 |
| Growth vs inflation | Inflation was higher than growth in 14 of 16 years. Inflation peaked at 27% in 2019. Since 2021 it has averaged 8.4% against growth of about 4.7% |
| Trade balance | Deficit fell from $1.80B in 2014 (about 56% of GDP) to $0.41B in 2024 (about 9%) |
| Digital development | Internet use 2.3% to 32.2%; electricity access 5.3% to 34.9% (2010-2024). Progress has slowed to about 1 point a year |
| GDP per capita | $492 to $915, but stuck between $617 and $715 for eight years (2014-2021) |
| Exports and imports | Exports $0.33B to $1.35B (4.2x); imports $0.87B to $1.76B. Exports covered 77% of imports in 2024, up from 37% in 2010 |

Full write-up with charts' data, tables and recommendations: **[ANALYSIS.md](ANALYSIS.md)**

## Data

- **File:** `data/liberia_economic_analysis.csv` (13 columns, one row per year, 2010-2025)
- **Source:** World Bank, World Development Indicators (WDI), Liberia, plus author's calculations
- **Note:** Power Query applies corrections on top of the CSV for several columns (inflation, population growth, internet, electricity, exports, imports for all years; GDP, population and GDP per capita for 2010-2015). The dashboard shows the corrected values.
- **Missing data:** 2025 trade, internet and electricity figures are not yet published. The dashboard falls back to the latest year with data (2024).

> TODO before publishing: confirm the source of GDP growth % and of 2016-2025 GDP, population and GDP per capita, and whether 2025 values are actuals or estimates.

## Data model

| Table | Purpose |
|---|---|
| `liberia_economic_analysis` | Fact table, one row per year, with all indicators and the DAX measures |
| `Year` | Year dimension for slicers (related to the fact table on year, one-to-many) |
| `Chapter` | Calculated table used for the narrative sections |

The model has 70+ DAX measures. Added for the analysis (display folder `Analysis`):

| Measure | What it does |
|---|---|
| `GDP CAGR` | Compound annual growth rate of GDP across the selected years |
| `GDP Per Capita CAGR` | Same, for GDP per capita |
| `Median Inflation` | Median annual inflation, less distorted by the 2018-2020 spike |
| `Trade Coverage Ratio` | Exports as a share of imports for the latest year with trade data |

Percentage and per-capita columns are set to "Don't summarize" so they can't be summed by accident.

## How to open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Download `Liberia Economic Analysis.pbix` from this repository.
3. The data source path is set to a local folder. Go to **Home > Transform data > Data source settings**, choose **Change Source**, and point it to `data/liberia_economic_analysis.csv` in your copy of the repo.
4. Click **Refresh**.

## Limitations

- GDP is in nominal US dollars; growth rates are annual percentages as given in the source.
- The people-without-electricity estimates in the analysis are the author's calculation (access % x population), not published figures.
- The analysis shows patterns in the data, not proven causes. Drivers of inflation, for example, need separate investigation.

## Tools

Power BI, DAX, Power Query (M)

## Author

[Your name] - [LinkedIn profile link]
