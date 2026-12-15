# Lean formalization

> **There is currently no Lean formalization of the results of this paper.**
> No definitions, statements or proofs have been formalized yet. The
> [`lean/`](lean/) directory is empty and is reserved for this work.

## Status

We intend to begin a formalization of the paper in Lean 4, building on the
Mathlib library, in the near future. Until then, the paper should be read as
a conventional, human-refereed mathematical text: none of its results have
been machine-checked.

This file will be updated as the formalization progresses.

## Planned scope

The formalization is expected to proceed in the following order:

1. **The model.** A definition of ballistic deposition on $\mathbb{Z}$ driven
   by independent Poisson clocks, together with its height function.
2. **The limiting object.** The definitions needed to state convergence to
   the directed landscape.
3. **The main statement.** A Lean statement of the main theorem of the paper,
   written so that it can be read and checked independently of its proof.
4. **The proof.** A formal proof of the main theorem, with any departures
   from the printed argument recorded explicitly.

The order and scope may change as the work develops, in particular depending
on which results from probability theory are already available in Mathlib.

## Contact

Comments and expressions of interest in contributing are welcome.
TODO: contact email.
