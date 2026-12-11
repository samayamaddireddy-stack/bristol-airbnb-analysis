# Bristol Airbnb Market Analysis

SQL, Python, Excel and Power BI analysis of 2,932 Bristol Airbnb listings, 1.07M calendar rows and 172K reviews.

## Business question

Which Bristol neighbourhoods command the highest prices once home size is accounted for, how does demand seasonality show up in review history, and how do multi-listing hosts differ from single-listing hosts?

## Data

- **Source:** [Inside Airbnb](https://insideairbnb.com/get-the-data/), Bristol, England, scrape dated 22 September 2026.
- **Files used:** detailed `listings`, `calendar` and `reviews` files.
- **Size:** 2,932 listings, 1,070,180 calendar rows (2,932 listings x 365 days), 172,090 reviews.
- **Price units:** nightly prices in pounds sterling (£). The dataset's $ sign is an export artifact, per Inside Airbnb's data dictionary.

## Tools

| Tool | Used for |
|---|---|
| Python (Pandas, NumPy, SciPy) | Cleaning, validation, statistical tests |
| SQL (SQLite) | Star schema, joins, CTEs, window functions |
| Excel | Power Query import, pivot tables, INDEX-MATCH benchmark, cross-check against SQL |
| Power BI | Data model, DAX measures, two-page dashboard |

## Method

1. **Cleaned and validated** all three tables in Python and logged every exclusion.
2. **Modelled** the data as a star schema (fact tables for calendar and reviews; dimensions for listing, host and date) and loaded it into SQLite.
3. **Analysed** with SQL (CTEs, window functions) and Python (Mann-Whitney U tests, because prices are skewed).
4. **Cross-checked** SQL results against Excel pivot tables.
5. **Built** a Power BI model with DAX measures and two dashboard pages.

## Data quality

| Check | Result |
|---|---|
| Duplicate records (listings, reviews, calendar) | 0 |
| Orphaned review or calendar records | 0 |
| Listings with no recorded price | 671 (22.9%) |
| ...of which have zero availability for the next 12 months | 590 |
| Listings with no rating | 288 |
| Listings above the 99th-percentile price (capped for averages) | 23 |
| Columns that were 100% empty and not used | `host_since`, `host_total_listings_count`, `license` |

Reviewer names and review text were dropped before analysis and are not in this repository.

## Findings

**1. Home size, not location, drives apparent price premiums.**
Nightly price correlates strongly with guest capacity (Spearman 0.67). Ranking neighbourhoods by raw nightly price puts large-home areas such as Horfield and Eastville near the top. Per guest, they are among the cheapest.

| Neighbourhood | Median price per guest(£) | Avg guests |
|---|---|---|
| Clifton | 52.94 | 3.9 |
| Hotwells & Harbourside | 51.00 | 4.2 |
| Clifton Down | 50.96 | 4.0 |
| Horfield | 33.25 | 6.4 |
| Eastville | 30.56 | 6.8 |
| Filwood | 27.26 | 6.4 |

Entire homes only; 29 neighbourhoods with at least 15 priced entire homes. Citywide median across all priced entire homes: 40.90 per guest.

**2. Supply is concentrated.**
352 multi-listing hosts (20% of 1,753 hosts) operate 1,531 listings (52.2% of supply). Within entire homes, multi-listing hosts have a higher median price (164.10 vs 152.93, Mann-Whitney p = 0.008). The gap is about 7%. This test does not control for home size or location, so it does not show why the gap exists.

**3. Demand is strongly seasonal.**
Using review volume as a demand proxy (2022-2025): July is the peak at 10,442 reviews (10.8% of the year), August follows with 10,164, and January is the low at 4,455 (4.6%). July runs about 2.3x January, and June to September holds about 40% of annual reviews.

**4. Forward availability.**
Among the 2,261 listings with a recorded price, 38.9% of nights over the next 12 months are unavailable (booked or blocked).

## Dashboard

![Price per guest](dashboard_price_per_guest.png)
![Seasonality](dashboard_seasonality.png)

## Validation

SQL neighbourhood counts were cross-checked against Excel pivot tables built from the same data, and they matched exactly (for example Clifton 148, Central 171, Ashley 159, Clifton Down 136 priced entire homes).

![Excel cross-check](excel_cross_check.png)

## Limitations

- **Review volume is a proxy for demand.** Not every guest leaves a review, and reviews trail the stay.
- **The calendar is forward-looking.** "Unavailable" means booked or blocked by the host, so it is not historical occupancy.
- **Price analysis covers listings with a recorded price.** The 671 without one are mostly listings with no availability, so findings describe currently bookable listings.
- **Prices are listed prices**, not what guests actually paid.
- **Small neighbourhood samples.** Neighbourhoods with fewer than 15 priced entire homes are excluded, and rankings among the remaining small areas (for example 15 to 25 listings) should be read cautiously.
- **Host comparison is descriptive.** It does not control for home size, location or quality.

## Repository contents

- `bristol_airbnb_analysis.ipynb`: cleaning, SQL and statistical tests
- `bristol_excel_analysis.xlsx`: Power Query, pivot tables, benchmark column, cross-check
- `bristol_airbnb_dashboard.pbix`: Power BI model and dashboard
- `neighbourhood_summary.csv`, `seasonality.csv`: summary outputs
- Screenshots used in this README

Raw Inside Airbnb files are not included. Download them from the source above.

## Author

Maddireddy Samaya | [GitHub](https://github.com/samayamaddireddy-stack/bristol-airbnb-analysis)
