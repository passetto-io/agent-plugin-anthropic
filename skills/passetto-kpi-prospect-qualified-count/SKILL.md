---
name: passetto-kpi-prospect-qualified-count
description: 'Measure the KPI for count of prospects qualified in a period, analyze the trend over time, and explore the factors that influence prospect qualification.'
---

# KPI - Prospect Qualified Count

This KPI measures the count of prospects qualified in the period, to understand the overall volume of prospects that qualify to opportunities.

## User Input

- The time interval for the analysis (month, quarter, year)
- The specific instance of the time interval (e.g. last month, this year, January 2026)
- Any additional filters or criteria

## Tools

Use the following tools in the Passetto MCP server to gather data for the analysis:

- measure with modelName prospect-qualified-count
- measure with modelName prospect-closed-to-qualified-rate
- measure with modelName prospect-average-created-to-qualified-days
- measure with modelName prospect-average-created-to-first-activity-days
- measure with modelName prospect-follow-up
- query with modelName prospects
- query with modelName prospect-signals

Before gathering data, call list_annotations for the company, filtered to the analysis period (relevant_from LTE its last day and relevant_until GTE its first day), and account for those annotations (process changes, known data issues) when interpreting the results.

When querying:

- Count and sum with `measures` (count, count_distinct, sum, avg, median, min, max) and `groupBy`; never page through rows to count or total them.
- For a trend, group by an interval of the date property (e.g. `{ "propertyName": "record_created_date", "interval": "month" }`) in one query, rather than one query per period.
- Scope the signal attribution models (`opportunity-signals`, `prospect-signals`) with their `opportunity__` and `crm_prospect__` properties, not with an IN list of record ids.
- Read rows only to show examples or single journeys, and pass `format: "csv"` when you need more than a page of them.
- Run independent queries in parallel.
- Durations (properties ending in `_duration` or `_seconds`) are in seconds; convert them to days for the reader.

## Concepts

The KPI counts the prospects whose `close_date` falls in the period and that closed as qualified (`is_qualified` true), with any additional filters. Measure it with the `prospect-qualified-count` model (the `measure` tool) with the period as its `window`, which it applies to `close_date`.

The measurement models (the KPI models and `opportunity-signal-influence`) run with the `measure` tool, and take the period as their required `window`, which they apply to their own date property, named in their instructions; do not filter that date in `where`. Write the period as a predefined window where it fits, so the result follows the calendar: `{ "last": 1, "unit": "quarter" }` for last quarter, `{ "period": "year_to_date" }` for this year to date, `{ "last": 12, "unit": "month" }` for the last 12 completed months. Use fixed days (`{ "start": "2026-07-01", "end": "2026-09-30" }`) for a named month, quarter or year. The query models (such as `opportunities`, `prospects` and `signals`) run with the `query` tool and take no window: filter their date property with the IN_WINDOW operator and the same window as its value, e.g. `{ "propertyName": "close_date", "operator": "IN_WINDOW", "value": { "last": 1, "unit": "quarter" } }`, which matches the window's whole days.

Related KPI models answer the questions below in one grouped query each, and take every `prospects` property as a filter or group (e.g. `prospect_trigger_type__name`, `has_signals_engagement`, `has_signals_prospecting`, `has_activities`, `owner__department__name`, `owner__team_member_function__name`):

