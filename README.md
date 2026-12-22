# Riyadh Residential Real Estate Market Analysis (2020–2025)

An analysis of about 330,000 real estate transactions in Riyadh, using open data from the Saudi Ministry of Justice. I cleaned and analyzed the data in Excel, then built an interactive dashboard in Power BI.

### [Open the interactive dashboard](https://app.powerbi.com/view?r=eyJrIjoiN2E5OTAwYzMtODllMi00YmQ1LTgzNDQtOGM1MjE4NWQ1ZmNkIiwidCI6ImMyYjA0ZGE2LTg0ODctNDFjYy04ODAzLTkwMzIxMDQ4YTc3MiIsImMiOjl9)

The dashboard is in Arabic. Each page is explained in English below.

![Overview](1-overview.png)

*Overview: number of residential transactions (bars) and median price per m² (line) by year.*

## Key findings

- The median residential price per m² rose from SAR 800 to SAR 2,401, about three times higher.
- 2025 had the fewest transactions of the period: 31,564 residential sales, down from 67,473 in 2024.
- The 10 most active districts account for 47% of residential transactions. Most are lower-priced districts on the edge of the city. Al Malqa is the only district on both the most active and the most expensive lists.
- Transactions fell by about 85% in April and May 2020 during the curfew, then recovered in June.

## Tools

- **Excel:** data cleaning in Power Query, analysis with pivot tables and DAX measures
- **Power BI:** a 4-page dashboard with filters for year and property type

The original Power BI file is included as [`riyadh-real-estate.pbix`](riyadh-real-estate.pbix). It opens in Power BI Desktop, which is free.

## Data cleaning

I cleaned the data in Power Query and named each step after what it does. 329,926 transactions remained after cleaning.

- Combined six yearly files and kept only transactions in the city of Riyadh.
- Converted price, date and property count to the correct types, and kept the Gregorian date only.
- Separated the district name from the city name.
- Checked that key fields such as district, price, area and reference number were not empty.
- Removed transactions with zero area, and duplicates by reference number.
- Added a price per m² column.
- Isolated transactions of SAR 1 billion or more so they would not distort the results.

<img src="5-power-query.png" alt="Power Query cleaning steps, named in Arabic" width="300">

The Excel file is not included because it is over the upload limit.

**An error I found in the source:** the Q2 2025 file was a copy of the Q2 2024 data. I replaced it with the official file from the open data portal. Without this, the 2025 figures would have been missing a full quarter.

## Analysis decisions

| Decision | Reason |
|---|---|
| Median instead of average | Very large deals pull the average up and do not represent the market |
| At least 300 transactions to rank the most expensive districts | So a district cannot rank high because of a few deals. I also tested 100, and 7 of the top 10 districts stayed the same |
| At least 50 transactions a year to compare growth | So the 2020 to 2025 comparison rests on enough deals |

## Dashboard pages

### Districts

![Districts](2-districts.png)

*Left: the 10 most active districts. Right: the 10 most expensive by median price per m².*

Demand is concentrated in outer districts such as Al Khair, Arid and Namar. The highest prices are in districts such as Al Nakheel, Al Muhammadiyah and Al Sahafah.

### Growth

![Growth](3-growth.png)

*Median price per m² in 2020 (dark) and 2025 (gold) for the 10 fastest-growing districts.*

The highest growth rates belong to districts that started from very low prices, such as Al Nukhbah (SAR 96 per m²). Established districts give a more useful picture: in Al Olaya, the median rose from SAR 2,648 to SAR 9,856.

### Events

![Events](4-events.png)

*Left: monthly transactions in 2020. Right: monthly transactions in 2024 (dark) and 2025 (gold).*

Transactions in Q1 2025 were about 15% lower than in Q1 2024. From April to December the drop reached 66%, coinciding with the measures announced on 29 March 2025 for the Riyadh real estate market.

## Limitations

- The timing of the 2025 drop does not prove that the measures were its only cause.
- The city median is affected by which districts sell most, so its rise does not mean every district grew by the same rate.
- The data covers only transactions registered with the Ministry of Justice.

## Data source

Ministry of Justice, through the [Saudi Open Data Portal](https://open.data.gov.sa). I downloaded the files from the [Saudi-Real-Estate-Data](https://github.com/civillizard/Saudi-Real-Estate-Data) repository, except the Q2 2025 file, which came directly from the portal.
