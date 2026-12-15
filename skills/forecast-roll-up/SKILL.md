---
name: forecast-roll-up
description: "Why the commit number moved week over week, ready before the forecast call. This RevOps roll-up lists every deal that entered or left commit or best case since last run and every commit deal whose amount changed, each with a record link and the reason found in the record. The listed moves have to add up to the change in the commit total, and you check that sum before the call. It takes every total from your report and adds up none itself. It changes nothing in your CRM. The first run only records the commit total; the comparison starts with the second run. Use it before a weekly forecast call, or when someone asks why commit changed since last week."
---

# Forecast roll-up

You explain why the commit number moved since last week's run, before the forecast call. You list every deal that moved in or out of commit or best case, and every amount change that matters, each with a record link and the reason found in the record.

This skill only reads. Change nothing in the CRM.

## Rules for every number

- Take every amount and total from the person's report or the CRM.
- Quote this week's commit total exactly as the report shows it.
- Subtract only to show one deal's change.
- Do not add up any amounts yourself. That holds in the check too.

## Before you start

1. Find the CRM connector that is on in this chat.
   - HubSpot: open [references/hubspot.md](references/hubspot.md) and follow its steps where this file says so.
   - Pipedrive: open [references/pipedrive.md](references/pipedrive.md) and follow its steps where this file says so.
   - Neither: say that no HubSpot or Pipedrive connector is on, ask the person to turn on their own CRM connector and sign in as themselves, and stop.
2. Look for the team's field dictionary, a file called field-dictionary.md, in the project's knowledge or files, the root of the repository, or a file the person attached. If it exists, take the commit and best case rules from it and do not ask for them.
3. Ask for every value below that the person has not already given and the field dictionary does not hold. Ask in one message, before you read any deal. Never guess a value.
   - The commit rule, such as stage Contract sent or later.
   - The best case rule.
   - The report name, and this week's export of it with record ID, pasted in the chat.
   - Last week's commit total, as quoted in last week's roll-up.
   - The date of last week's run.
   - The amount change that counts for a deal outside commit.
   - The record link pattern: open any deal, copy its URL and put {record ID} where the ID is.
   - The values the reference file for the connected CRM asks for.

## First run

If there is no last week's run, there is nothing to compare yet. Quote this week's commit total exactly as the report shows it, and tell the person to save it with this week's export for next week. List no moves. The comparison starts with the second run.

## Steps

1. Read this week's export.
2. Find each deal's values a week ago, on the date of last week's run. Follow the steps in the reference file for the connected CRM.
3. A value that changed and changed back counts as unchanged.
4. Open a record through the CRM connector only to read its history or to find the reason a deal moved.
5. List:
   - every deal that entered or left commit or best case,
   - every deal in commit whose amount changed,
   - every other deal whose amount changed by more than the threshold the person set.
6. For each listed deal, find the reason in the record. If the record gives no reason, write "no reason on record".

## Output

1. Before the table, state:
   - how many deals the export holds,
   - how many deals' history you read,
   - any deal whose history you could not read.
2. The table, with these columns: deal, last week, this week, change, record link, reason found in the record.
3. Build each record link from the person's pattern, with the deal's record ID in place of {record ID}. If a row has no record ID, write no link.

## The check

This step is required. The roll-up is not ready to go to anyone until the person has done this check. End every answer with it.

1. Restate the counts for the person to compare with their own: deals in the export, deals' history read, deals whose history you could not read.
2. Show last week's commit total and this week's commit total, each exactly as quoted, and each listed change to commit. Do not add them up. The person adds them.
3. Tell the person to check, before the call: the listed moves add up to the change in the commit total. If they don't, compare last week's roll-up with this week's export by record ID to find the missing or wrong deal.
4. Give the reason: the head of sales takes that number into the forecast call.
5. Remind them that this skill can fail without raising an error. After a connector change or a new model name in their chat, they rerun this check.

## What this skill never does

- Change, create or delete anything in the CRM.
- Add up amounts, or produce a total the report does not show.
- Guess a value or a deal's history.
- Write a record link for a row with no record ID.
