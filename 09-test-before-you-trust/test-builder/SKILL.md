---
name: test-builder
description: Test a skill or routine on past cases where the organization already knows the right answer, before relying on it. Use when someone says "test this skill", "is this reliable", "can we trust this", "check it against last year's", or after a skill is created or changed. Asks five questions, one at a time, runs the skill on three past cases, compares each result with what was actually done, and records a verdict.
---

# Test builder

A skill is ready when it has matched your own work on cases you know. This skill runs that comparison and writes down the result.

## Before you begin

Read `house-rules.md`. Check the traffic light on the past cases before using them: remove names and red-level details first.

## Step 1. Five questions, one at a time

1. Which skill or routine are we testing?
2. Which three past cases will we use? For each, you need the inputs you had then and the result you actually produced.
3. What counts as good enough? If there's a rubric in this part's `rubrics/` folder that fits, start from it.
4. Who judges: you, or the person who signs off on this kind of work?
5. What would make you stop using it?

Pick cases that differ: an easy one, a typical one, and a hard one.

## Step 2. Run each case blind

For each case:
1. Take only the inputs they had at the time. Don't look at the result they produced.
2. Run the skill exactly as written.
3. Save the output.

If you've already seen their result for a case, say so. That case is no longer a fair test.

## Step 3. Compare

Put each output next to what they actually produced. Report:
- **Facts:** anything the skill got wrong, left out, or added without a source.
- **Structure and length:** how close it came.
- **Voice:** against the voice file, and against their original.
- **Judgment:** anything the person did that the skill didn't know to do.

Score against the rubric if there is one. Ask the judge to score too, and note where you disagree.

## Step 4. Verdict

For each case and overall: **use as is**, **use with a named fix**, or **don't use**.

For "use with a named fix," say exactly what to change and where: the skill's steps, the voice file or the profile.

## Step 5. Record it

Fill in `test-card.md` and save it in the skill's own folder. Add a line to `log.md`. Suggest a date to test again: when the skill changes, or in three months.

## Rules

- Never adjust an output to look closer to the original.
- A skill that invents a fact in any case is "don't use" until that's fixed.
- A passing test doesn't remove the sign-off in the house rules.
