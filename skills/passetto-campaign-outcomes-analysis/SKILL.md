---
name: passetto-campaign-outcomes-analysis
description: 'Analyze the impact of a specific marketing campaign, in terms of signal volume, prospect influence, and opportunity influence.'
---

# Campaign Outcomes Analysis

The objective is to understand the impact of a specific marketing campaign: how it drove engagement, measured by its signals, and how those signals influenced prospects and opportunities, compared with the other campaigns over the same period.

## User Input

- Time period for the analysis (e.g. last quarter, this year to date, the last 12 months, Q3 2026)
- The campaign to analyze (its `campaign_name`)

## Tools

Use the following tools in the Passetto MCP server to gather data for the analysis:

- measure with modelName signal-count
- query with modelName signals
- query with modelName prospect-signals
- measure with modelName opportunity-signal-influence

Before gathering data, call list_annotations for the company, filtered to the analysis period (relevant_from LTE its last day and relevant_until GTE its first day), and account for those annotations (process changes, known data issues) when interpreting the results.

When querying:

- Count and sum with `measures` (count, count_distinct, sum, avg, median, min, max) and `groupBy`; never page through rows to count or total them.
- For a trend, group by an interval of the date property (e.g. `{ "propertyName": "record_created_date", "interval": "month" }`) in one query, rather than one query per period.
- Scope the signal attribution models (`opportunity-signals`, `prospect-signals`) with their `opportunity__` and `crm_prospect__` properties, not with an IN list of record ids.
- Read rows only to show examples or single journeys, and pass `format: "csv"` when you need more than a page of them.
- Run independent queries in parallel.
- Durations (properties ending in `_duration` or `_seconds`) are in seconds; convert them to days for the reader.

## Concepts

A signal is one interaction a person had with the company: a page view, a form submission, an event registration or attendance, an email click, and so on. Attribution connects a signal to the prospects and opportunities whose journeys it is part of.

Each signal has a signal type, and may have a channel and a campaign:

- Every signal has a signal type.
- A signal without a channel has the channel "UNCLASSIFIED". Many unclassified signals usually mean incomplete tracking data, which is an opportunity to improve marketing execution or tracking.
- A signal without a campaign has an empty campaign name. Some signal types and channels are expected to have no campaign, since not every interaction comes from a campaign.

On `signals` these are `signal_type_id` / `signal_type__name`, `channel_id` / `channel__name` and `campaign_name`; on `prospect-signals`, `opportunity-signals` and `opportunity-signal-influence` the same properties carry the `signal__` prefix (e.g. `signal__channel__name`). Signal type ids are opaque, so group by both the id and the name, and filter on the id found that way.

Every signal in a prospect or opportunity journey falls in one of three GTM stages, always presented in this order:

1. Engagement: before a prospect or opportunity was created.
2. Prospecting: during a prospecting cycle, before the opportunity was created.
3. Closing: after the opportunity was created, until it closed.

Filter on `gtm_stage_id` (ENGAGEMENT, PROSPECTING or CLOSING) and group by `gtm_stage__name`.

The `opportunity-signal-influence` model measures, in one query, how each slice of signals influenced the opportunities created or closed in a `window`. Group by the signal properties that slice the signals, such as `signal__channel__name`, `signal__signal_type__name`, `signal__campaign_name`, `signal__form_type__name`, `signal__event_type__name` or `gtm_stage__name`. Each row returns:

- `signal_count`: the slice's signals dated in the window, attributed to an opportunity or not. It is null on rows grouped by `gtm_stage__name` and on every row when a condition names `gtm_stage_id`, because the stage belongs to a signal's attribution, not to the signal. `signal_share` is the slice's share of all the signals counted, null where `signal_count` is.
- `new_opportunity_count` and `new_pipeline_amount`: the opportunities created in the window that the slice's signals influenced before they were created (Engagement or Prospecting stage).
- `closed_opportunity_count`, `won_opportunity_count`, `won_amount` and `win_rate`: the opportunities closed in the window that the slice's signals influenced anywhere in their journey.

The response also returns, once beside the rows, a `baseline` object with the same figures for every opportunity created or closed in the window, influenced or not (`baseline_new_opportunity_count`, `baseline_new_pipeline_amount`, `baseline_closed_opportunity_count`, `baseline_won_opportunity_count`, `baseline_won_amount`, `baseline_win_rate`), and the window's days (`window_start`, `window_end`). Each row also returns its shares of the baseline as decimals (`new_opportunity_share`, `new_pipeline_share`, `won_opportunity_share`, `won_amount_share`), so the share of pipeline and revenue influenced needs no division; the win rate of influenced against all closed opportunities compares a row's `win_rate` with `baseline_win_rate`.

