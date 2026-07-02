# SPEC.md — Sudoku 6×6

## Game rules

Standard Sudoku rules applied to a 6×6 grid:

- The grid is 6 columns × 6 rows, divided into six **2×3 boxes**.
- The numbers **1 through 6** must appear exactly once in every:
  - Row (6 cells)
  - Column (6 cells)
  - 2×3 box (6 cells)
- Some cells are pre-filled as **givens** — these cannot be changed.
- The player fills the remaining empty cells to complete the puzzle.
- A puzzle has exactly one valid solution.

## Scope definition

### In scope

- Single-player puzzle game, player vs. generated puzzle.
- Procedurally generated puzzles using a randomised backtracking solver — unique puzzle every game.
- Three difficulty levels controlling how many cells are removed.
- Cell selection with numpad-style number input (1–6).
- Real-time error highlighting (incorrect placements shown in red).
- Row and column highlight on cell selection for visual guidance.
- Same-number highlight (all cells sharing the selected cell's value).
- Erase action to clear an incorrect entry.
- Hint system revealing one correct cell per use, with hint count tracked.
- Progress bar tracking percentage of correctly filled cells.
- Countdown timer tracking solve duration.
- Exhausted number indicator — numpad button fades when all 6 instances of a number are placed.
- Completion banner showing time and hint count on solve.
- Responsive layout for desktop and mobile (≥320px).
- Zero external dependencies — single HTML file, no network calls after load.

### Out of scope (future iterations)

- Puzzle uniqueness validation (current generator removes cells without backtracking uniqueness check).
- Undo / redo history.
- Pencil marks / candidate notation.
- Persistent high scores or session storage.
- Animated card flip or cell transitions.
- Keyboard input (arrow keys + number keys).
- Accessibility: screen reader live region announcements for cell changes.

## Functional requirements

| ID    | Requirement |
|-------|-------------|
| FR-01 | On load, a valid 6×6 puzzle is generated and displayed at Easy difficulty. |
| FR-02 | A complete valid solution is computed before cells are removed to form the puzzle. |
| FR-03 | Given cells are visually distinct and cannot be selected or modified. |
| FR-04 | Tapping an empty cell selects it; tapping a numpad button places that number. |
| FR-05 | Tapping a different cell moves selection; tapping the same cell keeps it selected. |
| FR-06 | Selected cell is highlighted blue; same-row/column cells are highlighted grey; cells sharing the same number are highlighted light blue. |
| FR-07 | A placed number that conflicts with the solution is immediately shown in red. |
| FR-08 | The progress bar updates after every placement or erasure, showing percentage of correctly filled non-given cells. |
| FR-09 | A numpad button fades and becomes non-interactive when all 6 instances of that number are correctly placed. |
| FR-10 | Erase clears the selected non-given cell and updates the board. |
| FR-11 | Hint reveals one randomly chosen incorrect or empty non-given cell, flashes it green, and increments the hint counter. |
| FR-12 | The timer starts when a new game begins and stops when the puzzle is solved. |
| FR-13 | On solve, a completion banner displays elapsed time and hint count (if any hints were used). |
| FR-14 | Tapping the difficulty badge cycles Easy → Medium → Hard → Easy and starts a new puzzle. |
| FR-15 | The game renders correctly in Chrome, Firefox, Safari, and Edge (current versions). |
| FR-16 | The game renders correctly on screens ≥320px wide. |

## Acceptance criteria

| ID    | Criterion |
|-------|-----------|
| AC-01 | A new puzzle can be started in ≤2 taps from any state (New puzzle button). |
| AC-02 | Placing a number that appears twice in the same row, column, or box is shown in red immediately. |
| AC-03 | Placing the correct number for a cell does not show red, even if a conflicting number exists elsewhere. |
| AC-04 | The progress bar reaches 100% only when every non-given cell matches the solution. |
| AC-05 | The completion banner appears within 500ms of the final correct number being placed. |
| AC-06 | The hint button reveals a cell not already matching the solution; it never overwrites a correct entry. |
| AC-07 | Given cells cannot be tapped into edit mode under any interaction sequence. |
| AC-08 | The timer value visible in the completion banner matches the actual elapsed solve time (±1 second). |
| AC-09 | The game loads and runs with zero network requests after the initial HTML page load. |
| AC-10 | On Hard difficulty, at least 18 cells are empty at the start of every puzzle. |
