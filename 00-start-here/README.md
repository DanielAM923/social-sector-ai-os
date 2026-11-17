# Start here

One skill sets everything up: **get-us-started**. In one sitting it writes the files every other skill reads, picks a few skills to begin with, and proves they work on your own material.

## Two paths

| Path | Time | What you get |
|---|---|---|
| **Quick** | About 5 minutes | Six questions and a website link. A first profile, house rules, and three to five starter skills |
| **Full** | About 30 minutes | The above, plus your documents, your writing, a check against your records, and a first real task |

You can stop at any point and pick up where you left off.

## How to run it

**If your assistant supports skills** (Claude does, and so do a growing number of others): add the [get-us-started](get-us-started/) folder as a skill, then say "get us started."

**If it doesn't:**
1. Create a project or workspace for your organization.
2. Add the kit's files to it.
3. Paste the text of [project-instruction.md](project-instruction.md) into the project's instructions.
4. Say "get us started."

## What it writes

It keeps your organization's files in one folder, called `our-ai/` by default:

| File | What's in it |
|---|---|
| `about-us-for-ai.md` | Your profile. Every skill reads it first |
| `house-rules.md` | How much the AI may do on its own, who signs off, and the data traffic light |
| `voice-file.md` | How you sound, built from your own writing. Only written if you share samples |
| `index.md` and `log.md` | A list of your files and a dated record of changes |
| `setup-progress.md` | What's done and what's still open |
| `tests/first-test.md` | Your first task, checked against something you know is good |

If your assistant can't save files, it shows you each finished file and tells you where to paste it.

## A worked example

[Southside Youth Arts Collective](get-us-started/examples/southside-youth-arts/walkthrough.md) is a fictional group. The example runs the quick path with five lines of information and leaves everything else marked "to fill in," which is what the skill does with a real organization too.

## The one rule

Follow the data traffic light:
- **Green:** fine to share.
- **Yellow:** only with names and details removed.
- **Red:** never. This covers names with contact details, case or health records, donor records and passwords.

Nothing the AI writes goes out until a person has checked it and signed off.
