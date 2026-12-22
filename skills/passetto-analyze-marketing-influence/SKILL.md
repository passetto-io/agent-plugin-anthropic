---
name: passetto-analyze-marketing-influence
description: 'Analyze the influence of marketing on pipeline and revenue performance.'
---

# Analyze Marketing Influence

Use these instructions to analyze the influence of marketing on pipeline and revenue performance for a company in Passetto.

The audience is a marketing leader who needs to understand how marketing activities impact the company's pipeline and revenue performance. The results may be shared with marketing team members, sales leaders, and other leaders in the organization.

## User Input

- Time period for the analysis (e.g. last quarter, this year to date, the last 12 months, Q3 2026)
- GTM line(s) to focus on, if any (e.g. New Business)

## Tools

Use the following tools in the Passetto MCP server to gather data for the analysis:

- measure with modelName opportunity-signal-influence
- query with modelName opportunities
- query with modelName opportunity-signals
- measure with modelName opportunity-marketing-lift

Before gathering data, call list_annotations for the company, filtered to the analysis period (relevant_from LTE its last day and relevant_until GTE its first day), and account for those annotations (process changes, known data issues) when interpreting the results.

When querying:

- Count and sum with `measures` (count, count_distinct, sum, avg, median, min, max) and `groupBy`; never page through rows to count or total them.
- For a trend, group by an interval of the date property (e.g. `{ "propertyName": "record_created_date", "interval": "month" }`) in one query, rather than one query per period.
- Scope the signal attribution models (`opportunity-signals`, `prospect-signals`) with their `opportunity__` and `crm_prospect__` properties, not with an IN list of record ids.
- Read rows only to show examples or single journeys, and pass `format: "csv"` when you need more than a page of them.
- Run independent queries in parallel.
- Durations (properties ending in `_duration` or `_seconds`) are in seconds; convert them to days for the reader.

## Concepts

In Passetto, marketing influence is measured by signals that represent an individual person's interaction with marketing activities and assets. Signals can be measured in two different contexts: raw signals and opportunity signals. Raw signals represent the interaction, and opportunity signals represent a signal that has been associated with an opportunity.

Every signal in a prospect or opportunity journey falls in one of three GTM stages, always presented in this order:

1. Engagement: before a prospect or opportunity was created.
2. Prospecting: during a prospecting cycle, before the opportunity was created.
3. Closing: after the opportunity was created, until it closed.

Filter on `gtm_stage_id` (ENGAGEMENT, PROSPECTING or CLOSING) and group by `gtm_stage__name`.

An opportunity has summary properties that indicate if it has any signals (`has_signals`) and the total number of signals (`signal_full_path_count`). It also has properties for each GTM stage that indicate the presence and number of signals in that stage (`has_signals_<gtm_stage>` and `signal_<gtm_stage>_count`), and the dates of its first and last signals (`first_signal_date` and `last_signal_date`). These properties count every signal attributed to the opportunity to date, including closing-stage signals after it was created. They are not limited to the analysis period.

The `opportunity-marketing-lift` measurement model compares influenced and not influenced opportunities in one query: new opportunities, pipeline, closed and won deals, bookings, win rate, average won deal and days to win, for the opportunities with signals and those without, with each metric's lift (a ratio and a difference) and a flag when either group is too small to read. It takes the analysis period as its required `window` (e.g. `{ "period": "this_year" }` or `{ "last": 4, "unit": "quarter" }`), and every row also carries the figures and lift for the prior days, so no `compare` is needed. It counts the signals before creation for new opportunities and pipeline, and the signals in the whole journey for closed and won ones, as `opportunity-signal-influence` does, so it does not group by `has_signals`.

Because `has_signals` counts signals to date, an opportunity created in an earlier period has had longer to pick up closing-stage signals, so the share of opportunities created in a period that have signals tends to be higher for older periods. To compare how much new pipeline marketing influenced across periods, use the new-opportunity figures of `opportunity-marketing-lift` or `opportunity-signal-influence`, which count only the signals before an opportunity was created. For opportunities closed in a period, the journey ends at close, so both count the same signals.

The `opportunity-signal-influence` model measures, in one query, how each slice of signals influenced the opportunities created or closed in a `window`. Group by the signal properties that slice the signals, such as `signal__channel__name`, `signal__signal_type__name`, `signal__campaign_name`, `signal__form_type__name`, `signal__event_type__name` or `gtm_stage__name`. Each row returns:

- `signal_count`: the slice's signals dated in the window, attributed to an opportunity or not. It is null on rows grouped by `gtm_stage__name` and on every row when a condition names `gtm_stage_id`, because the stage belongs to a signal's attribution, not to the signal. `signal_share` is the slice's share of all the signals counted, null where `signal_count` is.
- `new_opportunity_count` and `new_pipeline_amount`: the opportunities created in the window that the slice's signals influenced before they were created (Engagement or Prospecting stage).
- `closed_opportunity_count`, `won_opportunity_count`, `won_amount` and `win_rate`: the opportunities closed in the window that the slice's signals influenced anywhere in their journey.

