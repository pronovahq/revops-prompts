# Forecast roll-up in HubSpot

## Values to ask for

Add these to the one message in "Before you start":

- The pipeline the report draws from.
- The forecast category property, if the team uses one.

## Find each deal's values a week ago

1. Take each deal in the export, and each deal in the pipeline modified since the date of last week's run.
2. For each, read the property history of stage, amount and the forecast category, if the team uses one, with no date filter.
3. Take the last value set before the date of last week's run.

## Setup that applies

- The person turns on HubSpot's connector in Claude and signs in as themselves, so Claude sees only what they can see.
- HubSpot's connector can't see notes and activities when Sensitive Data is on, and this skill reads them to find the reason a deal moved. Once, at setup, the person asks Claude to quote the latest note on one deal and compares it with the record. If Claude can't quote the note, the person pastes an activity export with each run. During a run, if the connector returns no notes or activities for a deal where this skill needs them, say so, ask the person for the activity export, and do not guess. Do not open a record to test the connector.
- To get the activity export, the person goes to Reporting, then Reports, clicks Create report and picks Custom report. The custom report builder needs a Professional or Enterprise subscription. They choose Activities and Deals as data sources, add the activity type, date and text and the deal's record ID, filter to open deals and the last 30 days, then save the report and export it as CSV. Before they rely on the export, they open a few rows and compare them with their records.

## What the test showed

On 29 November 2026, ProNova ran the forecast roll-up prompt in a HubSpot test account with 15 made-up open deals. One deal moved into commit, one moved out, and one amount went up by 5,000.

- It explained all three moves, and the three changes added up exactly to the change in the commit total.
- It did not add up any total itself.

What the test did not show: a deal search stood in for the pasted export, so a run on a real pasted export has not been tested.

Every deal in the test is made up.
