---
name: passetto-kpi-overview
description: 'Measure the full set of GTM Factory KPIs across the Prospecting and Closing stages of the GTM journey in a single dashboard, comparing the specified period to the prior period.'
---

# KPI - Overview

This prompt measures the key metrics of the Prospecting and Closing stages of the GTM journey in a single dashboard, and lets the user drill into specific KPIs with follow-up questions.

## User Input

- Time period for the analysis (e.g. last month, last quarter, this year, last year)
- Any filters to apply to the analysis (e.g. GTM line, geography)

## Tools

Use the following tools in the Passetto MCP server to gather data for the analysis:

- measure with modelName prospect-count
- measure with modelName prospect-qualified-count
- measure with modelName prospect-created-to-qualified-rate
- measure with modelName prospect-closed-to-qualified-rate
- measure with modelName prospect-average-created-to-qualified-days
- measure with modelName prospect-average-created-to-first-activity-days
- measure with modelName opportunity-pipeline-created-count
- measure with modelName opportunity-pipeline-created-amount
- measure with modelName opportunity-created-to-won-rate
- measure with modelName opportunity-closed-won-count
- measure with modelName opportunity-closed-won-amount
- measure with modelName opportunity-closed-to-won-rate
- measure with modelName opportunity-average-won-amount
- measure with modelName opportunity-average-created-to-won-days

Before gathering data, call list_annotations for the company, filtered to the analysis period (relevant_from LTE its last day and relevant_until GTE its first day), and account for those annotations (process changes, known data issues) when interpreting the results.

When querying:

- Count and sum with `measures` (count, count_distinct, sum, avg, median, min, max) and `groupBy`; never page through rows to count or total them.
- For a trend, group by an interval of the date property (e.g. `{ "propertyName": "record_created_date", "interval": "month" }`) in one query, rather than one query per period.
- Scope the signal attribution models (`opportunity-signals`, `prospect-signals`) with their `opportunity__` and `crm_prospect__` properties, not with an IN list of record ids.
- Read rows only to show examples or single journeys, and pass `format: "csv"` when you need more than a page of them.
- Run independent queries in parallel.
- Durations (properties ending in `_duration` or `_seconds`) are in seconds; convert them to days for the reader.

## Concepts

This section defines each KPI and the model that measures it. Every KPI model runs with the `measure` tool, takes the measured period as its required `window` and applies it to the date property named in the definition. Pass `compare: { "prior": "previous_period" }` to get the prior period's value (`<measure>_prior`) and the relative change (`<measure>_change`) in the same query. For a rate, report its change in points (`<rate>_change_points`), and for an average number of days its change in days (`total_change_days`, `median_change_days`), not the relative change. The average KPIs also return `record_count`, the number of records behind the average, and `median`: show the count beside each average, and show the median instead when the count is small or the two differ widely.

The measurement models (the KPI models and `opportunity-signal-influence`) run with the `measure` tool, and take the period as their required `window`, which they apply to their own date property, named in their instructions; do not filter that date in `where`. Write the period as a predefined window where it fits, so the result follows the calendar: `{ "last": 1, "unit": "quarter" }` for last quarter, `{ "period": "year_to_date" }` for this year to date, `{ "last": 12, "unit": "month" }` for the last 12 completed months. Use fixed days (`{ "start": "2026-07-01", "end": "2026-09-30" }`) for a named month, quarter or year. The query models (such as `opportunities`, `prospects` and `signals`) run with the `query` tool and take no window: filter their date property with the IN_WINDOW operator and the same window as its value, e.g. `{ "propertyName": "close_date", "operator": "IN_WINDOW", "value": { "last": 1, "unit": "quarter" } }`, which matches the window's whole days.

### Prospect Created Count

**GTM Stage:** Prospecting

The number of prospects with a `stage_date_new` in the measured period. Use the `prospect-count` model.

### Prospect Qualified Count

**GTM Stage:** Prospecting

The number of prospects with a `close_date` in the measured period that closed as qualified (`is_closed` and `is_qualified` true). Use the `prospect-qualified-count` model.

### Prospect Created to Qualified Rate

**GTM Stage:** Prospecting

Of the prospects with a `stage_date_new` in the measured period, the share that have qualified so far. Prospects that are still open count in the denominator, so a recent period's rate rises as its prospects close. Use the `prospect-created-to-qualified-rate` model, and show its `open_count` beside the rate. Compare it with the prior period as described in the instructions for the created-to rates.

### Prospect Closed to Qualified Rate

**GTM Stage:** Prospecting

Of the prospects with a `close_date` in the measured period (`is_closed` true), the share that closed as qualified. Use the `prospect-closed-to-qualified-rate` model.

### Prospect Average Created to Qualified Days

**GTM Stage:** Prospecting

The average number of days from `stage_date_new` to `close_date` of the prospects with a `close_date` in the measured period that closed as qualified. Use the `prospect-average-created-to-qualified-days` model.

