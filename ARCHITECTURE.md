# ARCHITECTURE.md — Sudoku 6×6

## Technology stack

| Layer       | Choice                    | Rationale |
|-------------|---------------------------|-----------|
| Language    | Vanilla JavaScript (ES2020) | Zero build tooling; runs directly in any browser |
| Markup      | HTML5                     | Single file — simplest possible deployment target |
| Styling     | CSS3 (custom properties, grid, flexbox) | No framework needed at this scale |
| Build       | None                      | `index.html` is the artefact |
| CI/CD       | GitLab CI with Pages      | Free static hosting; one-click playable link |
| Dependencies | None                     | No npm, no CDN calls at runtime |

## Architecture overview

The entire application is a single `index.html` file in three sections:

```
index.html
├── <style>    — All visual styles, responsive rules, state-driven class variants
├── <body>     — Static HTML shell (board and numpad cells injected by JS)
└── <script>   — Puzzle generator, game state, DOM rendering
```

### Module breakdown

```
Script
├── Puzzle generation
│   ├── generateSolution()   — randomised backtracking solver
│   └── makePuzzle()         — removes N cells from a complete solution
│
├── Game state
│   ├── solution[][]         — the correct answer grid
│   ├── userGrid[][]         — what the player has entered so far
│   ├── given[][]            — boolean mask of pre-filled cells
│   ├── selected             — currently selected [row, col]
│   ├── diffIdx              — 0=easy, 1=medium, 2=hard
│   ├── timerSec / timerInt  — elapsed seconds + interval handle
│   └── hints                — count of hints used this game
│
├── Rendering
│   ├── renderBoard()        — rebuilds all 36 cell divs with correct CSS classes
│   └── renderNumpad()       — rebuilds numpad buttons (active, exhausted states)
│
└── Actions
    ├── placeNum(n)          — write n to selected cell, check win
    ├── erase()              — clear selected non-given cell
    ├── hint()               — reveal one random incorrect cell
    ├── newGame()            — generate fresh puzzle, reset all state
    └── cycleDiff()          — advance difficulty, call newGame()
```

### Puzzle generation algorithm

The solver uses recursive backtracking with per-cell randomisation:

```
1. For each cell (0..35), try numbers [1..6] in random order.
2. For each candidate: check row, column, and 2×3 box for conflicts.
3. If valid: place and recurse to next cell.
4. If no candidate works: backtrack (set cell to 0, return false).
5. On reaching cell 36: solution is complete.
```

Randomising the candidate order at each cell ensures a different valid solution every call — no fixed seed, no lookup table.

Puzzle creation then shuffles all 36 cell coordinates and removes the first N, where N is controlled by difficulty:

| Difficulty | Cells removed | Cells given |
|------------|--------------|-------------|
| Easy       | 8            | 28          |
| Medium     | 14           | 22          |
| Hard       | 18           | 18          |

### Cell highlight state machine

Each rendered cell can hold one of these mutually exclusive CSS classes (evaluated in priority order):

```
selected     — the currently tapped cell (blue)
same-num     — shares the same number as the selected cell (light blue)
same-rc      — same row or column as the selected cell (grey tint)
error        — user-entered value that doesn't match solution (red)
hint-flash   — temporary green flash after a hint reveal (700ms, then cleared)
[none]       — default white
```

Given cells receive an additional `given` class (bold, non-interactive) regardless of the above.

### 2×3 box borders

The 6×6 grid is divided into six 2×3 boxes. Thick borders are applied via CSS classes:

- `.box-right` — applied to cells in column 2 (0-indexed), producing the vertical thick divider at the midpoint.
- `.box-bottom` — applied to cells in rows 1 and 3, producing horizontal thick dividers after every two rows.

The outer border is set on the `.sdk-board` grid container itself.

## Major design decisions

**1. Single HTML file**
Satisfies the "playable with one click from README" bonus criterion with zero infrastructure. Any reviewer can open it locally or from GitLab Pages. No CORS issues, no broken CDN links, no missing assets.

**2. Backtracking solver instead of a lookup table**
A table of pre-computed puzzles would repeat. The backtracking approach generates a genuinely unique, valid puzzle every game, with no storage overhead.

**3. Error shown immediately, not on submit**
Real-time red highlighting lets players self-correct as they go — the same UX pattern LinkedIn's Mini Sudoku uses. The alternative (validate on completion) would hide errors until too late and feel less interactive.

**4. Progress bar tracks correct cells, not filled cells**
Filling a cell with the wrong number does not advance the bar. This gives honest feedback and prevents the bar from lying at 100% when errors remain.

**5. Numpad exhaustion**
When all 6 instances of a number are correctly placed, its numpad button fades out. This removes noise and guides the player toward the remaining unknowns — the same affordance LinkedIn uses.

**6. No uniqueness guarantee on puzzle generation**
The current generator removes cells randomly without verifying that only one solution remains. For a 6×6 grid at these removal counts (8–18 cells), the probability of an ambiguous puzzle is low but non-zero. A production version would add a uniqueness check via a second solver pass. Omitted here to keep the codebase simple and load time instant.

## AI tooling used

| Tool              | Role |
|-------------------|------|
| Claude (claude.ai) | Primary development partner — design, implementation, all documentation |
| Claude Artifacts  | In-chat interactive prototyping and live playtesting before export |

## Agent workflow

```
1. User uploaded challenge PDF and requested a LinkedIn-style Mini Sudoku
2. Claude built a 4×4 prototype as an interactive in-chat Artifact
3. User played it and requested an upgrade to 6×6 with numbers 1–6
4. Claude regenerated the game with a proper backtracking solver for 6×6
5. User requested all project deliverable files
6. Claude produced index.html + README + SPEC + ARCHITECTURE + RETROSPECTIVE + .gitlab-ci.yml
7. Files exported to GitLab repo; CI/CD pipeline deployed to GitLab Pages
```

All code and documentation was generated through natural language prompts — no manual coding.
