# EUR/USD 2026 – Power BI report

How did the euro do against the US dollar in 2026? This one-page Power BI report answers that with the ECB's daily reference rate. It's a practice project, and I'll keep improving it as I learn more Power BI.

## Data

- **Source:** ECB Data Portal, series `EXR.D.USD.EUR.SP00.A` (US dollar per euro, 2:15 pm CET)
  https://data.ecb.europa.eu/data/datasets/EXR/EXR.D.USD.EUR.SP00.A
- **Period:** 2 Jan – 18 Dec 2026, 248 ECB working days
- `ECB_EURUSD_2026_raw.csv` – the file as downloaded (32 columns)
- `EURUSD_2026_clean.xlsx` – cleaned in Excel: `Rates`, `AllDays` (every calendar day, gaps marked), `Monthly`, `CleaningLog`

## Cleaning

- The ECB file has 32 columns. I only needed the date and the rate, so I removed the other 30
- Changed the date and the rate from text to proper types
- Checked for blanks and odd status values, and found none
- Added month, month number and daily % change
- Mapped the 104 missing days: 100 weekends and 4 ECB holidays (1 Jan, 3 Apr, 6 Apr, 1 May)

I did the same steps in Power Query too. You can see them under Transform data → Rates → Applied steps.

## Measures (DAX)

Latest Rate, Change % (since 2 Jan), High, Low, Average Rate (used for the monthly averages).

## Dashboard

KPI cards, month slicer, daily rate line, average rate by month, and the biggest daily rises and drops.

## What it shows

| | |
|---|---|
| 2 Jan → 18 Dec | 1.1721 → 1.0704 (**-8.7 %**) |
| High | 1.1974 on 28 Jan |
| Low | 1.0704 on 16 and 18 Dec |
| Biggest daily rise / drop | +1.29 % on 8 Apr / -1.12 % on 18 Jun |
| Best / worst month to swap EUR into USD | Feb (1.1824 avg) / Dec (1.0804 avg) |

The euro fell in every month from September to December.

## Open it

1. Download the repo (Code → Download ZIP) and extract it to `C:\EURUSD`
2. Open `EURUSD_2026.pbip` in Power BI Desktop
3. Home → Refresh
