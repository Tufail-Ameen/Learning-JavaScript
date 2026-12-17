# Learning JavaScript

Hands-on HTML demos covering core JavaScript — from variables and DOM events to Fetch, promises, and async/await. Built as personal practice notes while leveling up frontend fundamentals.

---

## Problem

Reading docs alone does not stick. This repo is a file-per-topic lab: open an HTML file in the browser, tweak the script, and see the result immediately — no build step.

---

## Architecture

```
Learning-JavaScript/
├── JS*.html          # One topic per file (variables → async → DOM APIs)
├── Boot Strap*.html  # Bootstrap layout practice
└── Images/           # Assets used by demos
```

Each file is self-contained: markup + inline/external script for that concept. No bundler, no framework.

---

## Stack

- Vanilla JavaScript (ES6+)
- HTML5
- Bootstrap (layout practice pages)
- Browser APIs: DOM, BOM, Fetch, Events

---

## Topics covered

| Area | Examples |
|------|----------|
| Language basics | Variables, operators, strings, scope, conditionals |
| Functions & data | Arrow functions, arrays, higher-order methods, destructuring, spread |
| Async | Callbacks, promises, async/await, Fetch API |
| DOM | Manipulation, events, bubbling/capturing, insert/replace/clone |
| Browser | Window, location, navigator, screen, timers, JSON, Math, Dates |

---

## Run

No install. Clone and open any file:

```bash
git clone https://github.com/Tufail-Ameen/Learning-JavaScript.git
cd Learning-JavaScript
open "JS1 .html"   # macOS — or double-click in Finder
```

Or serve the folder locally:

```bash
npx serve .
```

Then open the listed HTML files in your browser.

---

## Live demo

This is a local learning set (no hosted app). Open any `JS*.html` file after cloning — that *is* the demo.

---

## Screenshots

Open a lesson file in the browser to see console + DOM output for that topic. Prefer running locally for the full interactive experience.

---

## Notes

- Filenames keep the original lesson order (`JS1` … `JS49`, plus Bootstrap pages).
- Not a production library — a study archive for interviews and day-to-day JS fluency.
