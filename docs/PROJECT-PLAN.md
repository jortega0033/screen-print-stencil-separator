# Screen Print Stencil Separator

Phase 1 of [the program](https://github.com/jortega0033/screen-print-stencil-separator/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Cut the fewest expensive screens | Select compatible layers using the entered screen costs | The worked job uses two screens at cost two |
| Understand what each screen adds | Show the exact stencil mask, edges and composited color | Every output cell is independently replayed |
| Reuse the same setup on a repeat job | Save and export checked layers with palette revision | Offline restart reproduces the same layers and score |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite saves immutable source revisions and checked results with a versioned export.

Phase 1 uses rectangular indexed-color images up to 12 by 12 cells, one substrate and up to five inks in a fixed order. The shop enters its own color transitions and exact costs. Each screen applies one ink at most once per cell.

### Core method

1. Apply each permitted subsequence of the fixed ink order to the entered substrate color. Use the transition table on current color and ink. A missing transition makes that stack illegal. Group legal bit masks by the color they end on.
2. Enumerate permitted active ink subsets in increasing total positive setup cost. Filter each cell domain to masks contained in that subset. For a selected cell mask, charge one edge per ink bit that differs from its orthogonal neighbor. An outer neighbor is empty.
3. Search the cell domains jointly. Maintain incurred edge penalties and a lower bound from the minimum possible penalty of each unresolved edge given its endpoint domains. Prune only strictly worse bounds for exact ties. Keep the least setup cost, then lowest perimeter, then sorted active IDs and row-major cell masks.
4. Replay color transitions, active ink union and perimeter from the returned stencil grids in a separate verifier. Independently enumerate cell stacks on tiny images without domain pruning. Distinguish an exhausted search from a cap.

### Data contracts

- A job declares the substrate, ordered ink IDs, positive integer screen costs, a partial transition table and a rectangular grid of color keys.
- A result carries one bit grid per ink, exact setup cost, perimeter in cell edges, source ID and proof completion state. Missing target colors identify source cells.
- Store color keys separately from preview swatches. Swatches improve the browser preview but play no part in the solver.

### Local workflow and failure boundaries

Open the two-cell print, inspect the two stencils and export the checked masks. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. SS-Tiny is a single row of two cells with target colors R and G. The substrate is W. Ink R alone maps W to R and ink G alone maps W to G, each at setup cost one. Both screens are forced and each isolated stencil cell has four edges. The objective is (2, 8).
2. For a two-cell row with both target cells R, two candidate inks can each yield R at the same setup cost. Check a single two-cell stencil with six edges and stable ink ID, and independently reject a forged score of seven.
3. SS-Large has a 12 by 12 grid. Its 6 by 6 quadrants from top left clockwise are colors 6, 5, 3 and 4. Set substrate key 7. The entered transitions for inks R, G, B, S and A apply bitwise AND with 6, 5, 3, 4 and 2, respectively. All setup costs are one. Pure target colors force R, G and B. Color 4 uses R and G. R has perimeter 36, G 48 and B 24. The exact optimum is (3, 108).

Match exact setup cost and stencil perimeter on 300 exhaustive small images. The two-cell worked job costs two and has eight edges.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/screen-print-stencil-separator/issues/1) lists the finish line. Estimated effort is 82 engineer hours.

1. Match exact setup cost and stencil perimeter on 300 exhaustive small images. The two-cell worked job costs two and has eight edges.
2. Recompose each checked result independently and reject a corrupt cell or perimeter. Finish the pinned 12 by 12 case at cost three and perimeter 108 within 60 seconds on the recorded CPU.
3. Save the worked job in offline Chrome. Restart and export the same stencil masks and palette hash.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 SS-01 Define source grids and ink transitions | The current scaffold | 13 |
| 2 | #3 SS-02 Build legal ink stacks for each color | #2 SS-01 | 13 |
| 3 | #4 SS-03 Find the exact lowest-cost stencil set | #3 SS-02 | 16 |
| 4 | #5 SS-04 Verify recomposition and compare exhaustive images | #2 SS-01 | 14 |
| 5 | #6 SS-05 Build palette entry and layer review | #4 SS-03, #5 SS-04 | 13 |
| 6 | #7 SS-06 Save and replay checked separations | #5 SS-04, #6 SS-05 | 13 |

SS-02 applies input contracts from SS-01. SS-04 can build the independent checker from the same contracts. SS-03 uses masks from SS-02 and its result is compared in SS-04.
