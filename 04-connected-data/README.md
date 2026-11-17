# 04 Connected data

**Layer:** Data (access to the files)

An AI assistant on its own works from what you paste in and what it remembers from training, and its memory has a cut-off date. Connected data lets it read live sources, such as your shared drive, your donor database and public records.

In a test for this project, the same assistant was asked who funds small youth arts groups on Chicago's South Side. With web search alone it named a handful of well-known funders. The grant records for twelve comparable organizations list more than 100.

## The nonprofit version

| Source | What it answers |
|---|---|
| Your shared drive | "What did we tell this funder last year?" |
| Your donor database (Blackbaud, Salesforce and others) | "Who gave last year and hasn't yet this year?" |
| GrantData or Candid | "Who funds organizations like ours?" |
| Public records: IRS filings, census, city open data | "How do we compare with our peers?" |

## What's here

| Item | What it is |
|---|---|
| [connection-checklist](connection-checklist/) | A skill that walks through one connection before you turn it on |
| [connections.md](connection-checklist/connections.md) | The list of what's connected, kept honest |
| [grantdata.md](grantdata.md) | How to connect GrantData, with questions to try |
| [public-data.md](public-data.md) | Free public sources, with one example question each |

## Rules

- **Read-only first.** Let the AI read a system for a month before you consider letting it write to one.
- **One connection at a time.** Each one gets a named person who approved it.
- **A connection counts as working only after a live test:** one real question, answered correctly.
- **Email and messaging access need the most care.** An AI that can read your inbox can be misled by what's in it. Connect these last, if at all.
- **The traffic light still applies.** Connecting a system that holds red-level data means the AI can see it. Check what's in the system first.
