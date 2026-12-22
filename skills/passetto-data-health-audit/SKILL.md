---
name: passetto-data-health-audit
description: "Audit a company's data quality with Passetto's data health measurements: report each measurement's status and findings as Passetto gives them, then explain likely causes and next steps."
---

# Data Health Audit

Use these instructions to audit the quality of a company's data in Passetto with its data health measurements.

Each measurement is defined once in Passetto, with its own checks and thresholds, and gives the same statuses and findings in the web app, through the API and here. Your job is to run the measurements, report what they found exactly as returned, and add what a person would want next: the likely causes, in light of the company's annotations and a closer look at the data, and what to do about them.

The audience is the people who look after the company's CRM and marketing data, such as its revenue or marketing operations team, and anyone at Passetto helping them.

## User Input

- The company to audit
- The window to measure, if not the default: the last 12 whole months before the current one
- The measurements to run, if not all of them

## Tools

Use the following tools in the Passetto MCP server to gather data for the analysis:

- list_data_health_measures
- run_data_health_measure
- list_annotations
- create_annotation
- query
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

Every measurement returns the same shape:

- status: the worst of its checks' statuses. ok means nothing stood out; warn means something is worth a look; fail means the data is very likely wrong or incomplete; error means the measurement could not be run.
- checks: each check's status and findings, plain sentences naming the months and figures that stood out.
- figures: the rows behind the checks, such as one row per month with its count.
- window: the days measured.

The thresholds are Passetto's global defaults, the same for every company. A status is never yours to decide or change.

## Measurements

The measurements Passetto has today. Call list_data_health_measures for the ones you may run for the company.

### Opportunity created volume (opportunity-created-volume)

Opportunities by month of their created date in the CRM. Spikes, drops, single days holding much of a month and empty months usually mean a bulk import, a backfill, a stopped sync or a change in how the CRM is used, and they skew every measure of pipeline created. It measures the opportunity entity.

Checks:

- **Spike or drop** (spike-or-drop): A month with far more or far fewer opportunities created than the median of the months before it, per day, as a bulk import, a stopped sync or a change in the CRM would cause. Thresholds: trailingMonths 6, minPriorMonths 3, warnRatio 2, failRatio 3, minChange 10.
- **Bulk load** (bulk-load): A single day holding an unusually large share of a month's opportunities created, as a backfill or a bulk import would. Thresholds: warnShare 0.25, failShare 0.5, minDayCount 20, minDays 7.
- **Gap** (gap): A month with no opportunities created between months that have them, months with none at the end of the window, as a stopped sync leaves, or no opportunities created in the whole window. Thresholds: minTypicalCount 5, failMonths 2.

### Opportunity amount quality (opportunity-amount-quality)

Opportunities created, by month and currency, with how many have no amount, an amount of 0 or below, an amount in a currency with no conversion rate, or an amount far above the median. Amounts like these drop out of every measure of pipeline amount or skew it. It measures the opportunity entity.

Checks:

- **Missing or invalid amount** (invalid-amount): Opportunities with no amount, an amount of 0 or a negative amount, which drop out of every amount measure or pull it down. Thresholds: warnShare 0.25, failShare 0.5, minCount 10.
- **Amount without a conversion rate** (unconverted-amount): Opportunities with an amount in a currency the company has no conversion rate for, which converted amounts count as if they were in the company's currency. Thresholds: minCount 1, failShare 0.05.
- **Outlying amount** (outlier-amount): Opportunities with an amount far above the median, as an amount in the wrong currency or a typing mistake would give. Thresholds: medianMultiple 100, minAmountCount 20, minCount 1, warnAmountShare 0.1, failAmountShare 0.25.

### Opportunity contact coverage (opportunity-contact-coverage)

Opportunities created, by month, with how many have a contact, how many have one set in the CRM rather than inferred by Passetto, and how many have more contacts than a deal usually has. An opportunity without contacts gets no signals attributed to it. It measures the opportunity entity.

Checks:

- **Low contact coverage** (low-contact-coverage): The share of the opportunities in the window that have a contact, against a threshold for the whole window. Thresholds: warnRate 0.7, failRate 0.4, minCount 20.
- **Contact coverage drop** (contact-coverage-drop): A month whose opportunities have a contact far less often than those of the months before it, as a stopped sync, a bulk import or a change in how the CRM is used would give. Thresholds: trailingMonths 6, minBaselineMonths 3, minCount 30, warnRatio 0.75, failRatio 0.5.
- **Inferred contacts only** (inferred-contacts-only): Opportunities whose contacts Passetto all inferred from the account and activities, with none set in the CRM, so their coverage rests on inference. Thresholds: warnShare 0.5, failShare 0.8, minCount 20.
- **High contact count** (high-contact-count): Opportunities with far more contacts than a deal usually has, which can mean contacts associated in bulk by an import, an integration or a rule. Thresholds: maxContacts 50, minCount 5, failShare 0.05.

### Opportunity signal coverage (opportunity-signal-coverage)

Opportunities created, by month, with how many had a signal before they were created, and opportunities closed, by month, with how many had a signal in their journey. An opportunity without signals leaves its pipeline or revenue unexplained by marketing. It measures the opportunity entity.

Checks:

