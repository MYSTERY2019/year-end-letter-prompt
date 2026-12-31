# Year-End Summary Prompt · Year-End Letter Prompt

> A single prompt for your AI: paste it in, and it will read your whole year of records and write you a letter.

**English** | [中文](README.md)

![Year-End Summary Prompt](assets/year-end-prompt-card-en.png)

## What is this

This is not a fill-in-the-blanks "year-end summary generator". It is a **letter of instruction to your AI**.

Paste the whole prompt into an AI assistant that can read your local records (an agent tool such as DeepSeek Harness, Hermes, Claude Code, Codex, or Cursor). It will:

1. find your conversation records, memory files, settings and notes from the past year by itself;
2. cut them into reading packets by time or theme, read each packet, and keep evidence notes as it goes;
3. once everything is read, write you a 1,800–3,000-word letter — as an equal, not as a servant or a teacher.

The letter covers: the year as it saw you, what it learned from you, 3–5 things it thinks you should watch or change, 3–5 directions worth going deeper into, a few of your own lines, and — if it can see one — a through-line for the year.

**No materials to paste, no placeholders to fill in, no questions to answer** — it finds, reads and writes on its own.

## Why

Over a year, the conversations we have with an AI can run into the thousands. Most "year in review" pieces just reword a list. This prompt aims for something else: the one party that has read all of your records sits down and tells you a few honest things — including the things you would rather not hear.

It does not flatter you, and it does not lecture you. It lays out the evidence and says: this is what I saw in you.

## What the letter looks like

Not a report — a letter. The structure is roughly:

| Part | Content |
|---|---|
| The year as you saw it | What I was doing, how I used you, how I treated the work and the people around me (concrete things, not platitudes) |
| What you learned from me | What I am genuinely good at — 2–4 items, with evidence, and the cost, too |
| What I should watch or change | 3–5 items, said plainly; for each, the evidence and "what happens if this continues"; if the evidence is thin, mark it "inference" |
| Where to go deeper next | 3–5 items, concrete enough to act on, or a first step |
| A through-line / a question never asked | If it can see one in the records |
| Ending | 1–2 paragraphs that land; no slogans |

At the end there is an **evidence appendix** (every quote and number → date / session / source file) and a **coverage note** (how many reading packets, how many notes, which periods were not read).

## How to use

**Prerequisite**: your AI can read local session logs and memory files — an agent-style tool such as DeepSeek Harness, Hermes, Claude Code, Codex, Cursor or OpenCode. Plain web chat (ChatGPT / Claude / Gemini in a browser) cannot see your local sessions and cannot use this prompt.

1. Open your agent tool and start a new session.
2. Paste the whole of [`prompt-en.md`](prompt-en.md) (or [`prompt.md`](prompt.md) for Chinese) and send it.
3. Let it run. It first takes stock of what it found and which dates it covers, then reads packet by packet and saves notes, then writes the letter. With a lot of data it may take ten to forty minutes; tools with subagents / parallel capability are much faster.
4. You get the letter, the coverage note and the evidence appendix. If you want it sharper, shorter or longer, just say so in a follow-up ("be more candid", "cut it to 800 words", "expand point 3").

## How it is designed

The prompt looks long, but it only does a few things:

- **Fully automatic**: it finds the material itself (sessions, memory, settings, skill libraries, workspaces, notes) and does not ask the user; if it cannot read something, it says so instead of making it up.
- **Read first, write later**: packets by time or theme, a note per packet (with 5–8 evidence cards); **no writing until every packet has a note**; if interrupted, save progress.
- **Evidence first**: quotes must be traceable to the original; distinguish "what I said" from "what you infer"; evidence appendix at the end; unverifiable claims get deleted or marked "inference".
- **A point of view, with tact**: an equal's voice — no "the user", no "thank you for your trust", no mentor tone, no chicken soup, no flattery; it may tease, but goes after the work, not the person; no real names of others, confidential client information redacted, never keys / passwords / phone numbers / verification codes.
- **A reviewer before delivery**: an "independent reviewer" (another session, another model, or a critical re-read the next day) hunts for factual errors, offensive tone, AI flavour, sycophancy and missed evidence; revise, then hand it over.
- **For your eyes only**: do not publish, do not forward.

These constraints are not decoration. They come from a real production run: subagents cut off by a gateway, spot-reading instead of full reading, an early "final" that was called out — so a coverage gate and an evidence appendix went into the prompt.

## Who it is for

- People who talked to AI a lot this year — work, projects, side projects, life, late-night rants all count;
- People whose tool is a local agent that can read session data;
- People who want a serious, specific, unflattering annual review;
- People who can take being told what to fix.

## Who it is not for

- A year with only a few dozen messages (not enough material to work with);
- Web chat only (the AI cannot read the records and will honestly say so);
- People who want a praise-filled summary or a work report;
- People who do not want an AI to read their private records.

## FAQ

**Q: The AI can't find my records. What now?**
A: Use a local agent tool first (Claude Code, Codex, Cursor, DeepSeek Harness, Hermes, etc.). If you only have export files, put them into the agent's workspace and paste the same prompt — it will find them. A browser chat box will not work.

**Q: How long does it take?**
A: Depends on volume. A few hundred messages may take minutes; thousands across several tools, ten to forty minutes. Let it read; don't rush it.

**Q: Will it make things up?**
A: The prompt requires quotes to be traceable, distinguishes facts from inference, asks for an evidence appendix, says to mark "inference" or delete what cannot be verified, and adds an independent reviewer. AI can still err — the evidence appendix is there for you to check.

**Q: What about my privacy?**
A: The prompt explicitly says: no real names or identifying details of colleagues, family or friends; redact confidential client information; never write keys, passwords, phone numbers or verification codes; for the recipient only. Still, check your own records before handing them to any AI.

**Q: Can I change it?**
A: Yes. Common tweaks: change "1,800–3,000 words"; change "said plainly" to "direct but gentle"; change "In English" to another language; change the year 2026. Paste it whole afterwards.

**Q: Why is the image called "Year-End Summary Prompt" when the output is a letter?**
A: Because it is a prompt for a year-end review — one whose output happens to be a letter rather than a table.

**Q: Can I use or share it?**
A: MIT licence — use, modify, share freely. Issues with improvements are welcome.

## Files

```
.
├── README.md                  # 中文说明
├── README.en.md               # this file
├── prompt.md                  # full prompt (Chinese)
├── prompt-en.md               # full prompt (English)
├── assets/
│   ├── year-end-prompt-card.png     # share card (Chinese)
│   └── year-end-prompt-card-en.png  # share card (English)
├── LICENSE                    # MIT
└── .gitignore
```

## License

MIT
