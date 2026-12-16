# Air Cargo | SQL Data Analysis & Dimensional Modelling

A SQL project on four source files covering customers, flights, routes and ticket sales. The data is loaded into SQLite, cleaned in a staging layer, modelled dimensionally, analysed for three business questions, and checked with validation queries.

The dataset comes from a SQL training project. I extended it with the dimensional model, the validation layer and the reporting view.

## Business problem

Air Cargo wants to understand three things: which customers fly regularly, which routes carry the most traffic, and how ticket revenue is split across cabin classes and airline brands. The answers support route planning and customer retention decisions.

## Data

Four files, 200 rows in total.

| File | Rows | Content |
| --- | --- | --- |
| customer.csv | 50 | customer id, name, date of birth, gender |
| routes.csv | 49 | route, flight number, both airports, aircraft, distance |
| passengers_on_flights.csv | 50 | customer, route, seat, class, travel date |
| ticket_details.csv | 50 | purchase date, customer, aircraft, class, price, brand |

Two things in the source shape the whole model. Dates arrive as DD-MM-YYYY, and SQLite has no date type, so they are stored as ISO text. And ticket_details has no flight number and no route id, so a ticket cannot be linked to a route.

## Approach

The project is built in layers.

Load. Four tables with types, primary keys, CHECK constraints and foreign keys. passengers_on_flights gets a composite primary key on customer, flight number and travel date, because the source has no single key. Dates are converted to ISO text during the load.

Staging. Four views that rename columns, correct two source spelling problems and calculate line revenue once. No joins and no aggregation, so the row counts stay the same. The raw tables are left untouched.

Model. A dimensional model with two fact tables sharing four dimensions, all built from staging.

| Table | Grain |
| --- | --- |
| fct_flights | one row per customer per flight per travel date |
| fct_tickets | one row per ticket purchase line |
| dim_customer | one row per customer |
| dim_routes | one row per route |
| dim_aircraft | one row per aircraft type |
| dim_class | one row per travel class |

![Star schema](schema.png)

Two fact tables are used instead of one because tickets have no flight key. Joining tickets to flights on customer alone matches one ticket line to several flights and counts the same revenue more than once. Keeping the facts separate avoids that. Revenue is therefore reported at ticket level and not per route.

Reporting. One view joins the flight fact to its dimensions, so a report can query a single object. It returns 50 rows, the same as the fact table.

## Main findings

Repeat customers carry the traffic. 14 of the 33 customers who travelled flew more than once, and together they account for 31 of the 50 flight records, which is 62% of all flights. Nineteen customers flew once.

The premium cabins bring in most of the revenue. Business is 39.3% of revenue and First Class 31.8%. Together the two premium classes take 71% of revenue from 26 of the 50 ticket lines. Average price explains it: Business 464 per ticket, Economy 142.

The route rankings do not agree. There is no single busiest route: CAK-ANI and JFK-LAX are tied with 3 passengers each. The longest route, CBM-BOI at 8,989 miles, carries no passengers at all. Volume and distance point at different routes.

A source quality problem was found and fixed. British Airways appeared under two spellings, Bristish Airways with 9 rows and British Airways with 1. Grouping by brand without correction splits one carrier in two and understates it by roughly ninety percent. The staging layer corrects this.

## Validation

All validation checks passed, including dimension key uniqueness, orphan records, fact grain and revenue reconciliation.

Orphan checks use a LEFT JOIN to the parent table and a filter for NULL. The ticket table has no key, so it is checked for duplicate rows instead.

Source revenue minus modelled revenue is 0, and source row count minus modelled row count is 0. All 50 rows and all 15,369 pass through the pipeline without loss or duplication.

## How to run

The notebook runs in Google Colab or locally with Python and pandas, and needs no database server.

Open Air_Cargo_Analysis.ipynb and upload the four CSV files from the data folder to the notebook session. Run the cells in order. The first cell creates the SQLite database and loads the files, and it can be re-run at any time to start from a clean database.

The validation cells at the end should return 0 for every check.

## Limitations

Revenue is not reported per route. Tickets have no flight key in the source and the join that would connect them duplicates revenue, so revenue stays at ticket level.

no_of_tickets is 1 on every row, so the number of tickets and the number of purchase lines are the same in this dataset. On real data they would differ.

In 2020, nine months have exactly two ticket lines, January and June have none, and December has three. This regular pattern suggests the data may be generated, so it should not be used to draw conclusions about demand.

Seventeen of the 49 routes have no flights, so they do not appear in the route analysis.

The dataset is 200 rows, so nothing here demonstrates performance on large volumes.

## Notes on SQLite

SQLite was used so the project runs anywhere with no server. A few differences matter if this is moved to a cloud warehouse such as Snowflake.

| SQLite | Snowflake |
| --- | --- |
| dates stored as ISO text | DATE type, converted at load with TO_DATE |
| strftime('%Y-%m', p_date) | DATE_TRUNC('month', p_date) |
| CTE plus outer ORDER BY for ranking | QUALIFY on the window function |
| plain view | MATERIALIZED VIEW if the query becomes heavy |
| foreign keys declared but not enforced by default | primary and foreign keys are not enforced on standard tables either, so data quality checks are still required |
