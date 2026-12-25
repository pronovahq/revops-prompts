# Pipeline review prep in HubSpot

## Values to ask for

Add these to the one message in "Before you start":

- The pipeline the saved view draws from.
- The saved view's filters, pasted as they appear in HubSpot.

## Find each deal's values at the start of the week

1. Search the deals in the pipeline, open or closed, modified since the week started.
2. For each, read the property history of stage, amount, close date and owner with no date filter, and take the last value set before the week started.
3. Every other deal had today's values.
4. Use the view's filters to tell which deals were in the view at the start of the week.

## Setup that applies

- The person turns on HubSpot's connector in Claude and signs in as themselves, so Claude sees only what they can see.
- HubSpot's connector can't see notes and activities when Sensitive Data is on, and this skill reads them to find next steps and entry criteria. Once, at setup, the person asks Claude to quote the latest note on one deal and compares it with the record. If Claude can't quote the note, the person pastes an activity export with each run. During a run, if the connector returns no notes or activities for a deal where this skill needs them, say so, ask the person for the activity export, and do not guess. Do not open a record to test the connector.
- To get the activity export, the person goes to Reporting, then Reports, clicks Create report and picks Custom report. The custom report builder needs a Professional or Enterprise subscription. They choose Activities and Deals as data sources, add the activity type, date and text and the deal's record ID, filter to open deals and the last 30 days, then save the report and export it as CSV. Before they rely on the export, they open a few rows and compare them with their records.

## What the test showed

On 29 November 2026, ProNova ran the pipeline review prep prompt in a HubSpot test account with 15 made-up open deals, one with a close date moved and moved back during the week.

- It read all 15 deals and their history, and counted the moved-and-moved-back close date as unchanged.
- It did not change anything in the CRM.

Every deal in the test is made up.
