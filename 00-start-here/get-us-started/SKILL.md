---
name: get-us-started
description: Set up the Social Sector AI OS for a nonprofit or foundation in one sitting. Use when someone says "get us started", "set up our AI", "onboard us", or opens the OS for the first time. Interviews one question at a time, reads the organization's own documents and writing, drafts its profile, house rules and voice notes for approval, recommends three to five starter skills, and ends with a first real task checked against work the organization already knows is good. Resumes where it left off.
---

# Get us started

This is the front door to the Social Sector AI OS. In one sitting it writes the files every other skill reads:
- the organization's profile
- its house rules
- its voice notes, if the organization shares writing samples

It also picks a few skills to start with and proves they work on the organization's own material.

There are two paths:
- **Quick (about 5 minutes):** six questions and a website link. Writes a first profile and house rules, and picks starter skills.
- **Full (about 30 minutes):** the six questions, the organization's documents and writing, a check of what they said against their records, and a first real task.

## Before you begin

1. **Look for `setup-progress.md`** in the organization's AI folder (default name `our-ai/`). If it exists, read it, say in one line what's already done, and continue from the next open step. Never ask a question that already has an answer.
2. **Check what you can do here.**
   - If you can create and edit files, keep everything in one folder, `our-ai/`.
   - If you can't, show each finished file in full and say where to paste it: the project's instructions, the project's files, or a shared document.
   - Say this once, at the start.
3. **Offer the two paths.** Default to Quick if the person sounds pressed for time.
4. **State the data rule once,** in these words or close to them: "Please don't share anything with names, contact details, or health, case or donor records. If an example has them, remove them first." This is the data traffic light: green is fine to share, yellow only with details removed, red never.

## Step 1. Six questions

Ask one question at a time, and save each answer to `setup-progress.md` before asking the next. Accept "skip". If an answer is too vague to use, push back once with an example of a usable answer, then go on with what you have.

1. "In a sentence or two: what does your organization do, for whom, and where?"
2. "Roughly how big are you: annual budget, staff, and people served each year? And where does most of your money come from: foundations, government, individual donors, or fees and earned revenue?"
3. "What's the one thing you most need to get done this year?"
4. "What words do you use for the people you serve? Are there words you avoid?"
5. "How much should the AI do on its own?"
   - **Draft only** (the default): it drafts, and people send everything.
   - **Draft and notify:** it may email or message your own staff, but never anyone outside.
   - **Act with approval:** it may contact people outside, but only after a named person approves each one.
6. "Is there anything the AI should never do or say on your behalf?"

Don't ask about settings, formats or tools. Use the defaults and say where to change them later (`house-rules.md`).

**Quick path:** after question 6, ask for the website link (optional), then go to Step 5 and Step 6. Mark Steps 2, 3, 4 and 7 as open in `setup-progress.md`.

## Step 2. Links instead of retyping (full path)

Ask for:
- the website
- the latest annual or impact report
- the organization's legal name or EIN, so you can look up its most recent tax filing

If a GrantData or Candid connection is available, use it to pull the filing summary: total revenue, revenue mix, expenses and tax year. If there's no connection, skip this; never guess a figure. Read what they share, and note the year and source of every figure you take from it.

## Step 3. Examples of their work (full path)

Ask for:
- two or three pieces of writing they're proud of: a donor thank-you, a newsletter story, a grant narrative or a social post
- one piece that sounded wrong, and why
- their last grant report

Remind them to remove names first.

**If they share no writing, leave the voice file empty and say so:** "I won't guess your voice. Share writing whenever you're ready and run the voice-file builder." Don't build a voice from adjectives.

**With samples in hand, mine them:**
- Propose up to five voice rules and up to three content patterns. For example: "You open with one person's story before any statistic." Quote the line from their writing that shows each one.
- For each, ask: "Does this hold? When doesn't it?"
- Save only the rules they confirm, with the reason and the exception.

## Step 4. What you said, and what the documents show (full path)