The response also returns, once beside the rows, a `baseline` object with the same figures for every opportunity created or closed in the window, influenced or not (`baseline_new_opportunity_count`, `baseline_new_pipeline_amount`, `baseline_closed_opportunity_count`, `baseline_won_opportunity_count`, `baseline_won_amount`, `baseline_win_rate`), and the window's days (`window_start`, `window_end`). Each row also returns its shares of the baseline as decimals (`new_opportunity_share`, `new_pipeline_share`, `won_opportunity_share`, `won_amount_share`), so the share of pipeline and revenue influenced needs no division; the win rate of influenced against all closed opportunities compares a row's `win_rate` with `baseline_win_rate`.

Each opportunity counts once per row. Rows come with subtotals: `grouping_level` is the number of groupBy properties a row is grouped by, and `grouping_level` 0 is the total row, with each opportunity counted once across every slice. Opportunity counts, amounts and shares of the baseline do not add up across the rows of one level, because an opportunity influenced by two channels counts in both; use the level above or the total row for deduplicated figures and shares. Filter on `opportunity__` properties (e.g. `opportunity__gtm_line_id`) to choose the opportunities measured and the baseline, and on signal properties (e.g. `signal__channel_id`, `gtm_stage_id`) to choose the signals. The same `signal__` conditions on `opportunity-created-signal-coverage` and `opportunity-closed-signal-coverage` count the same signals, for the share of the opportunities created or closed that those signals covered. Rows are ordered by `grouping_level` first, so ordering by a measure (e.g. `won_amount` descending) with a `limit` keeps the total row, every row of the first level and the top rows of the next. Many slices have signals in the window but influenced no opportunity, and their rows carry only a `signal_count`: pass `influencedOnly: true` to leave them out, which keeps the total row and its figures unchanged. With `compare`, one query also returns each figure for the prior window (`_prior`, `_change`, and `_change_points` for the win rate and the shares), for the rows and the baseline. `trend` returns each row's figures by period beside the rows, and the baseline's in `baseline.trend`. `closedWindow` measures the closed and won figures over a longer window than the new ones (e.g. year to date when the quarter has few wins), and the baseline names both windows' days. Its instructions in `measurement_metadata` describe the rest.

The `opportunity-signals` model has one row per signal attributed to an opportunity. Use it to follow single opportunities' journeys (filter by `opportunity_record_id`): the order of their signals, their GTM stages, first and last touches, and details such as page URLs and form names. Do not page through it to count opportunities or signals by channel, signal type or another signal property; `opportunity-signal-influence` returns those counts in one query.

The analysis should consider the impact of marketing on both pipeline creation (opportunities created) and revenue (opportunities won). Ultimately we care most about what helps to drive revenue.

The measurement models (the KPI models and `opportunity-signal-influence`) run with the `measure` tool, and take the period as their required `window`, which they apply to their own date property, named in their instructions; do not filter that date in `where`. Write the period as a predefined window where it fits, so the result follows the calendar: `{ "last": 1, "unit": "quarter" }` for last quarter, `{ "period": "year_to_date" }` for this year to date, `{ "last": 12, "unit": "month" }` for the last 12 completed months. Use fixed days (`{ "start": "2026-07-01", "end": "2026-09-30" }`) for a named month, quarter or year. The query models (such as `opportunities`, `prospects` and `signals`) run with the `query` tool and take no window: filter their date property with the IN_WINDOW operator and the same window as its value, e.g. `{ "propertyName": "close_date", "operator": "IN_WINDOW", "value": { "last": 1, "unit": "quarter" } }`, which matches the window's whole days.

## Instructions

1. Confirm inputs with the user.
2. Measure the top-level influence of marketing in the period. Measure with `opportunity-marketing-lift` to compare influenced and not influenced opportunities and how the lift changed from the prior days; report a lift whose `_small_sample` flag is set with the counts beside it, as unstable. Measure with `opportunity-signal-influence` grouped by `gtm_stage__name`, with the same `compare`, for the share of new pipeline and won revenue that signals influenced (`new_pipeline_share` and `won_amount_share`), overall (the total row) and by GTM stage, and how it changed from the prior period. When the period has too few closed opportunities to read a win rate, add a `closedWindow` such as year to date for the closed and won figures, and say which days each figure covers.
3. Break the influence down by slices of signals with `opportunity-signal-influence`: by channel and signal type together (`["signal__channel__name", "signal__signal_type__name"]`), and by campaign, form type or event type where they matter, with `influencedOnly: true` unless the signal counts of slices that influenced nothing matter to the report. Compare each slice's signals, influenced pipeline, won revenue and win rate with the baseline, and, with `compare` in the same query, with the prior period.
4. Drill down into specific opportunities to illustrate the patterns: choose examples from `opportunities` (e.g. large won opportunities, with `first_signal_date` and `last_signal_date`), and read their journeys from `opportunity-signals`. Consider the GTM stages, signal types, channels, event types, form types, page URLs, and any other relevant attributes of the signals.
5. Summarize the findings and provide actionable insights on how marketing influence can be optimized to drive better opportunity outcomes and revenue generation.

## Output

The output should include a section of summarized findings, highlighting any key patterns, insights, and recommendations derived from the analysis. If opportunity-specific examples will illustrate the points, they should be included as well.

Present the findings in the conversation, with tables and charts where they help. Do not produce a standalone document unless the user asks for one.

## Notes

When filtering by the New Business GTM line, include records whose `gtm_line_id` is UNCLASSIFIED too: without more information, an unclassified prospect or opportunity most likely represents new business.
