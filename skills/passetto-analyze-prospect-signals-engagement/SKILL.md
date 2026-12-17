---
name: passetto-analyze-prospect-signals-engagement
description: 'Identify engagement-stage signal patterns that precede the creation of prospects, to inform marketing strategy.'
---

# Analyze Prospect Signals (Engagement Stage)

The objective is to find the patterns of engagement that lead to the creation of prospects: the signal types, channels and campaigns commonly seen in the Engagement stage of a prospect's journey, so the marketing team can focus on the most effective engagement tactics.

## User Input

- Time period for the analysis (e.g. last quarter, this year to date, the last 12 months, Q3 2026)
- Prospect trigger type(s) (e.g. web form)
- Prospect GTM line(s) (e.g. New Business)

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

Prospect signals in the Engagement stage happened before the prospect was created. Some signal types, channels and campaigns are likely more common before prospects of certain trigger types: a web form prospect may be preceded by specific website interactions or campaigns.

The `prospect-count` model counts the prospects created in its `window` (by `stage_date_new`), and takes every `prospects` property as a filter or group: `prospect_trigger_type_id`, `gtm_line_id`, and the signal summary `has_signals_engagement`. The `prospects` model has each prospect's `signal_engagement_count` and `stage_engagement_duration` (seconds).

The `prospect-signals` model has one row per signal attributed to a prospect. Filter it by `gtm_stage_id` ENGAGEMENT, and scope it to the prospects analyzed with `crm_prospect__stage_date_new` in the period, `crm_prospect__prospect_trigger_type_id` and `crm_prospect__gtm_line_id`.

The measurement models (the KPI models and `opportunity-signal-influence`) run with the `measure` tool, and take the period as their required `window`, which they apply to their own date property, named in their instructions; do not filter that date in `where`. Write the period as a predefined window where it fits, so the result follows the calendar: `{ "last": 1, "unit": "quarter" }` for last quarter, `{ "period": "year_to_date" }` for this year to date, `{ "last": 12, "unit": "month" }` for the last 12 completed months. Use fixed days (`{ "start": "2026-07-01", "end": "2026-09-30" }`) for a named month, quarter or year. The query models (such as `opportunities`, `prospects` and `signals`) run with the `query` tool and take no window: filter their date property with the IN_WINDOW operator and the same window as its value, e.g. `{ "propertyName": "close_date", "operator": "IN_WINDOW", "value": { "last": 1, "unit": "quarter" } }`, which matches the window's whole days.

## Instructions

1. Confirm inputs with the user.
2. Count the prospects in scope and their Engagement signal coverage: `prospect-count` with the period as its `window`, filtered by trigger type and GTM line, grouped by `prospect_trigger_type__name` and `has_signals_engagement`.
3. Measure the typical Engagement journey on `prospects` with the same filters and `stage_date_new` in the period: the median and average of `signal_engagement_count` and `stage_engagement_duration`, grouped by `prospect_trigger_type__name`.
4. Measure the Engagement signals on `prospect-signals`, scoped as described in Concepts, grouped by `crm_prospect__prospect_trigger_type__name` and each of `signal__signal_type__name`, `signal__channel__name` and `signal__campaign_name`: the count of signals and `count_distinct` of `prospect_record_id` (the prospects each slice reached).
5. Find the signals nearest to creation: the same queries filtered by `stage_engagement_last_touch` true, and the first touches filtered by `is_first_touch` true.
6. Analyze the results for the patterns and trends that precede the creation of prospects, by trigger type.

## Output

A summary of the Engagement signals most commonly associated with the creation of prospects, with the patterns and trends found, and actionable insights for the marketing team.

Present the findings in the conversation, with tables and charts where they help. Do not produce a standalone document unless the user asks for one.

## Notes

When filtering by the New Business GTM line, include records whose `gtm_line_id` is UNCLASSIFIED too: without more information, an unclassified prospect or opportunity most likely represents new business.

Not every company has prospects configured, and not every user may view prospect data, so prospect models can return a permissions error or no rows. Say so in the output rather than leaving the section out silently.
