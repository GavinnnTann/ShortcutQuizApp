# Shortcut Quiz

A mobile-first webapp for learning keyboard shortcuts by **tapping them out** on an on-screen keyboard — muscle memory through repetition, not multiple choice.

**Live:** https://shortcut-quiz-eight.vercel.app

| Menu | Quiz | Practice |
|---|---|---|
| ![Menu](screenshots/01-menu.png) | ![Quiz](screenshots/02-quiz.png) | ![Practice](screenshots/03-practice.png) |

| Cheat Sheet | Results |
|---|---|
| ![Cheat Sheet](screenshots/04-cheatsheet.png) | ![Results](screenshots/05-results.png) |

## Features

- **Practice Mode** — guided, sequential walkthrough of all 38 shortcuts. Underlines the mnemonic letter, reveals the answer (jiggle + buzz) if you pause, and lets you retry until correct. Hints toggle on/off.
- **3 difficulty levels** — Essentials → Intermediate → Advanced (Ctrl+Shift and Alt combos), with per-level best scores.
- **Speed Mode** — 5-second countdown per question.
- **Review your misses** — results list every shortcut you got wrong; **Retry Misses** re-drills just those.
- **Cheat Sheet** — every shortcut, grouped by modifier.
- **Score, streaks & a milestone flourish**, a progress bar, and optional sound.
- **Accessible** — screen-reader announcements, visible focus states, AA contrast, and full `prefers-reduced-motion` support.
- Works on touch **and** physical keyboards (hold Ctrl/Shift/Alt + a letter).

## Run it

It's a single self-contained `index.html` — just open it in a browser, or serve the folder:

```bash
python -m http.server 8000   # then visit http://localhost:8000
```

## Deploy

Static site, no build step.

```bash
npx vercel --prod
```

## Tech

Vanilla JS · Tailwind (CDN) · Web Audio · `localStorage` · zero build, zero backend.

---

Made by Gavin
