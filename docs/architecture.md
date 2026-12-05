# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `screen_print_stencil_separator/server.py` | SS-01 | Loopback entry point and static resource allowlist. |
| `screen_print_stencil_separator/contracts.py` | SS-01 | Define source grids and ink transitions. |
| `screen_print_stencil_separator/stacks.py` | SS-02 | Build legal ink stacks for each color. |
| `screen_print_stencil_separator/search.py` | SS-03 | Find the exact lowest-cost stencil set. |
| `screen_print_stencil_separator/reference.py` | SS-04 | Verify recomposition and compare exhaustive images. |
| `screen_print_stencil_separator/browser.py` | SS-05 | Build palette entry and layer review. |
| `screen_print_stencil_separator/verification.py` | SS-06 | Save and replay checked separations. |

Color composition and geometry have separate contracts. The independent verifier counts edges directly from the exported masks.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
