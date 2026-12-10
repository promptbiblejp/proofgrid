# Proofgrid

A shared nonogram table that lives entirely on Gno.land. Strangers finish one picture
together, and the realm accepts a move only when that move is **logically proven**.

- Live on the Onyx testnet: https://latest.testnets.gno.land/r/g1eufpen5hhw5s952xvlz7syum8z3jsppnsak8at/proofgrid/v2
- A finished board: https://latest.testnets.gno.land/r/g1eufpen5hhw5s952xvlz7syum8z3jsppnsak8at/proofgrid/v2:b/1
  (board #1, finished on Onyx by two addresses, both the author's, to show the whole
  path; boards #2 to #6 are open)
- Realm: `gno.land/r/g1eufpen5hhw5s952xvlz7syum8z3jsppnsak8at/proofgrid/v2`
- Reusable package: `gno.land/p/g1eufpen5hhw5s952xvlz7syum8z3jsppnsak8at/nonogram`
- Demo video (88 seconds, narrated): https://promptbiblejp.github.io/proofgrid/

## What it is

A nonogram (paint-by-numbers) is a grid with a clue on every row and column: the lengths
of the filled runs, in order. Proofgrid puts a handful of them on one public table.

- Anyone can open a board, pick an unknown cell and claim it is filled or empty.
- The realm does not store the answer. It stores the clues and the cells proven so far,
  and checks every claim against them: a claim goes through only if the cell's row or its
  column, as the board stands right now, leaves no other possibility. Anything else
  panics and the transaction fails, so the board can never hold a wrong cell or a guess.
- One address may prove at most half of a board (rounded up). A board therefore needs at
  least two hands to finish.
- When the last cell lands, the board becomes a picture in which every filled cell is
  coloured by the address that proved it.
- Anyone can propose a new board from a picture. The realm solves it first, with line
  logic only, and rejects it unless it can be finished without a single guess.

There is no token, no payment and no randomness. The whole interface is the realm's
`Render` output in gnoweb; there is no off-chain frontend and no server.

## How to play

1. Open the realm in gnoweb. The front page lists the open boards.
2. Open a board. Column clues run along the top, row clues down the left.
3. Click a `□`. The cell page shows its row and column and two links, *filled* and
   *empty*. Each link opens the prepared `Mark` call.
4. Sign it with your wallet or with `gnokey`:

   ```sh
   gnokey maketx call \
     -pkgpath gno.land/r/g1eufpen5hhw5s952xvlz7syum8z3jsppnsak8at/proofgrid/v2 -func Mark \
     -args 1 -args 2 -args 1 -args true \
     -gas-fee 10000ugnot -gas-wanted 10000000 \
     -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
     -broadcast YOURKEY
   ```

   That claims board 1, row 2, column 1 is filled. If the claim does not follow from the
   clues yet, the transaction fails and tells you so.
5. To claim several cells of one line in one transaction, use `MarkLine`:
   `line` is `r3` for row 3 or `c5` for column 5, and `marks` has one character per cell
   (`#` filled, `.` empty, `?` no claim).
6. To add a board, call `Propose(title, picture)`. The picture is written row by row,
   rows separated by `/`, `#` for filled and `.` for empty:

   ```
   .#.#./#####/#####/.###./..#..
   ```

## Public functions

| Function | What it does |
| --- | --- |
| `Mark(board, row, col, filled)` | Claim one cell. Rows and columns start at 1. |
| `MarkLine(board, line, marks)` | Claim several cells of one row or column, judged from that line alone. |
| `Propose(title, picture)` | Add a board. Returns its number. |
| `SetTable()` | Lay out the six starter boards. Works once; already done on Onyx. |
| `Count()` | Number of boards, and how many are still open. |
| `Clues(board)` | The clues of a board as text. |
| `State(board)` | The cells of a board as text (`#`, `.`, `?`). |
| `ProvenBy(board, addr)` | Cells an address has proven on a board, and the most it may prove. |

Events: `Proven`, `Solved`, `Proposed`.

Pages served by `Render`: the table (`""`), a board (`b/ID`), a cell (`b/ID/ROW/COL`),
a player (`p/ADDRESS`), finished pictures (`done`), and the rules (`rules`).

## The `nonogram` package

`p/g1eufpen5hhw5s952xvlz7syum8z3jsppnsak8at/nonogram` is a pure package with no imports outside the standard library. It
keeps no state and never panics on bad input. Any realm can use it.

| Function | What it answers |
| --- | --- |
| `Deduce(clue, line)` | For one line: which cells can still be filled, which can still be empty. A cell with only one of the two is proven. |
| `(*Puzzle).Forced(grid, r, c)` | Is this cell proven by its row or its column alone? |
| `(*Puzzle).Solve(grid)` | Repeat line deductions until nothing more follows. Never guesses. |
| `New(rows, cols)` / `FromPicture(pic)` | Build a puzzle from clues or from a picture. |
| `CluesOf(line)` / `ClueString(clue)` | Read and print clues. |

`Deduce` is exact, not a heuristic. It builds a forward and a backward table over
(cell, run) and reads from them every cell some valid arrangement fills and every cell
some valid arrangement leaves empty, in `O(cells × runs × longest run)` without
recursion. A puzzle that `Solve` finishes has exactly one solution.

## Limits written into the realm

| Limit | Value | Why |
| --- | --- | --- |
| Board side | 5 to 20 cells | Keeps a `Propose` within one transaction's gas. |
| Filled cells in a proposal | 10% to 90% | Rejects blank and solid pictures. |
| Share of one address | half the cells, rounded up | No board is finished alone. |
| Open boards | 40 in total, 2 per address | Bounds storage and keeps the table readable. |
| Duplicate clues | rejected | The same puzzle cannot be posted twice. |
| Title | 32 characters, letters, digits and a few marks | Keeps the pages clean. |

## Tests

```sh
gno test ./...
```

17 tests, all passing on `gno` v1.8.1.

- `p/nonogram` (10 tests). One of them compares `Deduce` with a brute-force enumeration
  for every partial line of up to 6 cells against every clue such a line can have, more
  than 10,000 cases.
- `r/proofgrid` (7 tests). Setting the table (once only), accepted and refused claims, the half-board
  cap, `MarkLine`, `Propose` and its refusals, the per-address quota, and every page.

## Measured cost

Measured on a local `gnodev` node with the same code. Deploying the realm and setting
the table on Onyx stored 146,428 bytes in total, the same as the local run.

| Action | Gas | New storage |
| --- | --- | --- |
| Deploying the realm | about 65 million | about 48 KB |
| `SetTable`, six boards from 5 × 5 to 15 × 15 | about 204 million | about 99 KB |
| `Mark`, one cell | about 7.3 to 8.7 million | 865 bytes on an address's first move on a board |
| `MarkLine`, 15 cells | about 8.5 million | |
| A refused claim | about 5.2 to 6.0 million | none |
| `Propose`, 20 × 20 | about 121 million | about 27 KB |

## Known limits, stated plainly

- **Nothing here is secret.** The clues are public, so anyone can compute the full answer
  off-chain. Proofgrid is a cooperative table, not a race with a hidden solution. The
  half-board cap is what makes finishing a board a shared act.
- **The cap is per address.** One person with two addresses can finish a board alone.
  The realm does not try to detect that.
- **Only puzzles solvable by line logic are accepted.** Puzzles that need look-ahead or
  guessing are valid nonograms, but the realm refuses them on purpose, so that every cell
  on every board has a proof a person can follow.
- **Realm paths are permanent.** A fix means a new path, and the boards do not move.
  That is why the realm lives at `/v2`: the first upload laid out the starter boards in
  `init` and was never enabled on Onyx, so that work moved into `SetTable`.
- **Row clues can wrap on narrow screens.** gnoweb breaks table cells freely; on a
  desktop-width window boards up to 15 × 15 stay on one line.

## Layout

```
p/nonogram/   the logic package and its tests
r/proofgrid/  the realm: proofgrid.gno (state and rules), render.gno (pages),
              seed.gno (the six boards the table starts with), tests
```

## Running it locally

```sh
gnodev local -paths gno.land/r/g1eufpen5hhw5s952xvlz7syum8z3jsppnsak8at/proofgrid/v2 .
```

Then open the gnoweb address it prints. The table starts empty; the front page shows a
*Set the table* link that prepares the one `SetTable` call.