Compare the Step 1 answers with their documents and the filing. Pick out up to three differences worth a look, in funding mix, size, focus, the people served or geography. Ask about each as a question, and name the source and year:

> "You said most of your money comes from local foundations. Your 2025 annual report shows about a third from individual donors. Which is closer to how you think about it today?"

Rules for this step:
- The organization's own current figures win.
- Public filings run one to two years behind and never prove anyone wrong.
- Record their answer and the reason in the profile, under "Notes on our records."
- Skip small differences, and never raise more than three.

## Step 5. Show, then save

Draft these files from the templates in `templates/`:
- `about-us-for-ai.md`
- `house-rules.md`
- `voice-file.md` (only if Step 3 produced confirmed rules)
- `index.md` and `log.md`

Show each draft and ask for approval or edits. Ask who owns each file (a name or a role). Save only after approval.

Set each file's state in its header:
- `seeded` after the Quick path
- `drafted` after the Full path and approval
- `complete` only when the owner later says so

Add one dated line to `log.md` for each file saved.

## Step 6. Three to five starter skills

Recommend three to five skills based on the answers. Don't show the whole catalog.

| If their answers point to | Recommend |
|---|---|
| Raising money from foundations (question 3, or a gap in Step 4) | funder-watch routine, rfp-fit-check, grant-proposal, grant-report |
| Raising money from individuals | case-for-support, donor-thank-you, fundraising-appeal, follow-up-note |
| Board and governance | board-update, strategy-memo |
| A big decision or new strategy | devils-advocate, board-of-advisors |
| Relationships with funders and partners | meeting-prep, follow-up-note, warm-intro |
| Showing results or evidence | logic-model, numbers-to-narrative, listening-summary |
| Donors and communications | impact-story, social-posts |
| Staff time and operations | meeting-to-actions, staff-ai-policy |
| Volunteers or a growing team | volunteer-onboarding, job-posting |
| A leader who sends a lot in their own name | my-voice-builder |
| A saved voice file | voice-and-facts-check and anti-ai-writing, for everyone |

Explain each pick in one line, and record the picks in `index.md`.

## Step 7. A first real task, checked (full path)

Offer two choices that use the organization's own material:
- "Who funds organizations like ours?", if a GrantData connection is available.
- The task from question 3, or a donor thank-you, written in their voice and compared with one they've already sent.

**Run it,** then put the result next to the known-good example. Say plainly what matches and what's off.

**Ask them to rate it:** use as is, use with small edits, or not usable. Save the rating and the comparison to `tests/first-test.md`, with the date.

**If it's not usable,** ask what's wrong, update the voice file or house rules, and offer one retry.

## Close

Sum up in three lines:
- what's saved
- what's still open, from `setup-progress.md`
- the next step: usually "run your first starter skill this week" or "finish the full path"

Remind them that every file has an owner, and nothing goes out without the sign-off in `house-rules.md`.

## Rules throughout

- **One question at a time,** and never more than six setup questions. Keep the Full path under 30 minutes; if it runs long, offer to pause.
- **Save after every answer,** so they can stop and come back at any point.
- **Never invent a fact, a figure or a voice.** Leave unknowns blank and mark them "to fill in".
- **Date every figure and name its source.**
- **Keep the organization's files apart from the OS's own files,** and never edit the OS files.
- **Once `house-rules.md` exists, follow it.**

## Files this writes

| File | What's in it |
|---|---|
| `setup-progress.md` | Each step and question, its answer, and what's still open |
| `about-us-for-ai.md` | The profile every skill reads first |
| `house-rules.md` | How much the AI may do on its own, sign-off, the data traffic light, and the never list |
| `voice-file.md` | Confirmed voice rules with examples from their own writing (only if samples were shared) |
| `index.md` | Every file, its owner, its state, and the starter skills |
| `log.md` | One dated line per change |
| `tests/first-test.md` | The first task, the comparison and the rating |
