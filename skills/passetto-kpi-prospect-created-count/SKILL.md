---
name: passetto-kpi-prospect-created-count
description: 'Measure the KPI for count of prospects created in a period, analyze the trend over time, and explore the factors that influence prospect creation volume.'
---

# KPI - Prospect Created Count

This KPI measures the count of prospects created in the period, to understand the overall volume of prospects created.

## User Input

- The time interval for the analysis (month, quarter, year)
- The specific instance of the time interval (e.g. last month, this year, January 2026)
- Any additional filters or criteria

## Tools

Use the following tools in the Passetto MCP server to gather data for the analysis:

- measure with modelName prospect-count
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

The KPI counts the prospects whose `stage_date_new` falls in the period, with any additional filters. Measure it with the `prospect-count` model (the `measure` tool) with the period as its `window`, which it applies to `stage_date_new`. The model takes every `prospects` property as a filter or group, so the breakdowns below are single grouped queries on it.

The measurement models (the KPI models and `opportunity-signal-influence`) run with the `measure` tool, and take the period as their required `window`, which they apply to their own date property, named in their instructions; do not filter that date in `where`. Write the period as a predefined window where it fits, so the result follows the calendar: `{ "last": 1, "unit": "quarter" }` for last quarter, `{ "period": "year_to_date" }` for this year to date, `{ "last": 12, "unit": "month" }` for the last 12 completed months. Use fixed days (`{ "start": "2026-07-01", "end": "2026-09-30" }`) for a named month, quarter or year. The query models (such as `opportunities`, `prospects` and `signals`) run with the `query` tool and take no window: filter their date property with the IN_WINDOW operator and the same window as its value, e.g. `{ "propertyName": "close_date", "operator": "IN_WINDOW", "value": { "last": 1, "unit": "quarter" } }`, which matches the window's whole days.

Every signal in a prospect or opportunity journey falls in one of three GTM stages, always presented in this order:

1. Engagement: before a prospect or opportunity was created.
2. Prospecting: during a prospecting cycle, before the opportunity was created.
3. Closing: after the opportunity was created, until it closed.

Filter on `gtm_stage_id` (ENGAGEMENT, PROSPECTING or CLOSING) and group by `gtm_stage__name`.

The `prospects` model records each prospect's signal summary (`has_signals_engagement`, `signal_engagement_count`) and the time it spent in the Engagement stage before it was created (`stage_engagement_duration`, in seconds). The `prospect-signals` model has one row per signal attributed to a prospect; scope it to the prospects created in the period with `crm_prospect__stage_date_new`, apply the KPI's other filters through its `crm_prospect__` properties (a GTM line with `crm_prospect__gtm_line_id`), and scope it to the Engagement stage with `gtm_stage_id`. Its `stage_engagement_last_touch` flag marks each prospect's last Engagement signal.

## Instructions

1. Confirm inputs with the user.
2. Query `prospect-count` with the period as its `window`, `compare: { "prior": "previous_period" }` and any filters, for the KPI value and its change from the period before.
3. Analyze the trend: query `prospect-count` over a window from the start of the earliest period to the end of the specified period, grouped by the interval of `stage_date_new`, without compare. Prefer 8 or more data points, including the specified period. Look for patterns, seasonality and significant changes in volume.
4. Explore the factors described in the Output section, each with the grouped queries it names.

## Output

Present the KPI value for the specified period, the trend analysis, and the exploratory analysis described below.

### What has triggered the creation of prospects?

The trigger types of the created prospects: `prospect-count` grouped by `prospect_trigger_type__name`, with compare for the change by trigger type, and in the trend query grouped by the interval and `prospect_trigger_type__name` for the change in mix over time.

### How many prospects have signals in the Engagement stage?

The share of prospects with Engagement signals: `prospect-count` grouped by `has_signals_engagement`, with compare, and in the trend query grouped by the interval and `has_signals_engagement`.

The mix of signal types and channels behind those signals: `prospect-signals` filtered by `gtm_stage_id` ENGAGEMENT and `crm_prospect__stage_date_new` in the period, grouped by `signal__signal_type__name` and by `signal__channel__name`, with a count and `count_distinct` of `prospect_record_id`.

The last signal before each prospect was created: the same query filtered by `stage_engagement_last_touch` true, grouped by signal type, channel and `signal__campaign_name`.

Look for trends or patterns in Engagement signal coverage and in the last Engagement signal over time.

### How long is the Engagement stage before a prospect is created?

The time prospects spend in the Engagement stage before they are created: on `prospects` with `stage_date_new` in the period, the median and average of `stage_engagement_duration` grouped by `has_signals_engagement` and by `prospect_trigger_type__name`, and by the interval of `stage_date_new` for the trend.

## Notes

When filtering by the New Business GTM line, include records whose `gtm_line_id` is UNCLASSIFIED too: without more information, an unclassified prospect or opportunity most likely represents new business.

Not every company has prospects configured, and not every user may view prospect data, so prospect models can return a permissions error or no rows. Say so in the output rather than leaving the section out silently.
