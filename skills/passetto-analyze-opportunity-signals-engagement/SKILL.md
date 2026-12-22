---
name: passetto-analyze-opportunity-signals-engagement
description: 'Analyze if (and how) pre-opportunity engagement patterns are changing over time.'
---

# Analyze Opportunity Signals (Engagement Stage)

The objective is to understand if (and how) pre-opportunity engagement patterns are changing over time.

## User Input

- Time period for the analysis (e.g. last quarter, this year to date, the last 12 months, Q3 2026)
- GTM line(s) to focus on, if any (e.g. New Business)

## Tools

Use the following tools in the Passetto MCP server to gather data for the analysis:

- measure with modelName opportunity-signal-influence
- query with modelName opportunity-signals
- query with modelName opportunities
- measure with modelName opportunity-pre-creation-engagement

Before gathering data, call list_annotations for the company, filtered to the analysis period (relevant_from LTE its last day and relevant_until GTE its first day), and account for those annotations (process changes, known data issues) when interpreting the results.

When querying:

- Count and sum with `measures` (count, count_distinct, sum, avg, median, min, max) and `groupBy`; never page through rows to count or total them.
- For a trend, group by an interval of the date property (e.g. `{ "propertyName": "record_created_date", "interval": "month" }`) in one query, rather than one query per period.
- Scope the signal attribution models (`opportunity-signals`, `prospect-signals`) with their `opportunity__` and `crm_prospect__` properties, not with an IN list of record ids.
- Read rows only to show examples or single journeys, and pass `format: "csv"` when you need more than a page of them.
- Run independent queries in parallel.
- Durations (properties ending in `_duration` or `_seconds`) are in seconds; convert them to days for the reader.

## Concepts

Every signal in a prospect or opportunity journey falls in one of three GTM stages, always presented in this order:

1. Engagement: before a prospect or opportunity was created.
2. Prospecting: during a prospecting cycle, before the opportunity was created.
3. Closing: after the opportunity was created, until it closed.

Filter on `gtm_stage_id` (ENGAGEMENT, PROSPECTING or CLOSING) and group by `gtm_stage__name`.

The Engagement stage captures the interactions before a prospect or opportunity was created. Changes in engagement signals can be early indicators of shifts in opportunity creation.

The `opportunity-signal-influence` model measures, in one query, how each slice of signals influenced the opportunities created or closed in a `window`. Group by the signal properties that slice the signals, such as `signal__channel__name`, `signal__signal_type__name`, `signal__campaign_name`, `signal__form_type__name`, `signal__event_type__name` or `gtm_stage__name`. Each row returns:

- `signal_count`: the slice's signals dated in the window, attributed to an opportunity or not. It is null on rows grouped by `gtm_stage__name` and on every row when a condition names `gtm_stage_id`, because the stage belongs to a signal's attribution, not to the signal. `signal_share` is the slice's share of all the signals counted, null where `signal_count` is.
- `new_opportunity_count` and `new_pipeline_amount`: the opportunities created in the window that the slice's signals influenced before they were created (Engagement or Prospecting stage).
- `closed_opportunity_count`, `won_opportunity_count`, `won_amount` and `win_rate`: the opportunities closed in the window that the slice's signals influenced anywhere in their journey.

The response also returns, once beside the rows, a `baseline` object with the same figures for every opportunity created or closed in the window, influenced or not (`baseline_new_opportunity_count`, `baseline_new_pipeline_amount`, `baseline_closed_opportunity_count`, `baseline_won_opportunity_count`, `baseline_won_amount`, `baseline_win_rate`), and the window's days (`window_start`, `window_end`). Each row also returns its shares of the baseline as decimals (`new_opportunity_share`, `new_pipeline_share`, `won_opportunity_share`, `won_amount_share`), so the share of pipeline and revenue influenced needs no division; the win rate of influenced against all closed opportunities compares a row's `win_rate` with `baseline_win_rate`.

Each opportunity counts once per row. Rows come with subtotals: `grouping_level` is the number of groupBy properties a row is grouped by, and `grouping_level` 0 is the total row, with each opportunity counted once across every slice. Opportunity counts, amounts and shares of the baseline do not add up across the rows of one level, because an opportunity influenced by two channels counts in both; use the level above or the total row for deduplicated figures and shares. Filter on `opportunity__` properties (e.g. `opportunity__gtm_line_id`) to choose the opportunities measured and the baseline, and on signal properties (e.g. `signal__channel_id`, `gtm_stage_id`) to choose the signals. The same `signal__` conditions on `opportunity-created-signal-coverage` and `opportunity-closed-signal-coverage` count the same signals, for the share of the opportunities created or closed that those signals covered. Rows are ordered by `grouping_level` first, so ordering by a measure (e.g. `won_amount` descending) with a `limit` keeps the total row, every row of the first level and the top rows of the next. Many slices have signals in the window but influenced no opportunity, and their rows carry only a `signal_count`: pass `influencedOnly: true` to leave them out, which keeps the total row and its figures unchanged. With `compare`, one query also returns each figure for the prior window (`_prior`, `_change`, and `_change_points` for the win rate and the shares), for the rows and the baseline. `trend` returns each row's figures by period beside the rows, and the baseline's in `baseline.trend`. `closedWindow` measures the closed and won figures over a longer window than the new ones (e.g. year to date when the quarter has few wins), and the baseline names both windows' days. Its instructions in `measurement_metadata` describe the rest.

