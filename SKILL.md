---
name: black-sicilian-site
description: Build or update the Black Sicilian repertoire viewer (DatWins/black_sicilian): fix variation tree rendering, plan moves, arrow overlays, NAG badges, or add new PGN chapters. Use when the user asks about the black sicilian, sicilian repertoire, or variation tree viewer.
---

# Black Sicilian Repertoire Viewer

Repo: `DatWins/black_sicilian` — GitHub Pages at `datwins.github.io/black_sicilian`

## What It Is

A self-contained chess repertoire viewer for Black's Sicilian Defense (1.e4 c5). Two views, both single-file HTML with no external dependencies:

- **Short Variations** (`index.html`, ~86KB) — 15 clean mainlines from a Lichess repertoire.py PGN, game_viewer-style layout (3-column: sidebar, PGN + opening tree, sticky board)
- **Full Variations** (`variations.html`, ~787KB) — All 18 chapters with deep nested variation trees (~12,800 variations), recursive PGN parser, collapsible branches, arrow/circle overlays, NAG evaluation badges, and clickable plan moves

Both pages link to each other via buttons in the top bar.

## Architecture

Both files are self-contained single-file HTML. Everything is inline:
- CSS with theming variables (light/dark), responsive breakpoints
- chess.js (BSD, Jeff Hlywa) embedded inline for move validation
- Base64-encoded SVG piece sprites (12 pieces: wP/wN/wB/wR/wQ/wK/bP/bN/bB/bR/bQ/bK)
- Application JS (parsing, rendering, board, navigation)

### CSS Theme Variables (shared by both pages)
```
--paper --ink --muted --line --side    (backgrounds/text)
--main --var --hl --hlink              (accents/highlights)
--light --dark --lm --sel              (board squares)
--btn --btnb                           (buttons)
--fs                                   (font size, adjustable)
--bw                                   (board width)
```

## index.html — Short Variations

Adapted from DatWins/game_viewer. Same 3-column layout:
- **Left sidebar** (`nav.toc`): Line listing — click to switch
- **Center** (`main`): PGN header + clickable moves + opening tree (mini-board grid)
- **Right panel** (`aside.bp`): Sticky interactive board with ⏮◀▶⏭⇅ controls

### GAMES Array
Each line is an object in the `GAMES` array (~line 1944):
```js
{
  white: 'Player Name', black: 'Opponent Name',
  event: 'Opening/Line Name', date: '2026',
  eco: 'B27', opening: 'Sicilian: Sveshnikov',
  result: '1-0',
  pgn: '1.e4 c5 2.Nf3 Nc6 ...'
}
```

### Key Functions (index.html)
- `parseGame(g)` — Uses chess.js to walk the PGN, builds `positions[]` array
- `boardHTML(fen, from, to)` — Renders 8×8 CSS grid board with last-move highlights
- `miniBoardHTML(fen)` — Smaller version for opening tree grid
- `goTo(ply)` — Navigate to position, highlight move + tree cell
- `loadGame(idx)` — Switch lines, update sidebar

### Adding a New Line (index.html)
1. Add game object to `GAMES` array (all values in single quotes)
2. Add sidebar `<a data-g="N" onclick="loadGame(N)">` in `<nav class="toc">`
3. Ensure `data-g` matches 0-based array position

## variations.html — Full Variation Tree

### Data: CHAPTERS Array (~line 1965)
Each chapter is `{ title, event, eco, pgn }`. The PGN strings contain:
- Nested variations in parentheses `( ... )`
- Comments in curly braces `{ ... }`
- NAG codes: `$11` (=), `$14` (⩲), `$15` (⩱), `$16` (±), `$17` (∓), `$18` (+−), `$19` (−+)
- Arrow annotations: `[%cal Bg8h8,Bc8e6]` (B=blue, G=green)
- Circle annotations: `[%csl Rd4,Ge5]` (R=red, G=green)
- Plan move comments: `Typical practical setup (N games): a6, b5, Be6, Be7, O-O`
- Game references: `1-0 (57) Player1 (2466) vs Player2 (2450), Lichess 11.2026, lichess.org/game/XXXXX`

