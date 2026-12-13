# 🚕 NYC Yellow Taxi Dashboard: 2019 vs 2020 (Power BI)

A three-page Power BI report built from NYC Taxi and Limousine Commission (TLC) yellow-taxi trip records, answering a fleet owner's question: **how badly did 2020 hit our trips and revenue, and where?**

**Tools:** Power BI Desktop · Power Query · DAX · star-schema data model

> Data note: the report uses a **sample of 1 trip in 500**, so counts are about 1/500 of the real totals. Percentages are reliable; very small groups are not.

---

## Main finding

**Trips fell about 71% in 2020 (168,547 → 48,791), and April was the worst month at −96.6%.** Revenue fell from 3,218,691.90 to 898,025.57. Among the boroughs, Queens lost the largest share of its trips.

## Report pages

### 1. Overview
KPI cards (Trips, Revenue, Average per Trip, Trips YoY %), trips by month against the same month a year earlier, trips by payment type, cumulative revenue (Revenue YTD) and card tip percentage by year.

![Overview](images/overview.png)

### 2. Places
Top 10 pickup zones with trips, trips last year and a colour-scaled year-on-year change, trips by pickup borough, and the top 10 dropoff zones (using the inactive dropoff relationship).

![Places](images/places.png)

### 3. Story
Year-on-year change in trips by month for 2020, and by borough, with a recommendation for the fleet owner.

![Story](images/story.png)

---

## How the data was prepared (Power Query)

The source file had real data-quality problems. These rules were applied in order, and the row count was checked after each step:

| Step | Rule | Rows left |
|---|---|---|
| Start | Raw sample | 217,911 |
| R1 | Keep pickups from 1 Jan 2019 up to (not including) 1 Jan 2021 | 217,908 |
| R2 | Keep trips whose dropoff is not before the pickup | 217,868 |
| R3 | Keep trips with `total_amount` ≥ 0 (negative totals are refunds) | 217,338 |

Other steps: set column types; replaced empty `payment_type` with 5 (Unknown) and empty `RatecodeID` with 99 (Unknown); added a `pickup_date` column for the date relationship; removed five unused columns (14 columns left). Odd but real rows (0-mile trips, 0 passengers, Unknown zones) were deliberately kept.

## Data model

Star schema: the `trips` fact table connects to `dates` (by `pickup_date`), `zones` (pickup zone is the active relationship; dropoff zone is an inactive one used by a dedicated measure), `payment_types` and `rate_codes`. A separate date table covers every day from 1 Jan 2019 to 31 Dec 2020 (731 rows) and is marked as the date table.

## Measures (DAX)

Total Trips · Revenue · Average per Trip · Trips Last Year · Trips YoY % · Revenue YTD · Card Tip % · Dropoff Trips · % of Trips

Card Tip % only uses card payments, because the TLC records tips only for card payments; cash tips are not in the data.

## Checks against known totals

| Measure | 2019 | 2020 |
|---|---|---|
| Trips | 168,547 | 48,791 |
| Revenue | 3,218,691.90 | 898,025.57 |
| Average per Trip | 19.10 | 18.41 |
| Trips YoY % | n/a | −71.1% |

## Limitations

- Sample of 1 in 500 trips, not the full dataset.
- Cash tips are not recorded, so tip analysis covers card payments only.
- 2019 is the earliest year, so there is no year-on-year comparison for 2019.
- Not included: an airport comparison chart.

## Data source

NYC Taxi and Limousine Commission (TLC), *Trip Record Data* (yellow taxi, 2019–2020) and *Taxi Zone Lookup Table*, via NYC Open Data. The sample was prepared for a data analytics training program.

## Authors

**Mohammad Radwan Aljarrah**: Data Analytics trainee · [LinkedIn](https://www.linkedin.com/in/mohammed-aljarrah-27a622243) · aljarrahmohamad7@gmail.com


**Omar Ahmad Alshorman**: Data Analytics trainee · [LinkedIn]([https://www.linkedin.com/in/omar-alshorman-388936221/) · 
alshormanomar7@gmail.com
