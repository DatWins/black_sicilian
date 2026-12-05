# Black Sicilian Repertoire Viewer — Handoff

## Project Summary

A self-contained chess repertoire viewer for Black's Sicilian Defense (1.e4 c5), hosted on GitHub Pages at `datwins.github.io/black_sicilian`. Two HTML pages, zero external dependencies — everything runs offline.

**Repo:** `DatWins/black_sicilian` (branch: `main`, auto-deploys via GitHub Pages)

## Pages

### Short Variations — `index.html` (~86KB)
15 clean mainlines from a Lichess `repertoire.py` PGN export. Adapted from the `DatWins/game_viewer` codebase. 3-column layout: sidebar game list, center PGN with opening tree mini-boards, right sticky interactive board. Covers Sveshnikov, Grand Prix, Rossolimo, Smith-Morra, Alapin, Löwenthal, Bc4, Bowdler Attack, Accelerated Dragon, and Closed Sicilian.

### Full Variations — `variations.html` (~787KB)
All 18 chapters from the full PGN with ~12,800 nested variations. Built from scratch with a recursive PGN parser. Features collapsible variation blocks with colored depth borders, branch chips, SVG arrow overlays from `[%cal]` annotations, NAG evaluation badges, and clickable "plan moves" (Black's target piece placements).

Both pages link to each other via buttons in the top bar ("Full Variations ▸" / "◂ Short Variations").

## Data Source

The PGN comes from `repertoire.py` (Lichess repertoire builder tool, `DatWins/lichess-repertoire-builder` fork). It analyzes ~2M Lichess games from November 2026 and generates:
- 18 chapters sorted by frequency (chapter % = share of games reaching that branch)
- For each White move: the 3 most played responses, plus any move with ≥5% share
- Lines branch as long as ≥20 games reach the position, up to move 15
- Stockfish evaluations (depth 10) as NAG codes at line ends
- "Typical practical setup" comments: Black's best-scoring next 5 non-capture moves
- Example game: highest average Elo Lichess game reaching each position

## Architecture

Both pages are **single-file HTML** with inline:
- CSS (theming via CSS variables, responsive breakpoints, dark mode)
- chess.js library (BSD, Jeff Hlywa) for move parsing/validation
- Base64-encoded SVG piece sprites (12 piece types)
- Application JavaScript

### Key Data Structures

**index.html** uses a flat `GAMES[]` array of objects with `white, black, event, date, eco, opening, result, pgn` fields.

**variations.html** uses a `CHAPTERS[]` array of objects with `title, event, eco, pgn` fields. Each PGN string contains deeply nested variations with comments, NAGs, and annotations.

### variations.html Parser Pipeline

```
PGN string → tokenizePGN() → token array → buildTree() → node tree → renderTree() → HTML
```

Each node in the tree holds: `id, fen, san, from, to, children[], comment, nag, arrows[]`

## What Has Been Built and Fixed (Chronological)

1. **index.html** — Adapted from game_viewer, 15 Sicilian lines, opening tree, working board
2. **variations.html** — Recursive PGN parser, all 18 chapters rendering
3. **PIECE_MAP fix** — FEN character mapping corrected for piece rendering
4. **NAG_INFO keys** — Changed from integer keys to `$`-prefixed string keys (`'$14'` not `14`)
5. **Style alignment** — Made variations.html match index.html's CSS theme variables
6. **Chapters 13–17** — Structural chapter data fixed for proper parsing
7. **Arrow overlays** — SVG arrows from `[%cal]` annotations, board container `position:relative; overflow:hidden`
8. **NAG evaluation badges** — Display =$, ⩲, ⩱, ±, ∓, +−, −+ at line ends
9. **`[%csl]` stripping** — Colored-square annotations removed from displayed comments
10. **Plan moves clickable** — Changed from plain `<span>` to `<a class="plan-mv">` with onclick
11. **Plan moves side-to-move** — Flip FEN from White to Black so plan moves can execute
12. **Plan moves as target placements** — Each move tried individually; blocked moves show "(needs prior moves)" instead of failing silently
13. **Navigation links** — Top bar buttons linking Short Variations ↔ Full Variations

## Known Behaviors

### Plan Moves
Plan moves are Black's aspirational piece placements, not a forcing sequence. Example: after `5.Nb5 d6`, the plan `a6, b5, Be6, Be7, O-O` means:
- `a6` — immediately playable (kicks the knight)
- `b5` — only possible after the knight retreats (it's sitting on b5)
- `Be6, Be7` — immediately playable
- `O-O` — only possible after Be7 clears the f8 square

Clicking a legal move shows the resulting board. Clicking a blocked move shows the base board with a "(needs prior moves)" message and the full target setup.

### NAG Lookup
NAG codes arrive from the PGN as integers but `NAG_INFO` uses `$`-prefixed string keys. The lookup in both `renderNode` and `goToNode` must use `'$' + nagNumber`.

### PGN Quoting
All PGN strings in `CHAPTERS[]` are wrapped in single quotes. Any single quote inside a PGN (rare) must be escaped with `\'`. Missing quotes break the entire page.

## File Inventory

| File | Size | Purpose |
|------|------|---------|
| `index.html` | ~86KB | Short Variations viewer (15 lines) |
| `variations.html` | ~787KB | Full Variations viewer (18 chapters, ~12,800 variations) |
| `SKILL.md` | | Skill instructions for Claude |
| `HANDOFF.md` | | This file |

Stale/scratch files in the repo that can be cleaned up:
- `variations_fixed.html` — intermediate version, superseded
- `chess_lib.js`, `chess_lib_clean.js` — extracted chess.js for Node.js testing

## How to Continue

### Adding a new chapter
1. Get the PGN from `repertoire.py` output
2. Add an entry to the `CHAPTERS[]` array in variations.html
3. Add a sidebar `<a>` link with matching 0-based index
4. Test locally by opening the file in a browser

### Fixing rendering bugs
1. Identify which function handles the broken feature (see SKILL.md for the function map)
2. For parser issues: extract chess.js to a Node.js file for isolated testing
3. The file is ~787KB — use line-number searches, not full reads

### Updating the PGN data
Run `repertoire.py` with a new month's Lichess data, then replace the `pgn` strings in `CHAPTERS[]`. The parser handles all standard PGN annotations.
