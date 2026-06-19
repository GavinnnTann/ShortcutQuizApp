# Build Prompt — Keyboard Shortcut Trainer

## Project Brief

Build a **mobile-first single-page webapp** that teaches computer keyboard shortcuts through an interactive quiz. Instead of multiple-choice answers, the user answers by **tapping keys on an on-screen virtual keyboard** — simulating the real shortcut in real time. This is the core mechanic and the entire point of the app: muscle memory through simulated repetition, not passive reading.

Single HTML file. Tailwind CSS via CDN. Vanilla JS. No build step, no framework, no backend. Must run by opening the file directly or deploying as a static site (Vercel-compatible).

---

## Design Direction — Minimalist, Tactile, Keyboard-Native

Don't reach for a generic light-mode SaaS look (white background, indigo accent, rounded card shadows everywhere). The design should feel like it belongs to the **physical object it's teaching** — a keyboard. Think mechanical keycaps, monospace type, quiet paper-like background, one disciplined accent colour.

### Design Tokens

**Colour palette**
| Token | Hex | Use |
|-------|-----|-----|
| `canvas` | `#F6F5F3` | App background — warm paper white, not pure white |
| `key-face` | `#FFFFFF` | Resting key surface |
| `key-border` | `#E5E3DF` | Key edge / divider lines |
| `ink` | `#1A1A1A` | Primary text |
| `muted` | `#8A8780` | Secondary text, captions |
| `accent-correct` | `#3B6E4E` | Active modifier key, correct feedback (muted forest green — not default green-500) |
| `accent-error` | `#B3463D` | Incorrect feedback (muted brick red — not default red-500) |

**Typography**
- Display / keycap labels / shortcut notation: **monospace** (`IBM Plex Mono` or `JetBrains Mono` via Google Fonts) — keys should look like keys
- Body / instructions / question text: **humanist sans** (`Inter` or `Manrope`) — clean, readable at a glance
- Use the monospace face for anything representing a literal key combo (e.g. `Ctrl + B`), even outside the keyboard itself

**Layout concept**
```
┌─────────────────────────────┐
│  Score: 120      Streak: 4  │  ← thin header, mono numerals
├─────────────────────────────┤
│                              │
│     "Bold selected text"    │  ← question card, generous
│                              │     whitespace, centered
├─────────────────────────────┤
│  [Ctrl]   [Shift]   [Alt]   │  ← modifier row, larger keys
│  Q W E R T Y U I O P        │
│  A S D F G H J K L          │  ← QWERTY letter rows
│  Z X C V B N M              │
└─────────────────────────────┘
```

**Signature element**
Keys physically depress when tapped — a tactile squish: on `pointerdown`, scale to 0.95 and drop the shadow flush to the surface; on release, spring back. This single interaction detail is what makes the app feel like a keyboard rather than a generic button grid. Spend the design budget here, keep everything else quiet.

---

## Interaction Model

1. App shows a **function/description** (e.g. "Bold selected text") in the question card.
2. User taps the keyboard to answer:
   - Tap a **modifier key** (Ctrl) → it highlights/stays active (toggled state, accent colour fill)
   - Tap a **letter key** → this submits the combo immediately (active modifiers + that letter)
3. Evaluate immediately on letter tap:
   - **Correct** → letter key flashes `accent-correct`, checkmark icon appears briefly, score +10, streak +1
   - **Incorrect** → letter key flashes `accent-error`, the correct combo is briefly highlighted on the keyboard so the user sees what they should have pressed, streak resets to 0
4. Auto-advance to the next question after ~900ms, or show a "Next" tap-to-continue if you want the user to control pacing — pick whichever feels less jarring once built, both are acceptable.
5. Modifiers reset to inactive after each submitted answer.
6. Progress through all 26 shortcuts, then show a results screen (score, accuracy %, longest streak, "Play Again" button that reshuffles order).

### Difficulty / Replay Value
- Shuffle question order every playthrough
- Track best score in `localStorage` (not server-side — single player, single device)
- Optional: after first full playthrough, offer a "Speed Mode" — same questions, but a 5-second countdown per question adds urgency

---

## On-Screen Keyboard Requirements

- Full QWERTY layout, modifier row (Ctrl, Shift, Alt) above or beside the letters — Shift and Alt are present as **plausible distractors** even though no current answer needs them, so guessing isn't trivially narrowed to "it's always Ctrl"
- Tap targets minimum 40×40px, comfortable thumb spacing for mobile
- Keys must be visually legible at a glance — monospace label, decent contrast, no text smaller than 14px
- Responsive: full keyboard must fit on a standard mobile viewport (375px width) without horizontal scrolling

