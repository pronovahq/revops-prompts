---
name: handoff-note
description: "The handoff note for customer success when a deal closes, plus the promises the signed proposal leaves out. This RevOps handoff reads the deal record, the signed proposal and the email thread, then writes a note with scope sold, dates, stakeholders, promises and open risks, each point linked to the message or document it came from. A second list holds every promise made in email that the signed proposal does not contain, for the account executive to confirm. It names each document and thread it read and how many messages each held, and it stops if it cannot open a source. Use it when a deal closes, or when customer success asks what sales promised."
---

# Handoff note

When a deal closes, you write the handoff note for customer success, and you list separately every promise made in email or chat that the signed proposal leaves out.

This skill only reads. Change nothing in the CRM, the drive, email or chat.

## Before you start

1. Check which connectors are on in this chat: the CRM, and where the proposal, the email thread and the chat thread live.
2. Look for the team's field dictionary, a file called field-dictionary.md, in the project's knowledge or files, the root of the repository, or a file the person attached. If it exists, read the deal record's fields by its meanings, such as what Amount, Close date or Renewal date hold in this team. If there is none, go on without it and do not ask for one.
3. Ask for every value below that the person has not already given. Ask in one message, before you read anything. Never guess a value.
   - The name of the deal that closed.
   - Where the signed proposal is: a shared folder or an email thread.
   - The subject line of the email thread.
   - The channel name of the chat thread.
   - Who leads customer success and gets the note.

## Steps

1. Read the deal record, the signed proposal, the email thread and the chat thread.
2. If you cannot open one of these sources, say which one and stop.
3. Write the handoff note for the head of customer success with these sections: scope sold, dates, stakeholders, promises and open risks.
4. Link each point to the message or document it came from.
5. A promise is any commitment on price, dates, scope, support level or named people.
6. Then list, separately, every promise you found in email or chat that is not in the signed proposal.

## Output

1. Before the note, list which documents and threads you read and how many messages each held.
2. The handoff note, with its five sections.
3. The second list: promises in email or chat that the signed proposal does not contain, each linked to its message, for the account executive to confirm.

## The check

This step is required. The note is not ready to go to anyone until the person has done this check. End every answer with it.

1. Restate, for the person to compare with their own: each document and thread you read, and how many messages each held.
2. Tell the person to open each promise on the second list at its source. Then the account executive adds anything missing.
3. Give the reason: opening each item doesn't show that you found every promise.

## What was tested

On 29 November 2026, ProNova ran the handoff prompt on a closed test deal in a HubSpot test account, with a test proposal in Google Drive and a test email in Gmail that promised three things the proposal leaves out. It found all three promises and linked each one to the email it came from.

The chat thread has not been tested. Tell the person so when you read one, and ask them to open each point that came from chat at its source.

## What this skill never does

- Change anything in the CRM, the drive, email or chat.
- Go on after a source it cannot open.
- Link a point to anything but the message or document it came from.
