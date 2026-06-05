# Keeb

**Live:** https://nguyent.github.io/keyboard-tester/

A minimal, single-file keyboard & key-combination tester. No build step, no
dependencies — just an `index.html` you can host on GitHub Pages.

## What it does

- **Key tester** — press any key to light it up; pressed keys keep a "tested"
  mark so you can see everything you've exercised. **Reset** clears the tested
  marks and unchecks every combo.
- **Combo checklist** — step through a list of key combinations. Each combo
  **auto-checks the moment you physically press it**. Left/right modifiers are
  treated as the same (e.g. either Ctrl works).
- **Editable & persistent** — add combos by clicking **Record** and pressing the
  combination, rename them inline, drag to reorder, or delete them. The list (and
  pass state) is saved to `localStorage`, so it survives reloads.
- **Live JSON panel** — an editable panel beside the list mirrors it in real time.
  Edits flow both ways: change the list and the JSON updates; type valid JSON and
  the list re-renders live (invalid JSON shows an inline error and is ignored).
  **Copy** puts the JSON on your clipboard; to import, just paste JSON into the
  panel.

This is a trimmed layout: Print Screen, Scroll Lock, Pause, Insert, Delete,
Home, and End are removed; the numeric keypad keeps only `/`, `*`, and `+`.

## Run locally

Open `index.html` in a browser — that's it. (Or serve the folder with any
static server, e.g. `python3 -m http.server`.)

## Deploy to GitHub Pages

1. Push this repo to GitHub.
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   pick your default branch and the `/ (root)` folder.
3. Your site goes live at `https://<user>.github.io/<repo>/`.

## Notes & limitations

Some combinations are intercepted by the operating system or browser before a
web page can see them (e.g. <kbd>Cmd</kbd>+<kbd>Tab</kbd>,
<kbd>Cmd</kbd>+<kbd>Space</kbd>, <kbd>Cmd</kbd>+<kbd>Q</kbd>). Those won't
auto-check — use each row's checkbox to mark them by hand. This is a browser
sandbox limitation, not a bug.