The `opportunity-signals` model has one row per signal attributed to an opportunity, and gives each a linear share of the opportunity: `attribution_linear_full` is its share of the opportunity count (the shares of one opportunity's signals add up to 1) and `amount_linear_full_converted` its share of the amount, in the company's currency. Sum them, grouped by a signal property, for the credit each slice of signals earned. `opportunity__amount_converted` is the whole opportunity's amount repeated on each of its rows, so never sum it over signal rows: that counts an opportunity once per signal. Scope the rows with the `opportunity__` properties (`opportunity__record_created_date`, `opportunity__close_date`, `opportunity__is_closed`, `opportunity__is_won`, `opportunity__gtm_line_id`), not with an IN list of `opportunity_record_id` values.

The two measures answer different questions: influence counts each opportunity a slice of signals touched, once, with its whole amount; linear attribution splits each opportunity between all of its signals. Use influence for how much pipeline and revenue a slice reached, and linear attribution for its share of the credit.

The measurement models (the KPI models and `opportunity-signal-influence`) run with the `measure` tool, and take the period as their required `window`, which they apply to their own date property, named in their instructions; do not filter that date in `where`. Write the period as a predefined window where it fits, so the result follows the calendar: `{ "last": 1, "unit": "quarter" }` for last quarter, `{ "period": "year_to_date" }` for this year to date, `{ "last": 12, "unit": "month" }` for the last 12 completed months. Use fixed days (`{ "start": "2026-07-01", "end": "2026-09-30" }`) for a named month, quarter or year. The query models (such as `opportunities`, `prospects` and `signals`) run with the `query` tool and take no window: filter their date property with the IN_WINDOW operator and the same window as its value, e.g. `{ "propertyName": "close_date", "operator": "IN_WINDOW", "value": { "last": 1, "unit": "quarter" } }`, which matches the window's whole days.

## Instructions

1. Confirm the time period and GTM line(s) with the user.
2. Measure the influence of Engagement signals on new pipeline with `opportunity-signal-influence`, the period as its `window`, filtered by `gtm_stage_id` ENGAGEMENT (and `opportunity__gtm_line_id` if GTM lines were given): `new_opportunity_count` and `new_pipeline_amount` against the baseline are the opportunities created in the period that had an Engagement signal. Measure linear attribution with `opportunity-signals` filtered by `gtm_stage_id` ENGAGEMENT and `opportunity__record_created_date` in the period: the sums of `attribution_linear_full` and `amount_linear_full_converted` are the share of the new pipeline credited to Engagement signals, and `count_distinct` of `opportunity_record_id` the opportunities with one. Measure how long and how deeply people engaged before the opportunities were created with `opportunity-pre-creation-engagement`, the period as its `window` and `compare` `previous_period` (filtered by `gtm_line_id` if GTM lines were given): the share with signals before creation, the median and average days from the first touch to the opportunity and through the Engagement stage (`first_touch_to_prospect`) and the Prospecting stage (`prospect_to_opportunity`), the signals before creation, and the calendar-day buckets. The Engagement stage often ends at the first form fill, so report `first_touch_to_opportunity` as the time to the opportunity, and lead with the medians when the averages rest on few opportunities or differ widely from them.
3. Break both measures down by signal type, channel and campaign: `opportunity-signal-influence` grouped by `["signal__channel__name", "signal__signal_type__name"]` and by `signal__campaign_name` (ordered by `won_amount` or `new_pipeline_amount` descending, with a limit, and `influencedOnly: true`), and `opportunity-signals` with the sums grouped by the same properties.
4. Run the same queries for the prior period (the period of the same length just before it) and compare: which signal types, channels and campaigns gained or lost influence and attributed credit by a meaningful amount.
5. Weigh efficiency: a slice's attributed signals (a `count` measure in the `opportunity-signals` queries) against the pipeline and revenue it influenced and was attributed.

## Output

Tables and charts of the contribution of signal types, channels and campaigns to pipeline and revenue, for the period and the prior period, highlighting the top performers, the underperformers and the largest changes.

Present the findings in the conversation, with tables and charts where they help. Do not produce a standalone document unless the user asks for one.

## Notes

When filtering by the New Business GTM line, include records whose `gtm_line_id` is UNCLASSIFIED too: without more information, an unclassified prospect or opportunity most likely represents new business.
