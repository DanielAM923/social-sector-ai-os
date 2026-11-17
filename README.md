# Social Sector AI OS

A free, open kit of plain files that sets an AI assistant up for real work in a nonprofit or foundation. It works with Claude, ChatGPT, Gemini or Copilot.

A joint project of the Rustandy Center for Social Sector Innovation, the Center for Applied AI at Chicago Booth, Emerald South and Azimuth Analysis.

**Status:** version 0.1, an early draft. The skills have not yet been tested with organizations. The name is a working title.

## The idea

A new intern becomes useful once they know three things: who we are, where the files are, and how we decide. AI is the same. The kit has nine parts under those three layers, plus two that keep it running.

| Layer | Part | What it gives the AI |
|---|---|---|
| **Context:** who we are | [01 Context file](01-context-file/) | One page it reads first, every time |
| | [02 Workspaces and memory](02-workspaces-and-memory/) | One workspace per stream of work |
| **Data:** access to the files | [03 Knowledge base](03-knowledge-base/) | A small folder of files it keeps current |
| | [04 Connected data](04-connected-data/) | Live sources in place of pasted text |
| **Rules:** how we decide | [05 Voice and brand](05-voice-and-brand/) | How you sound, from your own writing |
| | [06 Skills](06-skills/) | Tasks you repeat, packaged once |
| | [07 Checks and sign-off](07-checks-and-sign-off/) | What gets checked, and who approves |
| **Keeping it running** | [08 Recurring routines](08-recurring-routines/) | Scheduled work that drafts and never sends |
| | [09 Test before you trust](09-test-before-you-trust/) | A test on past cases before you rely on it |

## Start in 30 minutes

1. **Get the kit.** Download this repository as a zip file and unzip it.
2. **Give it to your assistant.** There are two ways, and both are described in [00-start-here](00-start-here/).
   - If your assistant supports skills, add the `get-us-started` folder as a skill.
   - If it doesn't, add the kit's files to a project and paste in the short instruction provided.
3. **Say "get us started."** It asks six questions, one at a time, and writes your organization's profile and house rules. The quick path takes about five minutes.
4. **Run one starter skill** it recommends, on real work.

## What's inside

| Folder | Contents |
|---|---|
| [00-start-here](00-start-here/) | The setup skill, its templates and a worked example |
| [01](01-context-file/) to [09](09-test-before-you-trust/) | One folder per part. Each has a read-me, a builder skill that asks a few questions and fills in a template, and the template itself |
| [10-keep-it-going](10-keep-it-going/) | A health check, a 30-day pilot card and a skill for contributing back |
| [about](about/) | The project and the people behind it |

A **skill** is a folder with a `SKILL.md` file: plain instructions an assistant follows for one kind of task. A **builder** is a skill that interviews you and writes one of your organization's files.

## The rules it runs on

- **The data traffic light.** Green is fine to share with AI. Yellow is shared only with names and details removed. Red never goes in: names with contact details, case or health records, donor records, passwords. See [07](07-checks-and-sign-off/data-traffic-light.md).
- **Everything is a draft until a person signs off.** The AI never sends, posts or pays on its own.
- **Nothing is invented.** Unknown figures stay blank. Every number carries a date and a source. Without real writing samples, there is no voice file.
- **Your files stay apart from the kit's files.** Updating the kit never touches what your organization wrote.

## Going further

The knowledge base in part 03 is a simplified version of Andrej Karpathy's "LLM Wiki." For the fuller setup, which assumes a coding agent and comfort with files, read his [idea file](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) and his [original post](https://x.com/karpathy/status/2039805659525644595).

## Contributing

Ran a pilot that worked? See [CONTRIBUTING.md](CONTRIBUTING.md). The quickest way is the [contribution scout](10-keep-it-going/contribution-scout/), which has your own assistant list what you could share.

## License

[CC BY 4.0](LICENSE.md). Copy it, adapt it and share it, with credit.
