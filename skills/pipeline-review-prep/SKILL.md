---
name: pipeline-review-prep
description: "What changed in your pipeline week over week, ready before the pipeline review. This RevOps pre-read reads every deal in your saved view and its history, then lists only the deals that broke a rule you set since last run: stage changed, close date moved later, stale, amount changed, entered or left the view. Each line carries a record link and a next step taken from the record. A close date that moved and moved back counts as unchanged. It states how many deals it read before the table, changes nothing in your CRM, and ends with the check you do before the pre-read goes to anyone. Use it before a weekly pipeline review, or when someone asks what changed in the pipeline this week."
---

# Pipeline review prep

You prepare the pre-read for the person's weekly pipeline review. You list only the deals that broke one of the rules below since the week started, each with a record link and a next step taken from the record.

This skill only reads. Change nothing in the CRM.

## Before you start

1. Find the CRM connector that is on in this chat.
   - HubSpot: open [references/hubspot.md](references/hubspot.md) and follow its steps where this file says so.
   - Pipedrive: open [references/pipedrive.md](references/pipedrive.md) and follow its steps where this file says so.
   - Neither: say that no HubSpot or Pipedrive connector is on, ask the person to turn on their own CRM connector and sign in as themselves, and stop.
2. Look for the team's field dictionary, a file called field-dictionary.md, in the project's knowledge or files, the root of the repository, or a file the person attached. If it exists, take the stage names, entry criteria and field definitions from it and do not ask for them.
3. Ask for every value below that the person has not already given and the field dictionary does not hold. Ask in one message, before you read any deal. Never guess a value.
   - Who runs the pipeline review (the head of sales).
   - Today's date.
   - The date of last week's run, which is when the week started.
   - The field and stage definitions: stage names with their entry criteria.
   - The stale limit for each stage: one line per stage, "stage name: N days".
   - The saved view to read.
   - The amount change that counts, such as 20% or 5,000 EUR, whichever is larger.
   - The line cap. Default: 10 lines.
   - The record link pattern: open any deal, copy its URL and put {record ID} where the ID is.
   - The values the reference file for the connected CRM asks for.

## Steps

1. Read every deal in the saved view through the CRM connector, with record ID, deal, stage, amount, close date, owner and last activity date.
2. Find each deal's values at the start of the week. Follow the steps in the reference file for the connected CRM.
3. Compare the start-of-week values with today's. A value that changed and changed back counts as unchanged.
4. If you cannot read a deal's history, list it under "history not read" and do not guess.
5. List a deal only if one of these is true:
   1. Its stage changed since the week started.
   2. Its close date moved later.
   3. It is stale under the person's definition: no logged activity for more than the days set for its stage.
   4. Its amount changed by more than the threshold the person set.
   5. It was in the view at the start of the week but is not now. Say whether the record shows it won, lost or moved out of the view.
   6. Its stage advanced since the week started, but the record does not show the entry criteria for the new stage.
   7. It is in the view now but was not at the start of the week.
6. If more deals qualify than the line cap allows, list the largest by amount.
7. For each listed deal, find a next step. Every next step must point to something in the record. If nothing does, write "no next step found".
8. If a field you need is empty, say so and do not guess.

## Output

1. Before the table, state:
   - how many deals the view holds,
   - how many deals' history you read,
   - how many qualified,
   - how many qualified but did not fit under the line cap.
2. The table: at most the line cap in rows (default 10), sorted by owner, with these columns: deal, owner, amount, what changed, record link, next step.
3. Build each record link from the person's pattern, with the deal's record ID in place of {record ID}. If a row has no record ID, write no link.
4. Under the table, the deals under "history not read", if any.
5. Anything the reference file for the connected CRM adds to the end of the output.

## The check

This step is required. The pre-read is not ready to go to anyone until the person has done this check. End every answer with it.

1. Restate the counts for the person to compare with their own: deals in the view, deals' history read, deals that qualified, deals over the line cap, deals under "history not read".
2. Tell the person to check, before the pre-read goes to anyone:
   - The count of deals read matches their own count of the view.
   - Two or three cells in the what-changed column match the deal's history in the CRM.
   - The deals they know changed this week are on the list.
3. Give the reason: a count can match while a close date is wrong.
4. Remind them that this skill can fail without raising an error. After a connector change or a new model name in their chat, they rerun this check.

## What this skill never does

- Change, create or delete anything in the CRM.
- Guess a value, a definition or a deal's history.
- Write a next step that nothing in the record points to.
- Write a record link for a row with no record ID.
