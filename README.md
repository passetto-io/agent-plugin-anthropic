# Passetto

Passetto measures and analyzes go-to-market results. It connects to your CRM and marketing systems and attributes the signals that drive prospects and opportunities across the full go-to-market journey.

This plugin connects Claude to your Passetto account and adds skills for common analyses:

- **KPIs**: measure prospecting and closing KPIs for a period and compare them to the prior period.
- **Signal analysis**: analyze the engagement, prospecting, and closing signals behind prospects and opportunities.
- **Marketing influence**: understand how marketing activity influences pipeline and closed-won revenue.
- **Campaign and channel outcomes**: compare the signal volume, prospects, and pipeline produced by a specific campaign or channel.
- **Opportunity summaries**: summarize a single opportunity, including its contacts, activities, prospects, and signals.
- **Data health**: check a company's data for gaps, spikes, bulk loads, amount problems, and low contact or signal coverage, and explain the likely causes.

## Requirements

You need a Passetto account. When you first use the plugin, you're asked to sign in to Passetto to authorize access. The data you can see, and the settings you can change, follow the permissions of your Passetto user.

## What the plugin connects to

The plugin bundles one remote MCP server, `https://mcp.passetto.io/mcp`, operated by Passetto. All of the plugin's tools call that server. The plugin doesn't run any local commands, hooks, or scripts.

## What the tools can do

Most of the server's tools only read your Passetto data. The others create, change or delete data in Passetto:

- **Delete:** delete a company's annotations (`delete_annotation`), expenses, many per call (`delete_expense`), prospect settings (`delete_prospect_setting`), sales activity exclusion settings (`delete_sales_activity_exclusion_setting`), signal exclusion settings, many per call (`delete_signal_exclusion_setting`), custom sources (`delete_source`) and web domains (`delete_web_domain`).
- **Create:** create annotations (`create_annotation`), expenses with their splits, many per call (`create_expense`), prospect settings (`create_prospect_setting`), sales activity exclusion settings (`create_sales_activity_exclusion_setting`), signal exclusion settings, many per call (`create_signal_exclusion_setting`), custom sources (`create_source`) and web domains (`create_web_domain`).
- **Change settings:** replace a company setting (`update_setting`) or a segment's rules (`update_segment_setting`), and change annotations (`update_annotation`), expenses and their splits, many per call (`update_expense`), prospect settings (`update_prospect_setting`), sales activity exclusion settings (`update_sales_activity_exclusion_setting`), signal exclusion settings, many per call (`update_signal_exclusion_setting`), sources (`update_source`) and web domains (`update_web_domain`). A changed setting can change how Passetto classifies and reports data it already holds.
- **Reclassify synced records:** change how Passetto classifies CRM users (`update_crm_users`), HubSpot forms (`update_hubspot_forms`) and marketing events (`update_hubspot_marketing_events`), Marketo forms (`update_marketo_forms`) and programs (`update_marketo_programs`), Salesforce campaigns (`update_salesforce_campaigns`), and Salesforce Account Engagement forms (`update_salesforce_ae_forms`), form handlers (`update_salesforce_ae_form_handlers`) and landing pages (`update_salesforce_ae_landing_pages`).
- **Run jobs, for Passetto staff only:** create, change, cancel and retry Passetto's processing jobs (`create_job`, `update_job`, `cancel_job`, `retry_job`). Jobs sync a company's data into Passetto and recalculate it, and some delete it, such as a purge of a company's synced CRM data. These tools refuse anyone who isn't Passetto staff.

These changes apply to Passetto only: no tool writes to your CRM, marketing automation or ad platforms. Each tool works only for companies you belong to, and only when your Passetto user holds the permission it needs.

No tool sends email or messages, publishes content, makes payments, or changes users, memberships or permissions.

## Support

Visit [Passetto MCP support](https://mcp.passetto.io/support) or email [support@passetto.com](mailto:support@passetto.com). Use of the plugin is subject to the [Passetto Terms of Service](https://www.passetto.com/legal/terms-of-service). See the [Passetto privacy policy](https://www.passetto.com/legal/privacy-policy) for how your data is handled.

This repository is published automatically from Passetto's source code, so pull requests here aren't merged. Send changes or problems to support instead.
