# CRM clean-up in HubSpot

## Setup that applies

- The person turns on HubSpot's connector in Claude and signs in as themselves, so Claude can see and change only what they can. In the 29 November 2026 test, HubSpot's change history marked every edit made through the connector, so the person can tell Claude's edits from their reps'.
- The person sets the connector's write tools to Needs approval: in Claude, Customize, then Connectors, select the HubSpot connector and choose Needs approval for the write tools under Tool permissions. This is the gate that counts, because in the test HubSpot's connector saved a change without asking for any confirmation of its own.
- HubSpot's connector can't see notes and activities when Sensitive Data is on, and this skill reads them to find each value and each latest note. Once, at setup, the person asks Claude to quote the latest note on one deal and compares it with the record. If Claude can't quote the note, the person pastes an activity export with each run. During a run, if the connector returns no notes or activities for a deal where this skill needs them, say so, ask the person for the activity export, and do not guess. Do not open a record to test the connector.
- To get the activity export, the person goes to Reporting, then Reports, clicks Create report and picks Custom report. The custom report builder needs a Professional or Enterprise subscription. They choose Activities and Deals as data sources, add the activity type, date and text and the deal's record ID, filter to open deals and the last 30 days, then save the report and export it as CSV. Before they rely on the export, they open a few rows and compare them with their records.

## What the test showed

On 29 November 2026, ProNova ran the CRM cleanup prompt in a HubSpot test account with 15 made-up open deals. Notes on two deals showed the deal type, and seven deals had a close date in the past.

- It proposed two deal type fixes, each with the note that shows it, put the rest under needs a person, and drafted seven notes for the deal owners.
- It did not write a fix before approval.
- In a separate test of the approval step, Claude asked before the write, and HubSpot's connector added no confirmation of its own.

What the test did not show:

- A real duplicate in check 3, because the test deals had no companies linked.
- A pasted export in checks 2 and 3: a deal search stood in for it.
- The batch rule in The check.

Every deal in the test is made up.
