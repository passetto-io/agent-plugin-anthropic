---
name: passetto-opportunity-journey-signal-mix
description: 'Analyze the mix of signal types and channels within each GTM stage of the opportunity journey.'
---

# Opportunity Journey Signal Mix

The objective is to understand how different signal types and channels contribute to the opportunity journey. Each signal in an opportunity journey falls in one of three GTM stages: Engagement, Prospecting, Closing. We want to know which signal types, channels and campaigns are most common at each stage.

## User Input

- Time period for the analysis (e.g. last quarter, this year to date, the last 12 months, Q3 2026)
- GTM line(s) to focus on, if any (e.g. New Business)
- Opportunity outcome (Closed Won, Closed Lost or all closed)

## Tools

Use the following tools in the Passetto MCP server to gather data for the analysis:

- read_setting with name attribution_path
- query with modelName opportunities
- measure with modelName opportunity-journey-stage-mix
- query with modelName opportunity-signals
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

A signal is attributed to an opportunity through the contacts associated with the opportunity. Depending on the company's `attribution_path` setting, those are the contacts associated with the opportunity directly, or the contacts of the opportunity's account.

Every signal in a prospect or opportunity journey falls in one of three GTM stages, always presented in this order:

1. Engagement: before a prospect or opportunity was created.
2. Prospecting: during a prospecting cycle, before the opportunity was created.
3. Closing: after the opportunity was created, until it closed.

Filter on `gtm_stage_id` (ENGAGEMENT, PROSPECTING or CLOSING) and group by `gtm_stage__name`.

A signal is one interaction a person had with the company: a page view, a form submission, an event registration or attendance, an email click, and so on. Attribution connects a signal to the prospects and opportunities whose journeys it is part of.

Each signal has a signal type, and may have a channel and a campaign:

- Every signal has a signal type.
- A signal without a channel has the channel "UNCLASSIFIED". Many unclassified signals usually mean incomplete tracking data, which is an opportunity to improve marketing execution or tracking.
- A signal without a campaign has an empty campaign name. Some signal types and channels are expected to have no campaign, since not every interaction comes from a campaign.

On `signals` these are `signal_type_id` / `signal_type__name`, `channel_id` / `channel__name` and `campaign_name`; on `prospect-signals`, `opportunity-signals` and `opportunity-signal-influence` the same properties carry the `signal__` prefix (e.g. `signal__channel__name`). Signal type ids are opaque, so group by both the id and the name, and filter on the id found that way.

The `opportunity-journey-stage-mix` measurement model measures the stage mix of completed journeys in one call: for the opportunities closed in a `window` (by close date), each stage's share of their signals (`<stage>_signal_share`) and the share of the opportunities with a signal in each stage (`<stage>_signal_coverage_rate`), with `compare` and `trend`. Group it by `is_won` to split won from lost, and by `signal__signal_type__name` or `signal__channel__name` to split each stage's signals by type or channel. It measures closed opportunities only, since an open opportunity's Closing stage is still running, and keeps Prospecting apart from Engagement. Its `bulk_lost_` columns count the lost opportunities closed in bulk clean-ups, whose journeys are cut off, and their signals.

The `opportunity-signals` model has one row per signal attributed to an opportunity. Measure the mix with aggregate queries on it, scoped to the opportunities analyzed with the `opportunity__` properties: `opportunity__close_date` in the period, `opportunity__is_closed` true, `opportunity__is_won` for the outcome, and `opportunity__gtm_line_id`. Its milestone flags mark the signals at specific points of each journey: `is_first_touch`, `stage_engagement_last_touch` and `stage_prospecting_last_touch`.

The `opportunities` model summarizes each opportunity's signals on the record (`has_signals`, `signal_full_path_count`, `signal_engagement_count`, `signal_prospecting_count`, `signal_closing_count`), so there is no need to read signal rows to count them per opportunity.