---

## Shortcut Data (use exactly as the question bank)

```javascript
const SHORTCUTS = [
  { key: 'A', combo: 'Ctrl+A', function: 'Select all text/items' },
  { key: 'B', combo: 'Ctrl+B', function: 'Bold selected text' },
  { key: 'C', combo: 'Ctrl+C', function: 'Copy selected item' },
  { key: 'D', combo: 'Ctrl+D', function: 'Bookmark (Browser) / Font dialog (MS Word)' },
  { key: 'E', combo: 'Ctrl+E', function: 'Center align text (MS Word) / Search (Explorer)' },
  { key: 'F', combo: 'Ctrl+F', function: 'Find' },
  { key: 'G', combo: 'Ctrl+G', function: 'Go to (Word, Excel)' },
  { key: 'H', combo: 'Ctrl+H', function: 'Replace' },
  { key: 'I', combo: 'Ctrl+I', function: 'Italic selected text' },
  { key: 'J', combo: 'Ctrl+J', function: 'Justify text / Downloads (Browser)' },
  { key: 'K', combo: 'Ctrl+K', function: 'Insert hyperlink' },
  { key: 'L', combo: 'Ctrl+L', function: 'Left align text / Focus address bar (Browser)' },
  { key: 'M', combo: 'Ctrl+M', function: 'Indent (Word)' },
  { key: 'N', combo: 'Ctrl+N', function: 'New window/document' },
  { key: 'O', combo: 'Ctrl+O', function: 'Open file' },
  { key: 'P', combo: 'Ctrl+P', function: 'Print' },
  { key: 'Q', combo: 'Ctrl+Q', function: 'Remove paragraph formatting (Word)' },
  { key: 'R', combo: 'Ctrl+R', function: 'Right align text / Refresh page (Browser)' },
  { key: 'S', combo: 'Ctrl+S', function: 'Save' },
  { key: 'T', combo: 'Ctrl+T', function: 'Open new tab (Browser)' },
  { key: 'U', combo: 'Ctrl+U', function: 'Underline text / View page source (Browser)' },
  { key: 'V', combo: 'Ctrl+V', function: 'Paste' },
  { key: 'W', combo: 'Ctrl+W', function: 'Close window/tab' },
  { key: 'X', combo: 'Ctrl+X', function: 'Cut selected item' },
  { key: 'Y', combo: 'Ctrl+Y', function: 'Redo' },
  { key: 'Z', combo: 'Ctrl+Z', function: 'Undo' }
];
```

Note: several keys have dual functions depending on application context (e.g. `Ctrl+D` is bookmark in browser, font dialog in Word). For the question text, pick **one** function per shortcut to avoid ambiguity — default to whichever is more universally recognisable (already reflected in the data above as a single string; feel free to pick the clause before the `/` as the canonical answer if you want to simplify further).

---

## Screens

1. **Start screen** — app title, one-line instruction ("Tap the shortcut for each function"), "Start" button
2. **Quiz screen** — question card + virtual keyboard (the core loop, described above)
3. **Results screen** — final score, accuracy %, longest streak, best score (from localStorage), "Play Again"

Keep transitions simple — fade or slide, nothing elaborate. Respect `prefers-reduced-motion`.

---

## Accessibility & Quality Floor

- Visible focus states on all keys (for users navigating via keyboard/assistive tech, ironically)
- Sufficient colour contrast on all text (WCAG AA minimum)
- `prefers-reduced-motion` disables the key-press squish animation and feedback flash, replacing with instant state change
- Works on both touch (mobile) and click (desktop) — don't assume touch-only events

---

## File Structure

```
/
└── index.html    ← everything: HTML, Tailwind CDN, embedded <style>, embedded <script>
```

Single file, fully self-contained, no external dependencies beyond the Tailwind CDN script and Google Fonts link.

---

## Dependencies (CDN only)

```html
<script src="https://cdn.tailwindcss.com"></script>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500;600&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
```

---

## Build Order

1. Static layout — start screen, question card, full keyboard grid (no logic yet)
2. Apply design tokens — colours, fonts, spacing, the key-press tactile animation
3. Wire up modifier toggle state + letter tap → combo evaluation logic
4. Feedback states — correct/incorrect flash, reveal correct answer on miss
5. Score, streak, progress tracking + auto-advance between questions
6. Results screen + localStorage best score
7. Shuffle logic + replay flow
8. Responsive pass — confirm full keyboard fits on a 375px mobile viewport without scroll
9. Accessibility pass — focus states, contrast check, reduced-motion handling
10. Final visual critique — does it look like a keyboard app, or a generic quiz with buttons? Adjust until it's clearly the former