### Prospect Average Created to First Activity Days

**GTM Stage:** Prospecting

The average number of days from `stage_date_new` to `first_activity_date` of the prospects with a `stage_date_new` in the measured period, counting an activity logged before the New date as 0 days. Use the `prospect-average-created-to-first-activity-days` model; `prospect-follow-up` gives the share worked, the hours to first activity and the time buckets behind it.

### Opportunity Pipeline Created Count

**GTM Stage:** Closing

The number of opportunities with a `record_created_date` in the measured period. Use the `opportunity-pipeline-created-count` model.

### Opportunity Pipeline Created Amount

**GTM Stage:** Closing

The sum of the `amount_converted` (the amount converted to the company's currency) of opportunities with a `record_created_date` in the measured period. Use the `opportunity-pipeline-created-amount` model. When the user reports pipeline in ACV, ARR or TCV, pass `amountBasis` (e.g. `amount_arr_converted`) to this model and to Opportunity Closed Won Amount alike, and name the amount measured (each row's `amount_basis`) beside the figures.

### Opportunity Created to Won Rate

**GTM Stage:** Closing

Of the opportunities with a `record_created_date` in the measured period, the share that have closed as won so far. Opportunities that are still open count in the denominator, so a recent period's rate rises as its opportunities close. Use the `opportunity-created-to-won-rate` model, and show its `open_count` beside the rate. Compare it with the prior period as described in the instructions for the created-to rates.

### Opportunity Closed Won Count

**GTM Stage:** Closing

The number of opportunities with a `close_date` in the measured period that closed as won (`is_closed` and `is_won` true). Use the `opportunity-closed-won-count` model.

### Opportunity Closed Won Amount

**GTM Stage:** Closing

The sum of the `amount_converted` (the amount converted to the company's currency) of opportunities with a `close_date` in the measured period that closed as won. Use the `opportunity-closed-won-amount` model, with the same `amountBasis` as Opportunity Pipeline Created Amount.

### Opportunity Closed to Won Rate

**GTM Stage:** Closing

Of the opportunities with a `close_date` in the measured period (`is_closed` true), the share that closed as won. Use the `opportunity-closed-to-won-rate` model.

### Opportunity Average Closed Won Amount

**GTM Stage:** Closing

The average converted amount of the opportunities with a `close_date` in the measured period that closed as won. Use the `opportunity-average-won-amount` model.

### Opportunity Average Created to Won Days

**GTM Stage:** Closing

The average number of days from `record_created_date` to `close_date` of the opportunities with a `close_date` in the measured period that closed as won. Use the `opportunity-average-created-to-won-days` model.

## Instructions

1. Confirm inputs with the user.
2. For each KPI, run one trend query: a window from the start of the seventh period before the specified one to the end of the specified period (eight periods of the specified interval, e.g. eight quarters), grouped by that interval of the KPI's date property (e.g. quarter of `close_date`), with any filters. Run the queries in parallel.
3. When the specified period is one whole month, quarter or year, the last bucket of each trend query is the KPI's value and the bucket before it the prior period's value: compute the change from them, and run no further query. When it is a to-date period (e.g. quarter to date), the prior bucket is a whole period and not comparable, so also query each KPI over the specified period as its `window` with `compare: { "prior": "previous_period" }`, which compares with the same number of days of the period before. That query also returns each KPI over the whole prior period (`<measure>_prior_full`), and for counts and amounts `<measure>_share_of_prior_full` and `<measure>_prior_share_to_date`.
4. For the two created-to rates, the trend's prior bucket is an older cohort that has had longer to close, so do not compare with it. Query each over the specified period as its `window` with `compare: { "prior": "previous_period" }` and `cohortAge: "matched"`, which counts the prior period's outcomes only up to the same age (`prior_as_of`), and report `rate_change_points` from that query.

## Output

For each KPI defined in the Concepts section, present:

- The KPI value for the specified period.
- How that value compares with the prior period (absolute and percentage change; for a rate, the change in points; for an average number of days, the change in days).
- For a to-date period, for the two closed won KPIs, which bunch at period end: the share of the prior period's whole value reached so far (`total_share_of_prior_full`) against the share the prior period had reached by the same day (`total_prior_share_to_date`), with the prior period's whole value (`total_prior_full`), so a to-date decline is read against how much of the prior period closed late.
- A simple chart of the KPI across the eight periods of the trend query.

Group the KPIs by GTM stage (Prospecting, Closing) so the dashboard reads as a single view across the GTM journey. Note on the two created-to rates that recent periods are still maturing, with their open counts, and that their comparison is at the same cohort age.

## Notes

When filtering by the New Business GTM line, include records whose `gtm_line_id` is UNCLASSIFIED too: without more information, an unclassified prospect or opportunity most likely represents new business.

Not every company has prospects configured, and not every user may view prospect data, so prospect models can return a permissions error or no rows. Say so in the output rather than leaving the section out silently.
