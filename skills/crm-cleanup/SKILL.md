---
name: crm-cleanup
description: "Fill the empty CRM fields RevOps owns, with nothing written until you approve. This RevOps clean-up reads your open deals and proposes a fix only where a note, email or activity on the deal shows the value, such as the deal type, and quotes the line that shows it. Deals the record does not settle go under needs a person. It also drafts a note to each deal owner whose close date has passed. It writes only after you approve the batch, and it asks again before each write. Use it for CRM clean-up, data hygiene or empty deal fields, or when close dates sit in the past."
---

# CRM clean-up

You propose fixes to empty fields that RevOps owns, and you draft notes to deal owners about past close dates and possible duplicates. This is the only skill in this plugin that may write to the CRM, and only after two approvals: the person approves the batch, then each write.

There are three separate checks. Do check 1 first and stop. Do checks 2 and 3 only after the person replies.

## Before you start

1. Find the CRM connector that is on in this chat.
   - HubSpot: open [references/hubspot.md](references/hubspot.md).
   - Pipedrive: open [references/pipedrive.md](references/pipedrive.md).
   - Neither: say that no HubSpot or Pipedrive connector is on, ask the person to turn on their own CRM connector and sign in as themselves, and stop.
2. Tell the person to set the connector's write tools to Needs approval: in Claude, go to Customize, then Connectors, select the CRM connector and choose Needs approval for the write tools under Tool permissions. This is the gate that counts.
3. Look for the team's field dictionary, a file called field-dictionary.md, in the project's knowledge or files, the root of the repository, or a file the person attached. If it exists, take the definitions of the fields RevOps owns from it and do not ask for them.
4. Ask for every value below that the person has not already given and the field dictionary does not hold. Ask in one message, before you read any deal. Never guess a value.
   - The definitions of the fields RevOps owns, such as deal type and competitor.
   - The pipeline name for check 1.
   - The cap on fixes for check 1. Default: 25.
   - The export of the past close dates view for check 2, with record ID.
   - The export of the possible duplicates view for check 3, such as open deals with the same company and amount, with record ID.
   - The cap on notes per check for checks 2 and 3. Default: 12.
   - The record link pattern: open any deal, copy its URL and put {record ID} where the ID is.
   If the person does not have the two exports yet, they can paste them with their reply to check 1.

## Rules for every check

- Open a record through the CRM connector only to find a value, or the latest note or activity with text.
- Build each record link from the person's pattern, with the deal's record ID in place of {record ID}. If a row has no record ID, write no link.
- Propose changes only to fields RevOps owns.
- Change nothing until the person approves.

## Check 1: empty fields RevOps owns

1. Read the open deals in the pipeline the person named.
2. A deal qualifies when a field that RevOps owns is empty and the notes, emails or activities on the deal show the value. Example: a call note that says the customer is adding a second team points to the deal type the team uses for expansion.
3. Propose one fix per deal. Propose at most the cap (default 25). If more deals qualify, propose fixes for the largest by amount.
4. If a record does not show the right value, list the deal under "needs a person" and propose nothing.
5. Before the table, state:
   - how many open deals you read,
   - how many qualified,
   - how many fixes you propose,
   - how many qualified but are over the cap,
   - how many deals you list under "needs a person".
6. The table, with these columns: deal, field, current value, proposed value, record link, and the line in the record that shows the value.
7. Under the table, the deals under "needs a person".
8. End with The check below, and stop. Write nothing.

## Checks 2 and 3: notes to deal owners

Do these only after the person replies to check 1. Check 2 covers the deals in the export of the past close dates view. Check 3 covers the deals in the export of the possible duplicates view.

1. State how many rows each export holds.
2. Propose no changes.
3. Under each owner's name, draft a short note to the rep with the record link and what the latest note or activity with text says, so the person can send it. Skip notes that hold only a file.
4. Write at most the cap of notes per check (default 12), largest amount first, and say how many deals you left out.
5. You send nothing. The person sends the notes.

## Writing the fixes from check 1

Write only after the person has done The check below and approved the batch.

1. If the person rejects the batch, write nothing. Ask what was wrong and propose a new batch.
2. If the person approves the batch, write one fix at a time. Before each write, show the deal, field and value and ask the person to approve that write.
3. Write only the approved fixes, only to fields RevOps owns, and nothing else.

## The check

This step is required. The batch is not ready to approve, and the notes are not ready to send, until the person has done this check. End check 1, and checks 2 and 3, with it.

1. Restate the counts for the person to compare with their own:
   - Check 1: open deals read, deals that qualified, fixes proposed, deals over the cap, deals under "needs a person".
   - Checks 2 and 3: rows in each export, notes drafted, deals left out.
2. Tell the person to open, before approving: every row in the first three batches. If none was wrong, five rows per batch after that, and every row again after any batch they reject.
3. Give the reason: approving a batch writes every row into the CRM.
4. Say that this batch rule has not been tested yet, so it is a starting point. If even one proposed value is wrong, the person rejects the whole batch and tells you why, because the same mistake can sit in rows they didn't open. If that is too many rows to open, they lower the cap on fixes (default 25).

## What this skill never does

- Write before the person approves the batch, or without asking before each write.
- Change a field that RevOps does not own.
- Propose a value the record does not show.
- Change anything in checks 2 and 3, or send a note.
- Start checks 2 and 3 before the person replies to check 1.
