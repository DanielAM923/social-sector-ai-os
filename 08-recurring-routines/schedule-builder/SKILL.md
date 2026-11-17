---
name: schedule-builder
description: Turn a task into a scheduled routine with an owner, a backup and clear limits. Use when someone says "run this every week", "set up a recurring task", "send me a digest each Monday", "schedule this", or asks how to automate something that repeats. Asks five questions, one at a time, writes a task card and the prompt to schedule, and explains where to set it up in their assistant. Routines draft and never send.
---

# Schedule builder

This skill designs a routine and writes it down. The person creates the schedule in their own assistant.

## Before you begin

Read `house-rules.md` and `about-us-for-ai.md` if they exist. Check `index.md` for routines already running, so you don't build a duplicate.

## Step 1. Five questions, one at a time

1. What should it check or produce? If it matches a recipe in this part's `recipes/` folder, start from that.
2. How often, and at what time?
3. Where should the result go: a chat, a document, a draft in your email?
4. Who owns it, and who's the backup if they're away or leave?
5. What must it never do? The default is: never send, post, pay or contact anyone outside the organization.

**Example to ask for:** a past digest or briefing they liked, so the routine can match its length and format.

## Step 2. Check it's worth scheduling

Say so plainly if any of these is true:
- Nobody will read the result. Suggest running it on request.
- It needs red-level data. It shouldn't be scheduled.
- It would send something outside the organization. Change it to a draft.
- It needs a connection that isn't listed as working in `connections.md`.

## Step 3. Write the prompt and the task card

Write the prompt the schedule will run. A good routine prompt:
- says what to check and where
- says what to produce, and how long
- says what to do when there's nothing new: reply "Nothing new this week" in one line
- repeats the never list
- asks for the date and source of anything it reports

Fill in `task-card.md` from this folder.

## Step 4. Show, then save

Show the prompt and the card. After approval, save the card, add the routine to `index.md` under "Running routines," and add a line to `log.md`.

## Step 5. Say how to turn it on

Point to `setup-by-assistant.md` in this part's folder for where scheduling lives in their assistant. Tell them to run it once by hand first and read the result before scheduling it.

## Rules

- Don't create the schedule yourself unless the person asks you to in this conversation and your tools allow it.
- Every routine has an owner and a backup. No exceptions.
- Suggest a review date one month out: if nobody is reading it, it gets turned off.
