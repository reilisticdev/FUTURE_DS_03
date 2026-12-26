# Where 1,819 sales opportunities stood

Task 3 of my Data Science and Analytics internship at Future Interns, January 2026.

A two-page Power BI report on a sales pipeline: how much is open, won and lost, by stage, channel, country and salesperson.

**The data:** a sample workbook of 1,819 opportunities worth $5,375,220, reported from January to June 2015.

## What the report shows

![Part of the report overview: 1,819 opportunities worth $5.4 million, with charts by stage, channel and country](visuals/overview_cropped.png)

| Stage | Opportunities |
|---|---:|
| Identified | 446 |
| Validated | 456 |
| Qualified | 392 |
| Proposal | 359 |
| Won | 133 |
| Lost | 33 |

| Channel | Opportunities | Share |
|---|---:|---:|
| Telesales | 664 | 36.5% |
| Face to face | 565 | 31.1% |
| Partners | 456 | 25.1% |
| Website | 134 | 7.4% |

- **1,653 opportunities were still open.** 133 had been won and 33 lost.
- **The win rate is 80%, but only of the 166 deals that had closed.** Counted against all 1,819 opportunities, wins are 7.3%.
- **Telesales brought in the most opportunities.** The website brought in the fewest.

## How to read it

- **It is a snapshot.** Each deal is counted at the stage it was in when it was reported, so the funnel chart does not show where deals drop out.
- **"Conversion Rate" (27%) is narrow.** It is won deals divided by won deals plus those at proposal stage: 133 of 492.
- **It is sample data,** so none of this describes a real company.

## What I did

- **Power Query:** changed US and UK to full country names so the map could place them, and joined the salesperson table to the opportunities.
- **Model:** added a date table, and a Deal Status column that groups the stages into open, won and lost.
- **DAX:** wrote measures for total opportunities, opportunity value, won, lost, win rate and conversion rate.

```
Win Rate        = Won / (Won + Lost)
Conversion Rate = Won / (Won + Proposal)
```

## Files

| Path | What it is |
|---|---|
| `Data/Sales Opportunities.xlsx` | The data |
| `Data/Map file Json.json` | The shapes for the map |
| `powerbi/Sales_Opportunity_analysis.pbix` | The report. Open it in Power BI Desktop to use the filters. |
| `visuals/` | Screenshots of the report |

**Tools:** Power BI (Power Query, DAX), PowerPoint for the background

See it with my other data projects: [reilyn-naidoo.vercel.app/projects/data-analytics](https://reilyn-naidoo.vercel.app/projects/data-analytics)