The `opportunity-signal-influence` model measures, in one query, how each slice of signals influenced the opportunities created or closed in a `window`. Group by the signal properties that slice the signals, such as `signal__channel__name`, `signal__signal_type__name`, `signal__campaign_name`, `signal__form_type__name`, `signal__event_type__name` or `gtm_stage__name`. Each row returns:

- `signal_count`: the slice's signals dated in the window, attributed to an opportunity or not. It is null on rows grouped by `gtm_stage__name` and on every row when a condition names `gtm_stage_id`, because the stage belongs to a signal's attribution, not to the signal. `signal_share` is the slice's share of all the signals counted, null where `signal_count` is.
- `new_opportunity_count` and `new_pipeline_amount`: the opportunities created in the window that the slice's signals influenced before they were created (Engagement or Prospecting stage).
- `closed_opportunity_count`, `won_opportunity_count`, `won_amount` and `win_rate`: the opportunities closed in the window that the slice's signals influenced anywhere in their journey.

The response also returns, once beside the rows, a `baseline` object with the same figures for every opportunity created or closed in the window, influenced or not (`baseline_new_opportunity_count`, `baseline_new_pipeline_amount`, `baseline_closed_opportunity_count`, `baseline_won_opportunity_count`, `baseline_won_amount`, `baseline_win_rate`), and the window's days (`window_start`, `window_end`). Each row also returns its shares of the baseline as decimals (`new_opportunity_share`, `new_pipeline_share`, `won_opportunity_share`, `won_amount_share`), so the share of pipeline and revenue influenced needs no division; the win rate of influenced against all closed opportunities compares a row's `win_rate` with `baseline_win_rate`.

Each opportunity counts once per row. Rows come with subtotals: `grouping_level` is the number of groupBy properties a row is grouped by, and `grouping_level` 0 is the total row, with each opportunity counted once across every slice. Opportunity counts, amounts and shares of the baseline do not add up across the rows of one level, because an opportunity influenced by two channels counts in both; use the level above or the total row for deduplicated figures and shares. Filter on `opportunity__` properties (e.g. `opportunity__gtm_line_id`) to choose the opportunities measured and the baseline, and on signal properties (e.g. `signal__channel_id`, `gtm_stage_id`) to choose the signals. The same `signal__` conditions on `opportunity-created-signal-coverage` and `opportunity-closed-signal-coverage` count the same signals, for the share of the opportunities created or closed that those signals covered. Rows are ordered by `grouping_level` first, so ordering by a measure (e.g. `won_amount` descending) with a `limit` keeps the total row, every row of the first level and the top rows of the next. Many slices have signals in the window but influenced no opportunity, and their rows carry only a `signal_count`: pass `influencedOnly: true` to leave them out, which keeps the total row and its figures unchanged. With `compare`, one query also returns each figure for the prior window (`_prior`, `_change`, and `_change_points` for the win rate and the shares), for the rows and the baseline. `trend` returns each row's figures by period beside the rows, and the baseline's in `baseline.trend`. `closedWindow` measures the closed and won figures over a longer window than the new ones (e.g. year to date when the quarter has few wins), and the baseline names both windows' days. Its instructions in `measurement_metadata` describe the rest.

## Instructions

