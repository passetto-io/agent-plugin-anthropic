---
name: passetto-crm-configuration-summary
description: 'Summarize CRM configuration and a sample of the relevant data.'
---

# CRM Configuration Summary

Use these instructions to summarize the CRM configuration for a company in Passetto.

The audience is a marketing leader who is interested in understanding how their account in Passetto is configured and how the data is structured. The summary should be concise, clear, and focused on the most relevant information for a marketing leader and their team of marketers and operations professionals. The summary should be written in a way that is easy to understand for someone who may not be familiar with the technical details of the Passetto platform.

## User Input

- Time period for the analysis (e.g. last quarter, this year to date, the last 12 months, Q3 2026)
- GTM line(s) to focus on, if any (e.g. New Business)

## Tools

Use the following tools in the Passetto MCP server to gather data for the analysis:

- read_setting
- list_segment_settings
- read_segment_setting
- measure with modelName opportunity-pipeline-created-count
- measure with modelName opportunity-contact-coverage
- query with modelName opportunities
- query with modelName opportunity-signals
- query with modelName signals
- model_metadata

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

The measurement models (the KPI models and `opportunity-signal-influence`) run with the `measure` tool, and take the period as their required `window`, which they apply to their own date property, named in their instructions; do not filter that date in `where`. Write the period as a predefined window where it fits, so the result follows the calendar: `{ "last": 1, "unit": "quarter" }` for last quarter, `{ "period": "year_to_date" }` for this year to date, `{ "last": 12, "unit": "month" }` for the last 12 completed months. Use fixed days (`{ "start": "2026-07-01", "end": "2026-09-30" }`) for a named month, quarter or year. The query models (such as `opportunities`, `prospects` and `signals`) run with the `query` tool and take no window: filter their date property with the IN_WINDOW operator and the same window as its value, e.g. `{ "propertyName": "close_date", "operator": "IN_WINDOW", "value": { "last": 1, "unit": "quarter" } }`, which matches the window's whole days.

The opportunity KPI models (e.g. `opportunity-pipeline-created-count`, run with the `measure` tool) take every `opportunities` property as a filter or group, including the record summaries `has_signals`, `has_activities` and the account segments (`account__market_segment`, `account__geographic_segment`, `account__industry_segment`), so each coverage figure below is one grouped query.

## Instructions

1. Confirm the inputs with the user.
2. Gather the necessary data using the tools provided by the Passetto MCP server. The most important tools are listed in the Tools section below. You may use other Passetto tools as needed.
3. Summarize the CRM configuration and the sample of core data for the company, focusing on the most relevant information for a marketing leader and their team.

## Output

Produce a concise summary of the current configuration and data, constructing a document that can be shared with team members. If branding guidelines are available, use them.

Do not include any interpretations or recommendations, just summarize the configuration and data. The summary should include the sections detailed below.

### Company Settings

Summarize the company-level settings, covering which CRM is connected, the reporting currency, the attribution path, the CRM opportunity properties mapped to Passetto properties, and which calculations are enabled. Call read_setting without a name to list the settings, then with each relevant name (such as crm_connector, currency, attribution_path and opportunity_properties) for its value. Do not include any settings related to prospecting.

If a property mapping setting is not mapped, no need to mention it.

### Opportunity GTM Line

Summarize the rules that are used to classify opportunities by GTM line, from read_setting with the name opportunity_gtm_line_rules. If the rules reference a record id, such as opportunity_record_id, attempt to retrieve the human-readable name for that record and include it in the summary.

Summarize opportunity counts for the relevant GTM lines for the specified analysis time period, with a top-level count and a monthly breakdown: one `opportunity-pipeline-created-count` query with the period as its `window`, grouped by `gtm_line__name` and the month of `record_created_date`. If the user has specific GTM lines of interest, focus the summary on those lines.

If there are many opportunities in the "UNCLASSIFIED" GTM line, you may attempt to determine why these are not classified.