### Recursive PGN Parser
Two-phase parsing:
1. **`tokenizePGN(pgn)`** (~line 1990) — Splits PGN into tokens: moves, `(`, `)`, `{comments}`, NAGs (`$N`), results
2. **`buildTree(tokens, startFen)`** (~line 2056) — Recursive descent, uses chess.js to validate each move and build a tree of nodes. Each node has: `id, fen, san, from, to, children[], comment, nag, arrows[]`

### Rendering
- **`renderTree(node, depth)`** (~line 2212) — Entry point, walks the tree
- **`renderNode(node, depth, isFirst)`** (~line 2234) — Renders each node with:
  - Clickable move links (`<a class="mv">`)
  - Colored left-border by depth (8 colors cycling)
  - Branch chips showing alternative count
  - Collapsible `<div class="var">` blocks for sub-variations
  - NAG evaluation badges (from `NAG_INFO` lookup, keyed by `$`-prefixed strings like `'$14'`)
  - Plan moves as clickable blue links (`<a class="plan-mv">`)
  - Game reference links to Lichess
  - Arrow extraction from `[%cal ...]` in comments
  - Circle annotation stripping from `[%csl ...]`

### Plan Moves (Blue Moves)
Plan moves are Black's target piece placements extracted from "Typical practical setup" comments. They appear as clickable blue text.

**Key behavior:**
- Plan moves are ALWAYS Black's suggestions (this is a Black repertoire)
- They may appear on nodes where it's White's turn
- They are TARGET placements, not a forcing sequence (White moves happen in between)
- `playPlanMove(nodeId, idx, planArr)` (~line 2445):
  - Flips side-to-move to Black in the FEN
  - Tries the clicked move individually
  - If legal: shows resulting board with move highlighted
  - If illegal (blocked by opponent piece or needs prior setup): shows base board with "(needs prior moves)" label

### Board Rendering
- **`boardHTML(fen, lastFrom, lastTo)`** (~line 2375) — 8×8 CSS grid, pieces as base64 SVG backgrounds
- **`arrowSVG(arrows)`** (~line 2408) — SVG overlay for `[%cal]` arrows (blue/green/red)
- Board container has `position:relative; overflow:hidden` to contain arrow SVG
- `PIECE_MAP` (~line 2373): maps FEN chars to CSS classes (`p→bP, N→wN`, etc.)

### Navigation
- **`goToNode(id)`** (~line 2471) — Updates board, arrows, move highlighting, NAG display, status bar
- **`loadChapter(idx)`** (~line 2579) — Parses and renders a chapter, resets board
- **`toggleVar(varId, btn)`** — Show/hide variation blocks
- **`collapseAll()` / `expandAll()`** — Bulk toggle all variations
- Keyboard: ←→ arrows, Home/End

### NAG_INFO Lookup (~line 2186)
Keys are `$`-prefixed strings, NOT integers:
```js
const NAG_INFO = {
  '$1': { sym: '!', cls: 'nag-good', title: 'Good move' },
  '$2': { sym: '?', cls: 'nag-mistake', title: 'Mistake' },
  ...
  '$11': { sym: '=', cls: 'nag-equal', title: 'Equal' },
  '$14': { sym: '⩲', cls: 'nag-slight-w', title: 'White slightly better' },
  ...
};
```
When looking up: `NAG_INFO['$' + nagNumber]`, not `NAG_INFO[nagNumber]`.

## Common Bugs and Fixes

### Plan moves not clickable
- Ensure plan moves render as `<a class="plan-mv">` not `<span>`
- onclick must call `playPlanMove(nodeId, idx, planArr)` with JSON array

### Plan moves fail silently
- Side-to-move must be flipped to Black: `parts[1] = 'b'`
- Some moves are blocked by opponent pieces (e.g., `b5` when Nb5 is on the square) — show "(needs prior moves)" message instead of failing silently

### NAG badges not showing
- NAG_INFO keys must be `$`-prefixed strings (`'$14'`), not bare integers (`14`)

### Arrow overlays overflow
- Board container needs `position: relative; overflow: hidden`

### `[%csl]` annotations showing as text
- Strip with regex before displaying comments: `/\[%csl[^\]]*\]/g`

## Workflow

1. Clone or attach the repo
2. Read this SKILL.md
3. For index.html changes: follow game_viewer patterns
4. For variations.html changes: search for the function name in the file, read surrounding context
5. Test with Node.js using chess.js extracted to a separate file if needed
6. Commit and push to `main` — GitHub Pages deploys automatically
