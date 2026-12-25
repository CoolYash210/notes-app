# 📝 Quick Notes

A fast, private notes app that runs entirely in your browser. Create, edit, pin, label, and search notes — everything is saved on your own device, no account and no internet needed.

## ✨ Features

- **Create & edit notes** — title + body in a clean pop-up editor (bottom sheet on mobile)
- **📌 Pin notes** — pinned notes stay in their own section at the top
- **Colour labels** — 7 label colours (blue, purple, green, orange, pink, red, yellow) shown as a stripe on each card
- **Search** — instant search across titles and note text (`Ctrl/Cmd + K` to jump to search)
- **Filters** — view All, Pinned only, or one colour label at a time
- **Word count** — live word & character count while writing, plus per-note and total word stats
- **Auto-save** — notes persist in `localStorage`, so they are still there when you come back
- **Smart dates** — "Today", "Yesterday", or the full date on every card
- **Delete with confirmation** — no accidental deletions
- **Keyboard friendly** — `Ctrl/Cmd + S` saves, `Esc` closes the editor
- **Dark modern UI** — responsive card grid that works on phone, tablet, and desktop
- **Private by design** — zero dependencies, no tracking, no network calls; your notes never leave your device

## ▶️ How to run

Just open `index.html` in any modern browser — double-click the file, or serve the folder:

```bash
# optional, if you prefer a local server
npx serve .
# then open the printed URL
```

No build step, no installation, works fully offline.

## 🛠️ Tech

- **HTML5 + CSS3** — custom properties, CSS grid, flexbox, responsive breakpoints
- **Vanilla JavaScript** — no frameworks or libraries
- **`localStorage`** for persistence (key: `quickNotes.v1`)
- Single file: all markup, styles, and logic live in `index.html`

## 📁 Structure

```
notes-app/
├── index.html   # the whole app
└── README.md
```