Each opportunity counts once per row. Rows come with subtotals: `grouping_level` is the number of groupBy properties a row is grouped by, and `grouping_level` 0 is the total row, with each opportunity counted once across every slice. Opportunity counts, amounts and shares of the baseline do not add up across the rows of one level, because an opportunity influenced by two channels counts in both; use the level above or the total row for deduplicated figures and shares. Filter on `opportunity__` properties (e.g. `opportunity__gtm_line_id`) to choose the opportunities measured and the baseline, and on signal properties (e.g. `signal__channel_id`, `gtm_stage_id`) to choose the signals. The same `signal__` conditions on `opportunity-created-signal-coverage` and `opportunity-closed-signal-coverage` count the same signals, for the share of the opportunities created or closed that those signals covered. Rows are ordered by `grouping_level` first, so ordering by a measure (e.g. `won_amount` descending) with a `limit` keeps the total row, every row of the first level and the top rows of the next. Many slices have signals in the window but influenced no opportunity, and their rows carry only a `signal_count`: pass `influencedOnly: true` to leave them out, which keeps the total row and its figures unchanged. With `compare`, one query also returns each figure for the prior window (`_prior`, `_change`, and `_change_points` for the win rate and the shares), for the rows and the baseline. `trend` returns each row's figures by period beside the rows, and the baseline's in `baseline.trend`. `closedWindow` measures the closed and won figures over a longer window than the new ones (e.g. year to date when the quarter has few wins), and the baseline names both windows' days. Its instructions in `measurement_metadata` describe the rest.

The measurement models (the KPI models and `opportunity-signal-influence`) run with the `measure` tool, and take the period as their required `window`, which they apply to their own date property, named in their instructions; do not filter that date in `where`. Write the period as a predefined window where it fits, so the result follows the calendar: `{ "last": 1, "unit": "quarter" }` for last quarter, `{ "period": "year_to_date" }` for this year to date, `{ "last": 12, "unit": "month" }` for the last 12 completed months. Use fixed days (`{ "start": "2026-07-01", "end": "2026-09-30" }`) for a named month, quarter or year. The query models (such as `opportunities`, `prospects` and `signals`) run with the `query` tool and take no window: filter their date property with the IN_WINDOW operator and the same window as its value, e.g. `{ "propertyName": "close_date", "operator": "IN_WINDOW", "value": { "last": 1, "unit": "quarter" } }`, which matches the window's whole days.

## Instructions

1. Confirm the campaign and the time period with the user.
2. Measure the campaign's signal volume with `signal-count`, the period as its `window`, filtered by `campaign_name`, with `compare` against the previous period and a `trend` by month (or by day, for a period of a month or less): the signals (`signal_count`) and the distinct people behind them (`person_count`), and how each changed.
3. Break the signals down by signal type (group by `signal_type_id` and `signal_type__name`), in total and by month.
   - For page view signals, the top pages: group by `visit_page_url`, ordered by count descending, with a limit.
   - For form submission signals, the top forms and the pages they are on: group by `form_name` and `visit_page_url` in the same way.
4. Break the signals down by channel (group by `channel_id` and `channel__name`), in total and by month. If many have no channel (UNCLASSIFIED), look at their `utm_source`, `utm_medium` and `referrer_url` to suggest why, and how tracking could be improved.
5. Measure the prospects the signals influenced, on `prospect-signals` filtered by `signal__campaign_name` and `signal__signal_date` in the period: the count of influenced prospects (`count_distinct` of `prospect_record_id`), the signals by GTM stage (influence before the prospecting cycle, Engagement, or during it, Prospecting), and the signals that were a prospect's first touch (`is_first_touch`).
6. Measure the opportunities the signals influenced and compare the campaign with the others in one query: `opportunity-signal-influence` with the period as its `window`, grouped by `signal__campaign_name`, with `format: "csv"` when there are many campaigns. Report the campaign's row (its signals, influenced new opportunities and pipeline, closed and won opportunities, won revenue and win rate) against the baseline, and rank it among the other campaigns by signals, influenced pipeline and won revenue. Group by `signal__campaign_name` and `gtm_stage__name` to see whether its influence comes before the closing cycle (Engagement, Prospecting) or during it (Closing), and filter `is_first_touch` to true for the opportunities it first touched.
7. Compare the campaign's influenced prospects with the other campaigns' in one `prospect-signals` query grouped by `signal__campaign_name`, with the same period.

## Output

A summary of the campaign's performance across signal volume, prospect influence and opportunity influence, and how it compares with the other campaigns on the same measures over the same period.

Present the findings in the conversation, with tables and charts where they help. Do not produce a standalone document unless the user asks for one.

## Notes

Not every company has prospects configured, and not every user may view prospect data, so prospect models can return a permissions error or no rows. Say so in the output rather than leaving the section out silently.
