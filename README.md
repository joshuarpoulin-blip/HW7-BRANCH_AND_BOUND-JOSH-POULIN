# Branch-and-Bound Explorer

Interactive demonstration of Branch-and-Bound for a two-variable integer program:

    max z = 8x1 + 11x2
    s.t.  5x1 + 7x2 <= 40
          4x1 + 2x2 <= 24
          x1, x2 >= 0, integer

**Live app:** https://joshuarpoulin-blip.github.io/HW7-BRANCH_AND_BOUND-JOSH-POULIN/

## Results (best bound first, most fractional)

| | |
|---|---|
| LP relaxation | x1 = 44/9, x2 = 20/9, z = 572/9 ≈ 63.556 |
| Integer optimum | x1 = 1, x2 = 5, z = 63 |
| Explored nodes | 11 |

## Features

- LP relaxation with a table of corner points
- Step forward, step back, auto-play and run to end
- Search tree generated from the algorithm's output
- Node inspector with branching constraints, pruning reason and feasible-region graph
- Choice of node selection (best bound, depth first, breadth first) and branching variable
- Editable problem data (nonnegative constraint data, two constraints, two variables)

## Implementation

Everything is in `index.html` (HTML, CSS, JavaScript, no external libraries).
Both the LP solver (vertex enumeration) and Branch-and-Bound are written from scratch.

## Run locally

Open `index.html` in a browser.

## Development

Built with assistance from Claude (Anthropic).