- **Low signal coverage, opportunities created** (low-created-signal-coverage): The share of the opportunities created in the window that have a signal before they were created, against a threshold for the whole window. Thresholds: warnRate 0.3, failRate 0.1, minCount 20.
- **Signal coverage drop, opportunities created** (created-signal-coverage-drop): A month whose opportunities created have a signal before they were created far less often than those of the months before it, as a stopped sync, a bulk import or a change in how the CRM is used would give. Thresholds: trailingMonths 6, minBaselineMonths 3, minCount 30, warnRatio 0.6, failRatio 0.4.
- **Low signal coverage, opportunities closed** (low-closed-signal-coverage): The share of the opportunities closed in the window that have a signal in their journey, against a threshold for the whole window. Thresholds: warnRate 0.35, failRate 0.15, minCount 20.
- **Signal coverage drop, opportunities closed** (closed-signal-coverage-drop): A month whose opportunities closed have a signal in their journey far less often than those of the months before it, as a stopped sync, a bulk import or a change in how the CRM is used would give. Thresholds: trailingMonths 6, minBaselineMonths 3, minCount 30, warnRatio 0.75, failRatio 0.5.
- **GTM stage without signals** (missing-stage-signals): A GTM stage in which none of the records in the window has a signal, which usually means a source or connector that sends no signals for it. Thresholds: minCount 20.

### Opportunity bulk closures (opportunity-bulk-closures)

Days on which far more opportunities closed lost than the company usually closes in a day, as a CRM clean-up of stale pipeline does, with how old the opportunities were. A bulk closure lowers the win rate and raises the opportunities closed in its period, so an analysis that does not know of it reads it as performance. It measures the opportunity entity.

Checks:

- **Bulk closure** (bulk-closure): A day with far more opportunities closed lost than the company usually has in a day, judged against the typical day of the 90 days before it and the usual busiest day of the months before it (month and quarter ends against earlier ones), as a CRM clean-up or bulk import does. It shifts every KPI of its period: confirm it with the customer and record it as an annotation. Thresholds: minCount 20, typicalRatio 5, peakRatio 3, failShare 0.25.

### Prospect bulk creation (prospect-bulk-creation)

Days on which far more prospects were created than the company usually creates in a day, as a bulk lead import or an unusually large list load does, with the source object and trigger type most came from. Bulk creation raises the prospects created in its period and usually lowers their qualification rate, so an analysis that does not know of it reads it as performance. It measures the crm_prospect entity.

Checks:

- **Bulk creation** (bulk-creation): A day with far more prospects created than the company usually has in a day, judged against the typical day of the 90 days before it and the usual busiest day of the months before it (month and quarter ends against earlier ones), as a CRM clean-up or bulk import does. It shifts every KPI of its period: confirm it with the customer and record it as an annotation. Thresholds: minCount 20, typicalRatio 5, peakRatio 2, failShare 0.25.

### Signal volume (signal-volume)

Signals by month of their signal date, in total and by signal type, channel and source object. Spikes, drops, single days holding much of a month and empty months usually mean a backfill, a stopped sync, a broken tracking script or a bulk import, and they skew every measure of engagement and attribution. It measures the signal entity.

Checks:

- **Spike or drop** (spike-or-drop): A month with far more or far fewer signals recorded than the median of the months before it, per day, as a bulk import, a stopped sync or a change in the CRM would cause. Thresholds: trailingMonths 6, minPriorMonths 3, warnRatio 2, failRatio 3, minChange 10.
- **Bulk load** (bulk-load): A single day holding an unusually large share of a month's signals recorded, as a backfill or a bulk import would. Thresholds: warnShare 0.25, failShare 0.5, minDayCount 20, minDays 7.
- **Gap** (gap): A month with no signals recorded between months that have them, months with none at the end of the window, as a stopped sync leaves, or no signals recorded in the whole window. Thresholds: minTypicalCount 5, failMonths 2.
- **Stopped signal type, channel or source object** (stopped-signal-series): A signal type, channel or source object (such as HubSpot events or Salesforce campaign members) whose signals stop, at the end of the window or for months at a time, while other signals go on, as a broken form, tracking script or integration leaves. Thresholds: minTypicalCount 50, failMonths 2.

## Instructions

1. Confirm the inputs with the user.
2. Call list_annotations for the company, filtered to the window, and keep the annotations in mind: a known data issue or process change can explain a finding.
3. Call list_data_health_measures for the company. If a measurement the user asked for is not listed, you may not run it; say so.
4. Run each measurement with run_data_health_measure, one call each, in parallel, with the same window. Set chart to true when the audit will be shared, to show each chart.
5. Report each measurement's status and findings exactly as returned. Do not recompute them, round them differently or soften a status.
6. For each warn or fail, look for the cause: an annotation that explains it, then the data itself with query. The run_data_health_measure instructions (tool_metadata) say how to drill into a finding. Label what you conclude as a likely cause, not a certainty, unless the data proves it.
7. Suggest next steps for each problem found, such as a sync to check, an import to undo or a setting to review.
8. For each bulk closure or bulk creation day that no annotation covers, ask the user to confirm with the customer what happened, such as a pipeline clean-up, a lead import or an event list load. Once they confirm it, offer to record it with create_annotation for the day or days, describing what was closed or created and how many; create it only when they agree. Never record an unconfirmed cause as an annotation.

## Output

Produce a document that can be shared with the team.

### Summary

A table with one row per measurement: its label, status and its most important finding. Then a sentence or two on the overall state of the data.

### One section per measurement

- Its status and each check's findings, as returned.
- Its chart, when you asked for one.
- For a warn or fail: the likely causes, with the evidence for each (an annotation, query results), and the next steps.

### Annotations considered

The annotations that bear on the findings, and how, and the bulk days to confirm with the customer before they are annotated.

### Not run

Any measurement that could not be run, with the reason (not permitted, or an error status).

## Notes

A measurement that returns an error status could not be run. Report it as not run, not as a data problem, and try it again once before giving up.
