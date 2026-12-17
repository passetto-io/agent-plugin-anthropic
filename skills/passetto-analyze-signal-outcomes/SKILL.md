---
name: passetto-analyze-signal-outcomes
description: 'Measure the outcomes of raw signals, in terms of how they end up attributed to pipeline and revenue.'
---

# Analyze Signal Outcomes

The objective is to analyze how raw signals end up attributed to pipeline and revenue. Some signals become part of one or more opportunity journeys, and others do not. We want to understand which signals contribute to pipeline and revenue and which do not.

## User Input

- Time period for the analysis (e.g. last quarter, this year to date, the last 12 months, Q3 2026); a long period such as the last 24 months suits this analysis
- GTM line(s) to focus on, if any (e.g. New Business)
- Signal types, channels or campaigns to focus on, if any

## Tools

Use the following tools in the Passetto MCP server to gather data for the analysis:

- query with modelName signals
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

A signal is one interaction a person had with the company: a page view, a form submission, an event registration or attendance, an email click, and so on. Attribution connects a signal to the prospects and opportunities whose journeys it is part of.

Each signal has a signal type, and may have a channel and a campaign:

- Every signal has a signal type.
- A signal without a channel has the channel "UNCLASSIFIED". Many unclassified signals usually mean incomplete tracking data, which is an opportunity to improve marketing execution or tracking.
- A signal without a campaign has an empty campaign name. Some signal types and channels are expected to have no campaign, since not every interaction comes from a campaign.

On `signals` these are `signal_type_id` / `signal_type__name`, `channel_id` / `channel__name` and `campaign_name`; on `prospect-signals`, `opportunity-signals` and `opportunity-signal-influence` the same properties carry the `signal__` prefix (e.g. `signal__channel__name`). Signal type ids are opaque, so group by both the id and the name, and filter on the id found that way.

Common groupings of channel ids:

- Organic: ORGANIC_SEARCH, ORGANIC_SOCIAL, DIRECT, WEB_REFERRAL, GENERATIVE_AI.
- Paid: PAID_SEARCH, PAID_SOCIAL, PAID_EMAIL, PAID_VIDEO, PAID_PRINT, PAID_OTHER, DISPLAY, CONNECTED_TV_ADVERTISING, OUT_OF_HOME_ADVERTISING, TELEVISION_ADVERTISING.

Every signal in a prospect or opportunity journey falls in one of three GTM stages, always presented in this order:

1. Engagement: before a prospect or opportunity was created.
2. Prospecting: during a prospecting cycle, before the opportunity was created.
3. Closing: after the opportunity was created, until it closed.

Filter on `gtm_stage_id` (ENGAGEMENT, PROSPECTING or CLOSING) and group by `gtm_stage__name`.

The `opportunity-signals` model has one row per signal attributed to an opportunity, and gives each a linear share of the opportunity: `attribution_linear_full` is its share of the opportunity count (the shares of one opportunity's signals add up to 1) and `amount_linear_full_converted` its share of the amount, in the company's currency. Sum them, grouped by a signal property, for the credit each slice of signals earned. `opportunity__amount_converted` is the whole opportunity's amount repeated on each of its rows, so never sum it over signal rows: that counts an opportunity once per signal. Scope the rows with the `opportunity__` properties (`opportunity__record_created_date`, `opportunity__close_date`, `opportunity__is_closed`, `opportunity__is_won`, `opportunity__gtm_line_id`), not with an IN list of `opportunity_record_id` values.

This analysis follows a cohort of signals: the signals dated in the period, and the opportunities they ended up attributed to, whenever those were created or closed. A raw signal on the `signals` model can be attributed to no opportunity, one or several; its attributions are its rows on `opportunity-signals`, where `signal__signal_date` is the signal's date.

Signals count toward outcomes as the `opportunity-signal-influence` model counts them: a signal in the Engagement or Prospecting stage counts toward the pipeline of the opportunity created after it, and a signal in any stage counts toward the revenue of an opportunity won.

Signals near the end of the period have had less time to join a journey, so their conversion looks lower than it will be. Say so when the period is recent.

## Instructions

1. Confirm inputs with the user.
2. Count the raw signals on `signals` with `signal_date` in the period, grouped by `channel_id` and `channel__name` (and by signal type or campaign if those are the focus).
3. Measure their pipeline outcomes on `opportunity-signals`, filtered by `signal__signal_date` in the period, `gtm_stage_id` ENGAGEMENT or PROSPECTING, and `opportunity__gtm_line_id` if GTM lines were given, grouped by `signal__channel_id` and `signal__channel__name`: `count_distinct` of `signal_id` (the signals that reached an opportunity's pipeline), `count_distinct` of `opportunity_record_id` (the opportunities they reached), and the sums of `attribution_linear_full` and `amount_linear_full_converted` (the pipeline credited to them).
4. Measure their revenue outcomes with the same query in every GTM stage (no `gtm_stage_id` condition), filtered by `opportunity__is_won` true: the signals that reached a won opportunity, the won opportunities, and the revenue credited to them.
5. Compute each channel's conversion: the share of its raw signals that reached pipeline and revenue, and the pipeline and revenue credited per 1,000 signals. Compare the Organic and Paid groups.
6. For context on the opportunities themselves, `opportunity-signal-influence` with the period as its `window` and grouped by `signal__channel__name` gives the opportunities created and won in the period that each channel influenced, against the baseline.

## Output

A table of the channels (and any focus signal types or campaigns) with their raw signals, the share that reached pipeline and revenue, the opportunities reached and the pipeline and revenue credited, highlighting the most and least efficient. Summarize what distinguishes the signals that convert from those that do not.

Present the findings in the conversation, with tables and charts where they help. Do not produce a standalone document unless the user asks for one.

## Notes

When filtering by the New Business GTM line, include records whose `gtm_line_id` is UNCLASSIFIED too: without more information, an unclassified prospect or opportunity most likely represents new business.
