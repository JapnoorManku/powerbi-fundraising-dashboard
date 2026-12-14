# Hospital Foundation Fundraising Dashboard (Power BI)

An interactive Power BI report that tracks donations, donors and campaign progress against goals for a fictional hospital foundation.

> **Note:** All donors, gifts and amounts are synthetic (randomly generated for practice). No real organization's data is used.

## Screenshots

### Page 1: Fundraising Overview
![Fundraising Overview](screenshots/fundraising-overview.png)

### Page 2: Campaign Contributions by City
![Campaign & Donor Analysis](screenshots/campaign-donor-analysis.png)

## What the report shows

**Page 1: Overview**
- KPI cards: total raised ($650,850), number of gifts (500) and number of unique donors (80)
- Monthly giving trend (line chart)
- Amount raised by campaign (column chart)
- Share of giving by donor type: Foundation, Business, Individual (donut chart)
- Top 10 donors by total amount (table with a Top N filter)
- Campaign progress against goal, using a DAX measure (% of Goal)
- Year slicer that filters every visual on the page

**Page 2: Contributions by City**
- Matrix of amount raised per campaign by donor city, with totals
- 100% stacked bar chart showing each city's share of every campaign

## Key findings (sample data)
- Overall giving reached 120.5% of combined campaign goals.
- Memorial & Tribute Gifts was furthest over goal (219.9%); Gala 2025 was furthest under (66.2%).
- Lethbridge donors gave $470,950 of $650,850 (about 72%) of all gifts.
- Foundations gave the largest share by donor type (about 45%).

## Data model
Three tables loaded from Excel (`Practice_Donation_Data.xlsx`):

| Table | Grain | Key |
|---|---|---|
| Donors | One row per donor | DonorID |
| Gifts | One row per gift | GiftID |
| Campaigns | One row per campaign, with goal amount | Campaign |

Relationships (one-to-many):
- `Donors[DonorID]` 1 → * `Gifts[DonorID]`
- `Campaigns[Campaign]` 1 → * `Gifts[Campaign]`

## Skills used
- **Power Query (ETL):** loaded Excel tables and corrected the GiftDate column from a numeric type to Date so date grouping works
- **Data modeling:** star-style model with one-to-many relationships
- **DAX:**
  ```DAX
  % of Goal = DIVIDE(SUM(Gifts[Amount]), SUM(Campaigns[GoalAmount]))
  ```
  `DIVIDE` returns blank instead of an error if a goal is zero or missing.
- **Visuals:** cards, line, column, donut, stacked bar, table, matrix, slicer, Top N filtering
- **Publishing:** published to the Power BI service

## Data limitations noted
- Campaign goals are set per campaign, not per city or per year, so city results show each city's contribution toward a campaign goal rather than a separate city goal.
- Goals are single amounts while gifts span almost three years, which is why some campaigns exceed 100%. Real goals would usually be set per fiscal year.
- Five pairs of individual donors share a name but have different DonorIDs. Two pairs are in the same city and would be flagged for review rather than merged without confirming address or contact details.

## Files
- `Fundraising_Dashboard.pbix`: the Power BI report (open with Power BI Desktop, free for Windows)
- `Practice_Donation_Data.xlsx`: synthetic source data
- `screenshots/`: report page images

## Author
Japnoor Kaur Manku, Computer Science (Minor: Mathematics), University of Lethbridge
