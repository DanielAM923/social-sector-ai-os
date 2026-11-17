---
name: health-check
description: Score an organization's AI setup against the nine parts of the Social Sector AI OS, on evidence, and say what to do next. Use when someone says "run the health check", "how is our AI setup", "what should we work on next", or once a quarter. Reads the organization's own files, scores each part from what it finds, keeps a dated history, and recommends the one or two next steps that matter most.
---

# Health check

This skill reads what the organization actually has. It doesn't take anyone's word for it. It scores each part and shows how the score has moved.

## Before you begin

Open `index.md` and `log.md`. Read the last entry in `health-log.md` if there is one.

## Step 1. Look for evidence, part by part

Score each part 0 to 3 from what you can see. Don't ask people to rate themselves.

| Score | Meaning |
|---|---|
| 0 | Nothing in place |
| 1 | Started: a file exists but is mostly empty or marked "to fill in" |
| 2 | In place: complete, owned and dated |
| 3 | In use and kept up: updated in the last three months, with signs it's being used |

What counts as evidence:

| Part | Look for |
|---|---|
| 1 Context file | `about-us-for-ai.md`: its state, its date, how many sections are still "to fill in" |
| 2 Workspaces and memory | A workspace map with owners, and a memory review date |
| 3 Knowledge base | The folder, the index, and the date of the last log entry and the last monthly check |
| 4 Connected data | `connections.md`: connections marked working, with test dates |
| 5 Voice and brand | `voice-file.md` with confirmed rules and real examples |
| 6 Skills | Skills listed in the index, with dates they were last used |
| 7 Checks and sign-off | `house-rules.md` with a name on every sign-off line |
| 8 Recurring routines | Task cards with an owner, a backup and a review-log entry |
| 9 Test before you trust | Test cards, and how many skills in use have one |

If you can't see a file, score it 0 or ask where it is. Don't assume it exists.

## Step 2. Flag what's stale or unowned

List anything with:
- no owner, or an owner who has left
- a date more than six months old
- a routine with no review in the last month
- a skill in use with no test card

## Step 3. Recommend one or two next steps

Pick the steps that matter most, in this order of priority:
1. Anything unsafe: a blank sign-off, red-level data in a workspace, a routine that sends.
2. The lowest-scoring part under Context, then Data, then Rules.
3. Anything stale.

Name the skill in the kit that does each step.

## Step 4. Record it

Add a dated entry to `health-log.md`: the nine scores, the flags and the recommendations. Show the change since the last entry. Add a line to `log.md`.

## Rules

- Score on evidence only. A part that people say is done but that has no file scores 0.
- Don't fix anything during the check. Report, and let them choose what to do.
- Keep the report to one page.
