# RevOps prompt set

Four Claude prompts for pipeline review prep, CRM cleanup, the forecast roll-up and the deal handoff, each with a check before the answer goes to anyone.

The repository is also a Claude plugin, `pronova-revops`, with the four prompts and the field dictionary as skills. See [Install as a plugin](#install-as-a-plugin).

Claude returns only the deals that break a rule you set, says how many records it read and links each line to its record. You check about five lines instead of skimming 40.

The prompts come from our post [AI for RevOps: 4 Recurring Jobs and How to Check the Answers](https://pronovahq.com/blog/ai-for-revops-small-team). The kit page is [pronovahq.com/kits/revops-prompt-set](https://pronovahq.com/kits/revops-prompt-set).

## What is in here

| Path | What it is |
|---|---|
| prompts/pipeline-review-prep.txt | The deals that changed, went stale or are new since last week, each with a record link and one next step. Run it each week before the pipeline review |
| prompts/crm-cleanup.txt | Proposed fixes to fields RevOps owns, plus notes for deal owners about past close dates and possible duplicates. The only prompt that changes your CRM, and only after you approve |
| prompts/forecast-roll-up.txt | Which deals moved in or out of commit and best case since last week, and why. Run it each week before the forecast call |
| prompts/handoff.txt | A note for customer success, plus the promises in email or chat that the signed proposal leaves out. Run it each time a deal closes |
| checks.md | What to check before each answer goes to anyone |
| CHANGELOG.md | One dated line per change to a prompt |
| .claude-plugin/plugin.json | The plugin's name, version and description |
| .claude-plugin/marketplace.json | The catalog that lets Claude install the plugin from this repository |
| .claude-plugin/icon.png | The plugin's icon |
| skills/ | The five skills: the four prompts written as steps for Claude, each with its check, plus the field dictionary skill |
| skills/*/references/ | The HubSpot and Pipedrive steps for pipeline review prep, the forecast roll-up and CRM clean-up |

## Set up once

1. For each field the prompts read, write down what it means and who owns it. Our free [field dictionary kit](https://pronovahq.com/kits/field-dictionary) gives you a template and a prompt that drafts the entries with you.
2. Turn on your CRM's connector in Claude and sign in as yourself, so Claude can see and change only what you can. In our HubSpot test, the change history marked every edit made through the connector, so you can tell Claude's edits from your reps'.
3. Set the connector's write tools to Needs approval. In Claude, go to Customize, then Connectors, select your CRM connector and choose Needs approval for the write tools under Tool permissions. This is the gate that counts, because in our test HubSpot's connector saved a change without asking for any confirmation of its own.
4. HubSpot's connector can't see notes and activities when Sensitive Data is on, and three of these prompts need them. So ask Claude to quote the latest note on one deal and compare it with the record. If Claude can't quote the note, paste an activity export with each prompt (steps below).
5. Use a Claude business plan whose terms include Anthropic's [data processing agreement](https://www.anthropic.com/legal/data-processing-addendum), such as Claude Team or Enterprise, because the CRM records you connect or paste go to Anthropic. Ask whoever owns data protection to check those terms first.

### Getting the activity export

To get the activity export in HubSpot, go to Reporting, then Reports, click Create report and pick Custom report. The [custom report builder](https://knowledge.hubspot.com/reports/create-reports-with-the-custom-report-builder) needs a Professional or Enterprise subscription. Choose Activities and Deals as data sources, add the activity type, date and text and the deal's record ID, filter to open deals and the last 30 days, then save the report and export it as CSV.

In Pipedrive, a global admin opens Tools and apps, then [Export data](https://support.pipedrive.com/hc/en-us/articles/115000797525-Exporting-data-from-Pipedrive), exports Activities and then Notes as CSV, and downloads both from Generated exports. Before you rely on either export, open a few rows and compare them with their records.

## Use a prompt

1. Copy the prompt into a Claude chat with your CRM connector on.
2. Replace every bracketed value, such as your stage definitions, stale limits and thresholds.
3. Keep the note for your CRM (In HubSpot or In Pipedrive) without its outer brackets, and delete the other one.
4. Run it, then do that prompt's check in checks.md before the answer goes to anyone.

CRM cleanup proposes a batch of fixes, only to fields RevOps owns, and writes nothing until you approve the batch and then each write. In the forecast roll-up, week 1 only saves the export and the commit total; the comparison starts in week 2.

### Approval before every write

CRM cleanup is the only prompt that changes your CRM. Nothing changes until you approve the batch and each write.

```mermaid
flowchart LR
  A["01 Claude proposes a batch<br/>Up to 25 fixes, each with<br/>the line that shows it"] --> B["02 You open the rows<br/>The ones checks.md asks for"]
  B --> C["03 You approve the batch<br/>One wrong value: reject it all<br/>and tell Claude why"]
  C --> D["04 Claude asks before each write<br/>Write tools set to<br/>Needs approval"]
  D --> E["05 CRM updated<br/>Only fields RevOps owns"]
  classDef claude fill:#F6F7FA,stroke:#E6E9EF,color:#15181D
  classDef you fill:#F3EFC6,stroke:#E6E1A8,color:#15181D
  classDef write fill:#CDEBDD,stroke:#B7DFCC,color:#15181D
  class A,B claude
  class C,D you
  class E write
```

## Install as a plugin

The plugin `pronova-revops` holds the four prompts as skills, plus the field dictionary skill. Each skill asks you for the values in square brackets, runs the prompt's steps and ends with its check from checks.md.

In Claude Code:

1. Run `/plugin marketplace add pronovahq/revops-prompts`.
2. Run `/plugin install pronova-revops@pronova-revops-prompts`.
3. Call a skill by name, such as `/pronova-revops:pipeline-review-prep`, or ask for the job in your own words.

On claude.ai and in the desktop app:

1. Go to Customize, then Plugins.
2. Select Add, then Add marketplace.
3. Enter `https://github.com/pronovahq/revops-prompts` or `pronovahq/revops-prompts`.

The five skills:

| Skill | What it does |
|---|---|
| pipeline-review-prep | Lists the deals that changed, went stale or entered or left your view since last week, before the pipeline review |
| forecast-roll-up | Lists the deals that moved in or out of commit and best case since last week, and why, before the forecast call |
| crm-cleanup | Proposes fixes to empty fields RevOps owns and drafts notes to deal owners. The only skill that writes, and only after you approve the batch and each write |
| handoff-note | Writes the handoff note for customer success and lists the promises the signed proposal leaves out |
| field-dictionary | Reads your team's field dictionary before any deal, forecast, pipeline, invoice or renewal task. Also drafts one or checks it against your tools |

You connect your own CRM connector in Claude. The plugin brings no connector with it. Do the steps in Set up once first.

Anthropic does not review a plugin you add from a repository address. Read the skills in skills/ before you install it.

## What we tested, and what we didn't

We ran all four prompts on 29 November 2026 in a HubSpot test account with 15 made-up open deals, after moving, adding and changing a few of them so each prompt had something to find. The handoff also read a test proposal in Google Drive and a test email in Gmail.

| Prompt | What we set up | What it found | What it did not do |
|---|---|---|---|
| Pipeline review prep | 15 open deals, one close date moved and moved back during the week | Read all 15 deals and their history, and counted the moved-and-moved-back close date as unchanged | Change anything in the CRM |
| CRM cleanup | Notes that show the deal type on two deals, and seven deals with a close date in the past | Proposed two deal type fixes, each with the note that shows it, put the rest under needs a person, and drafted seven notes for the deal owners | Write a fix before approval |
| Forecast roll-up | One deal moved into commit, one moved out, one amount raised by 5,000 | Explained all three moves, and the three changes added up exactly to the change in the commit total | Add up any total itself |
| Handoff | A closed deal with a proposal in Google Drive and an email that promised three things the proposal leaves out | Found all three promises and linked each one to the email it came from | Read the chat thread, which we haven't tested yet |

We also tested the approval step on its own: Claude asked before the write, and HubSpot's connector added no confirmation of its own.

What we did not test: Pipedrive, the handoff's chat thread, and a real duplicate in CRM cleanup's check 3, because our test deals had no companies linked. In the forecast roll-up and cleanup checks 2 and 3, a deal search stood in for the pasted export. We'll update this repository once we've run the prompts on Pipedrive.

On 15 December 2026 we ran version 0.1.0 of the plugin, loaded into Claude Code from a local folder, on Claude Sonnet 5.5. All five skills loaded and ran. We switched off every write tool for these sessions, so the runs show nothing about what a skill does when it can write.

| Skill | What we ran | What it showed | What it did not show |
|---|---|---|---|
| pipeline-review-prep | Read-only, on 20 open deals in a second HubSpot test account | Stated its counts and reported no change | That it catches a move: the account had none that week |
| forecast-roll-up | Read-only, same account; a deal search stood in for the export | Reported no deal in or out of commit or best case, and added up no total itself | That it explains a move: the account had none that week |
| crm-cleanup | Check 1 only, read-only | Proposed 8 deal type fixes, each with its note; it marked one proposal as an inference | Checks 2 and 3, batch approval, any write |
| handoff-note | Three made-up files in a folder | Listed all three promises the proposal leaves out, each linked to its message | That its list holds only promises: it added a fourth line, "Third site needs a new quote", and the answer itself called that line a scope boundary, not a firm promise |
| field-dictionary | The 12 questions in field-tests.md, each in a fresh session | 11 of 12 answers matched | On question 9, Claude did not pick the skill on its own. Named with `/pronova-revops:field-dictionary`, the answer matched |

On 25 December 2026 we reran the 29 November test set through the plugin, on the same HubSpot test account with its 15 made-up open deals, the same test proposal in Google Drive and the same test email in Gmail. The deal history showed no change to a stage, amount or close date since 29 November. We ran version 0.1.0, loaded into Claude Code from a local folder, on Claude Sonnet 5.6. We told pipeline-review-prep, and crm-cleanup at checks 2 and 3, that today was 29 November, while forecast-roll-up and handoff-note ran on the real date. We named the read tools each session could use and blocked the write tools of HubSpot, Gmail and Google Drive by name, and no run called a write tool. Each skill found the deals and promises its prompt found in the first table, with one difference: the forecast roll-up found no reason on record for any of the three moves, where the first table says the prompt explained all three.

| Skill | What it found | What the run did not cover |
|---|---|---|
| pipeline-review-prep | Read all 15 deals and their history and counted the moved-and-moved-back close date as unchanged. It listed three deals: one whose stage moved back, one whose stage moved forward while the notes it read do not show that an order form went out (it opened no attached file), and one with no activity for 48 days. It left the amount raised by 5,000 off the list, because that is below the 20% threshold we set | A write: no run could call a write tool of HubSpot, Gmail or Google Drive |
| forecast-roll-up | Listed the three moves, +18,000, -30,000 and +5,000, which add up to the change in the commit total from 106,000 to 99,000. It quoted both totals from what we pasted and added up none itself. For each move it wrote that the record gives no reason, and reported what the latest note says | A report export: a deal search stood in for it, as on 29 November |
| crm-cleanup | Check 1 proposed two deal type fixes, each with the note that shows it, and put the other 13 deals under needs a person. We rejected the batch. It then wrote nothing and drafted seven notes for the deal owners | An approved batch and its writes. In the second step the skill said the HubSpot connector had disconnected and called no tool, so it wrote the seven notes from the list we pasted and from what it had read in check 1. Check 3 had no rows |
| handoff-note | Found all three promises the proposal leaves out and linked each one to the email. Its list of promises the proposal leaves out held only those three | The chat thread |

What we did not test through the plugin: installing from the repository address (those steps need the plugin on the main branch first), an approved batch and its writes in CRM cleanup, a live HubSpot read in its checks 2 and 3, a real duplicate in its check 3, a pasted report export, the handoff note's chat thread, and Pipedrive. We did install it in Claude Code from a local copy of this repository: `claude plugin marketplace add` with the folder path, then `claude plugin install pronova-revops@pronova-revops-prompts`. Claude Code listed the plugin as enabled, version 0.1.0.

Every deal in these tests is made up.

## Keeping it working

Each of these jobs can still go wrong as the tools and people behind them change, so a person checks the result on every run.

Claude answers only when someone runs a prompt, and it won't flag a deal the moment it slips. A prompt can also fail without raising an error, which is why you check two numbers by hand against the CRM every week: the count of deals read in pipeline review prep and the commit total in the forecast roll-up.

The tools each CRM's connector offers can change, and a newer model can answer the same question differently. So after a connector change or a new model name in your chat, rerun those two checks.

The person who set a prompt up can leave or forget how it works, and the handoff's connections to email, drive and chat need someone to keep them working. So write each job down where the team can find it, with the fields it reads, the prompt, the check and its owner, so the next person can run it.

## Make your own copy

On GitHub, select Use this template to make your own copy, which can be private and has no link back to ours. Branch protection rules don't come along, so set your own.

To change a prompt:

1. Edit the file in prompts/ on a branch.
2. Make the same change in its skill under skills/, and raise the `version` in .claude-plugin/plugin.json. A change to a check in checks.md also goes into the skill's The check step. Plugin users get a new copy only when the version changes.
3. Add one line to CHANGELOG.md with today's date, what changed and why.
4. Open a pull request. The template asks for a test run.

## Credentials

This repository holds no credentials and should never hold one. Connectors to your CRM, email and chat stay in each person's own app. Record exports can hold client data, so the .gitignore blocks CSV and Excel files. It is not a substitute for checking what you commit.

## License

MIT. See LICENSE.
