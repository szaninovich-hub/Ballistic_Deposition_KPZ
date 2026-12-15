# Convergence of ballistic deposition to the directed landscape

**TODO: Author One, Author Two, Author Three**

*Preprint, 2026. arXiv: TODO (not yet posted).*

> **Note on formal verification.** The results of this paper have **not yet
> been formalized** in a proof assistant. A Lean 4 formalization is planned
> and will be developed in the [`lean/`](lean/) directory. See
> [`ReadMeLean.md`](ReadMeLean.md) for its current status.

This repository contains the LaTeX source of the paper (`paper/`) and will
host its Lean formalization (`lean/`) once that work begins.

## Abstract

TODO: Paste the abstract of the paper here.

## Background

Ballistic deposition is a random growth model introduced by Vold [Vol59] to
study the formation of sediments. In its simplest one-dimensional form, the
substrate is $\mathbb{Z}$ and each column $x \in \mathbb{Z}$ carries an
independent Poisson clock of rate one. When the clock at $x$ rings, a particle
falls vertically onto column $x$ and sticks at the first point where it
touches the existing aggregate, either the top of its own column or the side
of a neighbouring one. The height function is thereby updated as

$$
h(x) \longmapsto \max\{\, h(x-1),\; h(x) + 1,\; h(x+1) \,\}.
$$

Ballistic deposition has long been expected to belong to the
Kardar–Parisi–Zhang (KPZ) universality class [KPZ86]. Its scaling limit
should therefore be described by the directed landscape constructed by
Dauvergne, Ortmann and Virág [DOV22], the conjectured universal limit of
models in that class.

TODO: One paragraph placing the paper in the literature (previous results on
ballistic deposition and on convergence of other models to the directed
landscape).

## Main results

TODO: State the main results precisely, with the scaling and the topology in
which convergence holds, and indicate where each appears in the paper.

**Theorem 1.1** (informal). TODO: Under the KPZ scaling, the height function
of ballistic deposition converges to the directed landscape.

**Theorem 1.2** (informal). TODO.

TODO: A short paragraph on the strategy of the proof and the main new ideas.

## Repository contents

| Path | Contents |
| --- | --- |
| [`paper/`](paper/) | LaTeX source of the paper (`main.tex`, `references.bib`, `figures/`). |
| [`lean/`](lean/) | Reserved for the Lean 4 formalization. Currently empty. |
| [`ReadMeLean.md`](ReadMeLean.md) | Status and plans for the Lean formalization. |

To compile the paper with a standard TeX distribution:

```sh
cd paper
latexmk -pdf main.tex
```

## Citation

TODO: Replace with the final reference once the preprint is posted.

```bibtex
@misc{TODO2026ballistic,
  author = {TODO},
  title  = {TODO: Title of the paper},
  year   = {2026},
  note   = {Preprint}
}
```

## References

- **[DOV22]** D. Dauvergne, J. Ortmann and B. Virág. The directed landscape.
  *Acta Mathematica* 229 (2022), no. 2, 201–285.
- **[KPZ86]** M. Kardar, G. Parisi and Y.-C. Zhang. Dynamic scaling of
  growing interfaces. *Physical Review Letters* 56 (1986), 889–892.
- **[Vol59]** M. J. Vold. A numerical approach to the problem of sediment
  volume. *Journal of Colloid Science* 14 (1959), 168–174.
