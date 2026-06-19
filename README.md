# Kimani AI Concierge — Interactive Demo

A self-contained, **scripted** prototype that shows how the AI Concierge feels:
the **member's in-app chat** (styled like the Kimani app) on the left, and the
**staff inbox + CRM record** populating live on the right.

It is a visual prototype — **no backend, no live AI, no real data**. The CRM panel's
structure deliberately mirrors the planned production model (the EspoCRM
`ConciergeRequest` entity + pipeline), so the team gets an accurate picture.

## Scenarios (advance manually)
1. **Events** — Monaco Grand Prix Brunch (English)
2. **Experience** — Jungle Dinner, Tulum (French)
3. **Marketplace** — Marbella beachfront residence (English)

Switch scenario with the tabs at the top (they act as the staff inbox).

## How to use
- Open `index.html` in any browser (just double-click it), **or** deploy it (below).
- Click **Next ▸** to advance the conversation one step at a time.
  - Keyboard: **→** or **Space** = next, **←** = back.
- **Restart** resets the current scenario.
- Watch the right panel: as the member chats, the CRM fields fill in, the status
  moves along the pipeline (New → Captured → Notified → In progress → Fulfilled),
  and the request is handed from the AI to a human team member who replies.

## Deploy to Vercel (free)
This is a static site — no build step.

**Option 1 — drag & drop:** go to vercel.com → New Project → drag this folder in.
There is **no build command** and the **output directory is `./`** (root).

**Option 2 — CLI:**
```bash
npm i -g vercel
cd kimani-concierge-demo
vercel        # accept defaults; framework preset = "Other", no build command
```

## Files
- `index.html` — the entire demo (HTML + CSS + JS, scripts embedded).
- `kimani-logo-white.png` — the white Kimani logo used in the app header.
