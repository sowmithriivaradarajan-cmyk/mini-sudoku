# Sudoku 6×6

A fully playable browser-based 6×6 Sudoku game built as part of the RingCentral AI-Native Engineering Challenge. Inspired by the Mini Sudoku format on LinkedIn.

## Game description

Classic Sudoku logic on a compact 6×6 grid. Fill every row, column, and 2×3 box with the numbers 1–6, each appearing exactly once. Every puzzle is freshly generated using a backtracking solver — no two games are the same.

## Screenshot

![Sudoku 6×6 screenshot](screenshot.png)

## Play it now

Open `index.html` in any modern browser, or visit the hosted version:

> **[Play Sudoku 6×6 →](https://sowmithriivaradarajan-cmyk.github.io/mini-sudoku/

_(Replace with your GitLab Pages URL after deployment.)_

## Setup instructions

No build step or dependencies required.

```bash
git clone https://git.ringcentral.com/rc-ai-learning/v.sowmithri-sudoku.git
cd v.sowmithri-sudoku
```

## Run instructions

**Option 1 — Direct open:**
```bash
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

**Option 2 — Local server:**
```bash
npx serve .
# or
python3 -m http.server 8080
```
Then visit `http://localhost:8080`.

**Option 3 — GitLab Pages:**
Push to `main` — the `.gitlab-ci.yml` pipeline deploys automatically.

## How to play

1. Tap any empty cell to select it (highlighted in blue).
2. Tap a number (1–6) from the numpad to place it.
3. Fill every **row**, **column**, and **2×3 box** with 1–6, each appearing once.
4. **Red cells** indicate an incorrect number — fix them to proceed.
5. Use **Erase** to clear a cell, **Hint** to reveal one correct answer.
6. The progress bar fills as you place correct numbers.
7. The timer stops and a completion banner appears when the puzzle is solved.

## Difficulty levels

| Level  | Empty cells | Tap badge to switch |
|--------|-------------|---------------------|
| Easy   | 8 removed   | Green badge         |
| Medium | 14 removed  | Yellow badge        |
| Hard   | 18 removed  | Red badge           |

Tap the difficulty badge in the top-right corner to cycle levels and start a new puzzle.

## Project structure

```
├── index.html          # Complete game — self-contained, zero dependencies
├── .gitlab-ci.yml      # GitLab Pages CI/CD pipeline
├── README.md
├── SPEC.md
├── ARCHITECTURE.md
└── RETROSPECTIVE.md
```
