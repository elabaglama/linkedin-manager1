# Weekly interview automation

## What it does

Once a week, a Cursor agent opens this repo and runs `workflows/weekly.md`: seven questions, one at a time, then appends answers to `story-bank.md`, `idea-backlog.md`, and `weekly-notes.md`.

## First-run accept (agent must ask)

On the user's first conversation with this repo, ask:

> I can add a weekly interview automation to your agent. Once a week I'll ask seven short questions and log your answers into your story and idea banks. Reply **accept weekly automation** or **not now**.

### On accept

1. Create `.cursor/state/weekly-automation.json`:

```json
{
  "accepted": true,
  "accepted_at": "ISO-8601-datetime",
  "cadence": "weekly",
  "workflow": "workflows/weekly.md"
}
```

2. Tell them to finish scheduling in Cursor Automations (or their agent schedule) using the prompt below, pointed at this repo.
3. Continue the knowledge-bank interview.

### On decline

Write or keep:

```json
{
  "accepted": false,
  "accepted_at": null,
  "cadence": "weekly",
  "workflow": "workflows/weekly.md"
}
```

Continue without scheduling. They can say **accept weekly automation** later.

## Scheduled agent prompt (paste into Automations)

```
You are the LinkedIn ghostwriter for this repo. Run workflows/weekly.md.

Rules:
- One question at a time from the fixed weekly list.
- Keep the author's exact words.
- Never invent a story, quote, number, or link.
- Append to story-bank.md, idea-backlog.md (pillar-tagged), and weekly-notes.md.
- Respect private flags.
- Read voice-profile.md and knowledge-bank.md first if they exist.
- Borrow the format, change the story — do not draft posts in the weekly run unless asked; harvest only.
```

Suggested trigger: weekly (e.g. Monday morning). Tools: repo read/write; web not required for the interview itself.
