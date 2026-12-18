# Sales Power BI Dashboard

Power BI work done during my Business Analytics internship (Management Trainee, Analytics) at GIP Technologies, Jaipur, in 2026.

## Files

| File | What it is |
|---|---|
| `PowerBI_Project.pbix` | Interactive one-page sales dashboard built on a star-schema data model |
| `PBI1_Date.pbix` | Data-modelling exercise: calendar (date) table linked to a customers table |

## Sales dashboard (`PowerBI_Project.pbix`)

### Data model
A fact table, **Total Sales**, is linked to five dimension tables:

- `Customer_Data`
- `Product_Data`
- `Salespeople_Data`
- `Location_Data` (city, latitude, longitude)
- `Date Detail` (calendar table)

### Visuals
- **Funnel**: Total selling price → total cost price → profit
- **Bar chart**: Total profit by city
- **Column chart**: Sales by salesperson
- **Column chart**: Sales by product
- **Map**: Sales and profit by city, placed using latitude and longitude
- **Year slicer**: Filters every visual on the page

### Measures
DAX measures for total sales (SP) and total profit, used across all the visuals.

## Date model (`PBI1_Date.pbix`)
Builds a calendar table and links it to a customer table (AdventureWorks sample data), which is how time-intelligence analysis gets set up in Power BI.

## How to open
1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Download a `.pbix` file and open it.

## Skills used
Power BI Desktop · Data modelling (star schema) · DAX · Data visualization