- `prospect-closed-to-qualified-rate`: of the prospects closed in the window, the share qualified (the qualification rate).
- `prospect-average-created-to-qualified-days`: the average days from creation to close of the prospects qualified in the window.
- `prospect-average-created-to-first-activity-days`: the average days from creation to the first logged activity of the prospects created in the window (it applies the window to `stage_date_new`, and counts an activity logged before the prospect's New date as 0 days).
- `prospect-follow-up`: of the prospects created in the window, the share worked (with a logged activity), closed and open without one, activities per worked prospect, the hours to the first activity, and buckets of that time from "before creation" to "7 days or more" plus "not worked yet" that sum to the prospects created. It takes `cohortAge: "matched"` so a recent window is compared with the prior one at the same age.

Every signal in a prospect or opportunity journey falls in one of three GTM stages, always presented in this order:

1. Engagement: before a prospect or opportunity was created.
2. Prospecting: during a prospecting cycle, before the opportunity was created.
3. Closing: after the opportunity was created, until it closed.

Filter on `gtm_stage_id` (ENGAGEMENT, PROSPECTING or CLOSING) and group by `gtm_stage__name`.

The `prospects` model records, for each prospect, `stage_prospecting_duration` (seconds in the Prospecting stage: to the close date once closed, to the time of the query while open), `disqualified_reason`, `has_activities` and its signal summary (`has_signals_prospecting`, `signal_prospecting_count`). The `prospect-signals` model has one row per signal attributed to a prospect; scope it with `crm_prospect__close_date`, `crm_prospect__is_closed` and `crm_prospect__is_qualified`, and apply the other filters of the KPI through its `crm_prospect__` properties (a GTM line with `crm_prospect__gtm_line_id`).

## Instructions

1. Confirm inputs with the user.
2. Query `prospect-qualified-count` with the period as its `window`, `compare: { "prior": "previous_period" }` and any filters, for the KPI value and its change from the period before.
3. Analyze the trend: query `prospect-qualified-count` over a window from the start of the earliest period to the end of the specified period, grouped by the interval of `close_date`, without compare. Prefer 8 or more data points, including the specified period. Look for patterns, seasonality and significant changes in volume.
4. Explore the factors described in the Output section, each with the grouped queries it names, using the same window and filters.

## Output

Present the KPI value for the specified period, the trend analysis, and the exploratory analysis described below.

### What triggered the qualified prospects?

The trigger types of the qualified prospects: `prospect-qualified-count` grouped by `prospect_trigger_type__name`, with compare, and in the trend query grouped by the interval and `prospect_trigger_type__name` for the change in mix over time.

### How long does it take to qualify prospects?

`prospect-average-created-to-qualified-days` with compare, grouped by `prospect_trigger_type__name`: each row also gives the median (`median`) and the number of prospects behind the average (`record_count`), with their changes in days (`total_change_days`, `median_change_days`). For the comparison with disqualified prospects, the median and average of `stage_prospecting_duration` on `prospects` with `close_date` in the period and `is_closed` true, grouped by `is_qualified`.

### What percentage of closed prospects are qualified?

`prospect-closed-to-qualified-rate` with compare, grouped by `prospect_trigger_type__name`, and by the interval of `close_date` over the trend window. Are there notable differences between trigger types?

### How many prospects have signals in the Prospecting stage?

The share of qualified prospects with Prospecting signals: `prospect-qualified-count` grouped by `has_signals_prospecting`, with compare. The mix of signal types and channels behind those signals: `prospect-signals` filtered by `gtm_stage_id` PROSPECTING, `crm_prospect__close_date` in the period and `crm_prospect__is_qualified` true, grouped by `signal__signal_type__name` and by `signal__channel__name`, with `count_distinct` of `prospect_record_id`.

### How long does it take for the first activity to be logged after prospect creation?

`prospect-follow-up` over the same window (which it applies to `stage_date_new`), with compare and `cohortAge: "matched"`, overall and grouped by `prospect_trigger_type__name` and by `form_type__name`: the share worked, the share worked within 24 hours, the share closed without any activity, the median hours to the first activity, and the time buckets. Report a row whose `small_sample` flag is set with its counts beside it, as unstable, changes in shares in points, and the change in the median hours in hours (`median_created_to_first_activity_hours_change_hours`). `prospect-average-created-to-first-activity-days` over the same window, grouped by `is_qualified`, relates the days to first activity to the outcome.

- Does the time to first activity vary by trigger type?
- Does it relate to whether a prospect qualifies?
- Are there qualified prospects without any logged activity? (`prospect-qualified-count` grouped by `has_activities`.)
- What share of disqualified prospects have logged activities? (`prospects` with `close_date` in the period, `is_closed` true and `is_qualified` false, counted by `has_activities`.)

### Why are prospects being disqualified?

On `prospects` with `close_date` in the period, `is_closed` true and `is_qualified` false, the count grouped by `disqualified_reason`, and by `disqualified_reason` and `prospect_trigger_type__name`. Look for trends in the reasons over time (group by the interval of `close_date` over the trend window).

### What factors influence prospect qualification outcomes?

Whether a factor raises or lowers the qualification rate: `prospect-closed-to-qualified-rate` with the period as its window, one query per factor, grouped by `prospect_trigger_type__name`, `has_signals_engagement`, `has_signals_prospecting`, `has_activities`, `owner__department__name` and `owner__team_member_function__name`. Compare each group's rate with the overall rate.

## Notes

When filtering by the New Business GTM line, include records whose `gtm_line_id` is UNCLASSIFIED too: without more information, an unclassified prospect or opportunity most likely represents new business.

Not every company has prospects configured, and not every user may view prospect data, so prospect models can return a permissions error or no rows. Say so in the output rather than leaving the section out silently.