### Segmentation

Summarize the settings for segmentation. Each entity may have more than one segment setting defined, and each segment setting may define multiple segment groupings.

For each segment setting, summarize the following:

- The segment setting name and description.
- The entity to which the segment is associated.
- A summary of the rules that drive each individual segment grouping.

Summarize counts of how the entity records are distributed across segment groupings, with a count grouped by the segment property on the entity's model.

If there are segment settings for the account entity, also summarize counts of how the opportunities created in the period are distributed across the account segments: `opportunity-pipeline-created-count` grouped by `account__market_segment`, `account__geographic_segment`, `account__industry_segment` or `account__segments`.

The following segment names will correspond to a specific property on the related entity:

- market -> market_segment
- geographic -> geographic_segment
- industry -> industry_segment

Any other segment names will be considered custom segments and will be defined in the `segments` property on the entity. The segment grouping value for that segment will be represented as "{custom_segment_name}:{custom_segment_grouping}".

If there are many records in the "UNCLASSIFIED" segment grouping, you may attempt to suggest why these are not classified.

### Opportunity Contacts

Measure the opportunity contact coverage: the percentage of the opportunities created in the analysis period that have at least one contact, and the percentage that have at least one contact added explicitly in the CRM rather than inferred by Passetto. Use the `opportunity-contact-coverage` model with the analysis period as its window: it returns `contact_coverage_rate` (explicit or inferred contacts) and `explicit_contact_coverage_rate` (explicit contacts only), with the counts behind them.

- Report both rates. The gap between them is the coverage that only Passetto's inferred contacts provide; a low explicit rate means contact roles are rarely set in the CRM.
- If the analysis is relevant to more than one GTM line, group by `gtm_line_id` to show how contact coverage varies across GTM lines.
- Group by month (or quarter, for a long period) of `record_created_date` to identify patterns or changes in contact coverage over time.
- Measure the average and/or median of `explicit_contact_count` and `inferred_contact_count` with the `opportunities` model, for the same opportunities, to understand the typical number of contacts per opportunity.

### Opportunity Signals

Measure the opportunity signal coverage: the percentage of the opportunities created in the period that have at least one signal.

- Measure the percentage with `opportunity-pipeline-created-count` grouped by `has_signals`.
- If the analysis is relevant to more than one GTM line, group by `gtm_line__name` and `has_signals` to show how signal coverage varies across GTM lines.
- Group by the month (or quarter, for a long period) of `record_created_date` and `has_signals` to identify patterns or changes in signal coverage over time.
- Measure the average and median of `signal_full_path_count`, and of `signal_engagement_count`, `signal_prospecting_count` and `signal_closing_count`, with the `opportunities` model for the same opportunities, to understand the typical number of signals per opportunity and per GTM stage.

Measure the distribution of opportunity signals by key dimensions, producing separate summaries for each dimension: `opportunity-signals` filtered by `opportunity__record_created_date` in the period, with a count grouped by each of `signal__signal_type__name` (Signal Type), `signal__channel__name` (Channel) and `gtm_stage__name` (GTM Stage).

### Opportunity Activities

Measure the opportunity activity coverage: the percentage of the opportunities created in the period that have at least one activity.

- Measure the percentage with `opportunity-pipeline-created-count` grouped by `has_activities`.
- If the analysis is relevant to more than one GTM line, group by `gtm_line__name` and `has_activities` to show how activity coverage varies across GTM lines.
- Group by the month (or quarter, for a long period) of `record_created_date` and `has_activities` to identify patterns or changes in activity coverage over time.
- Measure the average and median of `activity_count` with the `opportunities` model for the same opportunities, to understand the typical number of activities per opportunity.

### Signals

Measure the distribution of signals by key dimensions, producing separate summaries for each dimension: `signals` filtered by `signal_date` in the period, with a count grouped by each of `signal_type__name` (Signal Type), `channel__name` (Channel) and `source_entity` (Source Entity).
