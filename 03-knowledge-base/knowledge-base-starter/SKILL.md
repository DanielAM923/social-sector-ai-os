---
name: knowledge-base-starter
description: Set up a small knowledge base of plain files that the AI keeps current, from an organization's own documents. Use when someone says "set up our knowledge base", "build our wiki", "organize what we know", or wants the AI to answer from their grant history, outcomes and funder notes. Asks up to five questions, one at a time, builds the folder with an index and a log, and writes the first files from the documents they share.
---

# Knowledge-base starter

This skill builds the folder described in this part's read-me: 15 to 30 short files, an index, a log, and a `sources/` folder that is never edited.

## Before you begin

1. Read `about-us-for-ai.md` and `house-rules.md` if they exist.
2. Check whether you can create and edit files here. If you can't, say so: you'll show each file in full and they'll save it.
3. State the data rule once: nothing with names and contact details, and no client, donor, health or case records.

## Step 1. Ask up to five questions, one at a time

1. What are your programs? (Skip if the profile lists them.)
2. Who are your top five funders, current or recent?
3. Which documents do you go back to most?
4. Who should own each topic: programs, funders, outcomes, policies?
5. What must stay out of this folder?

**Examples to ask for:** the last two grant reports, a logic model or theory of change, an outcomes summary, and a funder list. Ask them to remove names first.

## Step 2. Build the folder

Create `our-ai/knowledge/` with:
- `README-for-AI.md`, from the template in this skill's folder
- `index.md` and `log.md`
- `programs/`, `funders/`, `outcomes/`, `policies/` and `sources/`

Put every shared document in `sources/` unchanged.

## Step 3. Write the first files

Write one short file per program and per funder, using only what the documents and answers say.

In each file:
- Start with a header line: owner, state, last updated.
- Give every figure its date and its source file, like this: "412 young people served (FY2025, sources/annual-report-2025.pdf)."
- Keep the source's caveats. If a report says "preliminary" or "self-reported," so does the file.
- Mark anything you inferred as "inferred."

Stop at 15 files in the first sitting. More can be added later with the Add routine.

## Step 4. Show, then save

Show the index and two of the files. Ask what's wrong. Save after approval, and add one line to `log.md` per file.

## Step 5. Hand over the routines

Point to `routines.md` in this part's folder, and offer to schedule the monthly check using the schedule builder in part 08.

## Rules

- Never edit anything in `sources/`.
- Never invent a figure. If two documents disagree, record both and flag it. Don't choose between them.
- The organization's own current figures win over older public filings.
- This folder is a working draft. It isn't the official record.
