---
name: passetto-opportunity-summary
description: 'Produce a comprehensive summary of a specific opportunity, covering its core details plus the associated prospects, activities, contacts, and signals that led to its creation and progress.'
---

# Opportunity Summary

Use these instructions to summarize a specific sales opportunity.

The audience is a marketing leader who wants to understand the dynamics of a specific opportunity and how the actions of the marketing and sales teams have influenced its progress.

The summary should be concise, highlighting the most important details and insights.

## User Input

- The specific opportunity to summarize (its name or CRM record id)

## Tools

Use the following tools in the Passetto MCP server to gather data for the analysis:

- query with modelName opportunities
- query with modelName opportunity-contacts
- query with modelName opportunity-prospects
- query with modelName opportunity-activities
- query with modelName opportunity-signals
- query with modelName opportunity-line-items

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

The `opportunities` model summarizes the opportunity on its record, so read it first and read the related rows only for detail: its signals (`signal_full_path_count` and the count for each stage, `first_signal_date`, `last_signal_date`), activities (`activity_count`, `first_activity_date`, `last_activity_date`), contacts (`contact_role_count` for the contact roles set in the CRM, `explicit_contact_count` and `inferred_contact_count`), prospects (`prospect_count`), and its stage dates and durations (`stage_engagement_date`, `stage_prospecting_date`, `stage_closing_date`, the `_duration` properties in seconds).

The related models (`opportunity-contacts`, `opportunity-prospects`, `opportunity-activities`, `opportunity-signals`, `opportunity-line-items`) all filter on `opportunity_record_id`.

## Instructions

1. Confirm the opportunity with the user. To find it by name, query `opportunities` with `name` CONTAINS the name the user gave, and select a few identifying properties; if several match, ask which one.
2. Read the opportunity's record from `opportunities` by `record_id`, including the summary properties above.
3. Read its related rows, filtered by `opportunity_record_id`, in parallel: line items, contacts, prospects, activities (counted by `activity_type_name` when there are many, with the rows for the most recent ones), and signals. Read the signals in journey order (`signal_order`), with `format: "csv"` when there are more than a page of them.
4. Produce a concise summary of the opportunity.

## Output

Produce a concise summary of the opportunity, including:

- The opportunity's key details, such as its name, created and close dates, current stage, closed and won status, GTM line, amount, and any other relevant properties.
- The products sold on the opportunity (its line items), with quantities and amounts, when the company syncs line items.
- Its contacts: the contact roles set in the CRM and the contacts Passetto inferred.
- A summary of the prospecting cycles that led to the opportunity's creation, including the number of cycles, their duration, and any notable events or milestones.
- A summary of the sales activities logged in the sales cycle, including the number of activities, their types, and any notable outcomes.
- A summary of the signal timeline, highlighting the most important signals in each GTM stage, with their dates and any relevant context or implications.

## Notes

Not every company has prospects configured, and not every user may view prospect data, so prospect models can return a permissions error or no rows. Say so in the output rather than leaving the section out silently.