1. Confirm inputs with the user.
2. Read the company's attribution path: read_setting with the name attribution_path.
3. Measure the summary metrics on `opportunities`, filtered by `close_date` in the period, `is_closed` true, the outcome (`is_won`) and the GTM line(s): the count of opportunities and the share with `has_signals` (grouped by `has_signals`), and the average and median of `signal_full_path_count` and of each stage's count (`signal_engagement_count`, `signal_prospecting_count`, `signal_closing_count`).
4. Measure the stage mix with `opportunity-journey-stage-mix`, with the period as its `window` and the GTM line(s) and outcome (`is_won`) as conditions, or grouped by `is_won` for all closed: the signal shares and the stage coverage rates. Then the same model grouped by `signal__signal_type__name` and by `signal__channel__name`, for the signal types and channels by stage: each group's `<stage>_signal_count` and `with_<stage>_signals_count`. When `small_sample` or `signal_small_sample` is true, say so and offer a longer window. When `bulk_lost_count` is not 0 for lost opportunities, give the mix without them as well (see the model's instructions).
5. For the campaigns by stage, `opportunity-signals` with the same opportunities selected by the `opportunity__` properties (`opportunity__close_date` with `IN_WINDOW`, `opportunity__is_closed` true, `opportunity__is_won`, `opportunity__gtm_line_id`): the count of signals grouped by `gtm_stage__name` and `signal__campaign_name`, with `count_distinct` of `opportunity_record_id` for the opportunities each campaign reached.
6. For page views, forms and events, the top values in each stage: the same query filtered by the type's `signal__signal_type_id` (the type names are not filterable) and grouped by `gtm_stage__name` and `signal__visit_page_url`, `signal__form_name` or `signal__event_name`, ordered by count descending with a limit.
7. For the milestones, the same breakdowns filtered by `is_first_touch`, `stage_engagement_last_touch` or `stage_prospecting_last_touch` true, grouped by `signal__signal_type__name` and by `signal__campaign_name`.
8. For the most influential channel and campaign, `opportunity-signal-influence` with the period as its `window`, filtered by `opportunity__gtm_line_id` only (the window sets the close date and outcome), grouped by `signal__channel__name` and by `signal__campaign_name`: `closed_opportunity_count` (or `won_opportunity_count`, for won opportunities) counts each opportunity once per slice.
9. For the success paths, pick a few won opportunities (e.g. the largest, from `opportunities`) and read their journeys from `opportunity-signals` filtered by their `opportunity_record_id`.

Never include open opportunities (`is_closed` false): their Closing stage is still in progress.

## Output

Use these guidelines to present the findings.

### Summary Metrics

Calculate and display the following top-level metrics for the opportunities analyzed:

- Opportunities: count of opportunities analyzed.
- Signals per opportunity: average and median count of signals per opportunity.
- Signal mix by GTM stage: percent of signals in the Engagement, Prospecting and Closing stages, from `opportunity-journey-stage-mix`, with the percent of opportunities with a signal in each stage.
- Opportunities with a signal: percent of opportunities with signals.
- Most influential channel: the channel that influenced the most opportunities, ignoring "Unclassified".
- Most influential campaign: the campaign that influenced the most opportunities, ignoring empty values.

### Signal Types by GTM Stage

Visualize the distribution of signal types across the GTM stages. Generate a table with counts and percentages that shows the relative importance of each signal type within each stage, with a row for each signal type and a column for each GTM stage. In the far-right column of each row, use a stacked bar to show the proportions across stages.

For page view signals, show the top pages in each GTM stage. For form submission signals, the top forms in each GTM stage. For event signals, the top events in each GTM stage.

### Channels by GTM Stage

Visualize the distribution of channels across the GTM stages, in a table like the signal types table: counts and percentages, a row for each channel, a column for each GTM stage, and a stacked bar in the far-right column.

### Campaigns by GTM Stage

Show the top campaigns (up to 10) driving the signals in each GTM stage. For each, give the count of signals, the percentage of all signals analyzed, and its top signal type and top channel.

### Milestone Signals

Show the mix of signal types and campaigns among the signals that mark these journey milestones:

- First Touch.
- Engagement Stage Last Touch.
- Prospecting Stage Last Touch.

### Success Path Patterns

Summarize some of the top-performing opportunity journeys, highlighting the key signals, channels and campaigns that contributed to their success. Look for recurring patterns and common sequences across successful opportunities, including within each GTM stage.

Present the findings in the conversation, with tables and charts where they help. Do not produce a standalone document unless the user asks for one.

## Notes

When filtering by the New Business GTM line, include records whose `gtm_line_id` is UNCLASSIFIED too: without more information, an unclassified prospect or opportunity most likely represents new business.
