# Screen Print Stencil Separator

Ink and stencil planning for independent screen printers. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8879/ in Chrome.

    python -m screen_print_stencil_separator serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build a checked stencil separator from an entered overprint palette, then extend it with registration offsets, larger grids and reusable screen jobs.

**Score.** Count wrong objective scores, wrong recomposed pixels and invalid stencil edges against independent checks. Target zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Separate an indexed image into minimum-cost checked stencils. Match exact setup cost and stencil perimeter on 300 exhaustive small images. The two-cell worked job costs two and has eight edges. | 82 | [#1](https://github.com/jortega0033/screen-print-stencil-separator/issues/1) |
| 2 | Registration offsets. Sixty hand-checked shifted designs match recomposed masks. | 89 | [#9](https://github.com/jortega0033/screen-print-stencil-separator/issues/9) |
| 3 | Larger tiled designs. Eighty split designs match the exact seam cost. | 91 | [#10](https://github.com/jortega0033/screen-print-stencil-separator/issues/10) |
| 4 | Reusable screen reuse. Fifty hand-scored job groups match expected reuse cost. | 87 | [#11](https://github.com/jortega0033/screen-print-stencil-separator/issues/11) |
| 5 | Palette sensitivity maps. Seventy paired jobs reproduce the explainable score changes. | 88 | [#12](https://github.com/jortega0033/screen-print-stencil-separator/issues/12) |
| 6 | Portable press sheets. Thirty checked press bundles replay every layer locally. | 90 | [#13](https://github.com/jortega0033/screen-print-stencil-separator/issues/13) |

Phase 1 is estimated at 82 engineer hours. The full program is estimated at 527 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/screen-print-stencil-separator/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
