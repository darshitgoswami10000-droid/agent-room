# Agent Room

A small dark "room" page that shows Darshit's agents: name, role, what each one is
working on, status and when it last updated. Mobile-first, one page, no build step.

## Files

- `index.html` — the page (layout, styles link, all the logic)
- `styles.css` — the room, cards and detail sheet
- `agents.json` — the data the page reads

## Update the room

Edit `agents.json` and commit. Nothing else to rebuild.

```json
{
  "updated": "2026-12-15T22:40:00+05:30",
  "agents": [
    {
      "id": "john",
      "name": "John",
      "role": "Bajrang Tours & Travels website",
      "work": "One short line about the current job",
      "status": "working",
      "updated": "2026-12-15T21:55:00+05:30",
      "accent": "#4fd1c5",
      "about": "Optional longer line shown when the card is opened.",
      "log": ["Optional short history lines"]
    }
  ]
}
```

- `status` is one of `working`, `waiting`, `done`.
- `updated` at the top is the snapshot stamp shown in the header. The page is a
  snapshot, not a live feed, and says so.
- `accent` is any hex colour; it tints that agent's card, avatar and glow.
- Open a card directly with a hash: `/#john`, `/#anki`, `/#sam`.
