# The three routines

Copy these prompts as they are. Each assumes the AI can read your `knowledge/` folder.

## Add

Use after each grant report, award letter, board meeting or site visit.

```
I'm adding a new document to our knowledge base. Follow README-for-AI.md.

1. Save the document in sources/ unchanged.
2. Tell me which files it touches and what would change in each.
3. After I approve, make the changes. Give each figure its date and source, and keep the document's caveats.
4. Add one line to log.md per file changed, and update index.md if needed.
5. Tell me anything in the new document that contradicts what we already had.
```

## Answer

Use whenever you want something drafted or checked from what you know.

```
Answer from our knowledge base only. Follow README-for-AI.md.

Question: [your question]

Tell me which file each fact came from. If the files don't cover something, say so and don't fill the gap.
```

## Check

Use once a month. It can be scheduled with the schedule builder in part 08.

```
Run the monthly check on our knowledge base. Don't change any files.

List, with file names:
1. Contradictions: two files that disagree on a fact or a figure.
2. Stale numbers: any figure more than 12 months old.
3. Dropped caveats: a claim that's firmer in our file than in its source.
4. Orphans: files that index.md doesn't list, or index lines with no file.
5. Missing owners or dates.

For each item, say what you'd propose. I'll decide what to change.
```
