# 03 Knowledge base

**Layer:** Data (access to the files)

A small folder of plain files that the AI reads and keeps current. Most organizational wikis die because keeping them up to date is more work than they're worth. Here the AI does the upkeep and people keep the judgment.

This is a simplified version of Andrej Karpathy's "LLM Wiki."

## The nonprofit version

Grant history, outcomes and funder notes in 15 to 30 short files. That's roughly the institutional memory that otherwise lives in the heads and inboxes of staff who eventually leave.

```
our-ai/knowledge/
  README-for-AI.md     how to use this folder
  index.md             one line per file
  log.md               dated record of every change
  programs/            one file per program
  funders/             one file per funder
  outcomes/            results, with dates and sources
  policies/            the rules you work under
  sources/             original documents. Never edited
```

## Three routines

They're written out as prompts in [routines.md](routines.md).

1. **Add.** After each grant report, award letter or board meeting, the AI reads the new document, updates the files it touches, and logs the change.
2. **Answer.** When you ask a question, it answers only from the files and says which file each fact came from.
3. **Check.** Once a month it looks for contradictions, stale numbers and caveats that got dropped, and lists them for a person to resolve.

## What's here

| Item | What it is |
|---|---|
| [knowledge-base-starter](knowledge-base-starter/) | A skill that sets up the folder from your documents |
| [README-for-AI.md](knowledge-base-starter/README-for-AI.md) | The instruction file that sits in the folder |
| [routines.md](routines.md) | The three routines as prompts |

## Rules

- Keep it to 15 to 30 files. Past a few hundred, this approach stops working well.
- Every file has an owner. Every number has a date and a source.
- Files in `sources/` are never edited.
- Nothing red on the data traffic light goes in.

## Limits

An AI-kept wiki can compound its own mistakes: a misread figure gets copied from file to file, and caveats get smoothed away. The monthly check exists to catch that, and a person resolves what it finds. Treat the knowledge base as a well-organized draft and never as the official record.

## Going further

Karpathy's [idea file](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) and [original post](https://x.com/karpathy/status/2039805659525644595) describe the full pattern. It assumes a coding agent such as Claude Code or Codex, a notes app such as Obsidian, and comfort working with files.
