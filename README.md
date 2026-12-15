# KPZ Universality for Ballistic Deposition and Convergence to the Directed Landscape

**TODO: Authors**

*Working draft, December 2026. arXiv: not yet posted.*

> **Note on formal verification.** The results of this paper have **not yet
> been formalized** in a proof assistant. A Lean 4 formalization is planned
> and will be developed in the [`lean/`](lean/) directory. See
> [`ReadMeLean.md`](ReadMeLean.md) for its current status.

This project was directed by Pablo Groisman, Alejandro F. Ramírez,
Santiago Saglietti and Sebastián Zaninovich.

This repository contains the
[paper](paper/Universality_ballistic_deposition.pdf) and will host its Lean
formalization (`lean/`) once that work begins.

## Abstract

We study the continuous-time ballistic deposition model on $\mathbb{Z}$ in
which a particle attaches to the side of a taller neighboring column or lands
on top of its own column. We prove convergence of the rescaled point-to-point
reward field, jointly in both space-time endpoints, to the directed landscape.
The convergence is locally uniform at positive durations and holds along any
deterministic sequence of directions in an interior compact, including the
vertical. The height and transverse scales are determined by the curvature of
the speed and the asymptotic variance of stationary height differences. We
construct the stationary gradients, prove a spatial Brownian limit and obtain
strict curvature without a regularity hypothesis on the shape. The estimates
first use scales defined by differences of characteristic speeds. To identify
the field we compare the effect of short time intervals on Brownian data and
then recover joint transitions using the stationary horizon. Consequences
include the GOE and GUE Tracy–Widom limits for flat and seed data, the
Baik–Rains limit at equilibrium, precise variance asymptotics, and
approximation of geodesics by discrete optimizers.

**Keywords:** random growth · last passage percolation · stationary
gradients · KPZ fixed point · directed landscape

## The model

Each site $i \in \mathbb{Z}$ carries an independent rate-one Poisson clock.
When the clock at $i$ rings, only the height at $i$ changes, according to

$$
h_i \longleftarrow \max\{\, h_{i-1},\; h_i + 1,\; h_{i+1} \,\}.
$$

The falling particle either lands on top of its own column or attaches to the
side of a taller neighbor. A single update can therefore fill an arbitrarily
large height gap.

The model has a last-passage description. A path uses a finite list of
Poisson marks: at a mark it may stay at the marked site and earn one unit, or
jump to that site from a neighbor and earn zero. Unlike in corner growth, a
path may return to a column and use the same clock on both sides of an
excursion. Let $H_{a,b}(i,j)$ be the largest reward of a path from $(i,a)$ to
$(j,b)$. Then the height at time $b$ from an initial profile $f$ at time $a$ is
$\max_i \{ f_i + H_{a,b}(i,j) \}$.

## Main results

The paper shows that the interface has the fluctuation and correlation
scales of the Kardar–Parisi–Zhang class [KPZ86], and identifies the scaling
limit of the field that propagates all initial heights in a common clock
environment.

Write $v(r) = \lim_{S\to\infty} S^{-1}\,\mathbb{E}\,h^r_0(S)$ for the speed
of growth from the initial line $h^r_i(0) = -ri$, and
$g(c) = \inf_r \{ v(r) - rc \}$ for the shape.

**Theorem A (shape and equilibrium).** The seed height satisfies
$S^{-1} H^+_{0,S}(0, \lfloor cS \rfloor) \to g(c)$ in every moment norm for
$|c| < 1$. The shape $g$ is strictly concave and locally $C^{2,\delta}$ on
$(-1,1)$, and $a(r) = v''(r) > 0$ on the interior price interval. In each
direction $c$, the functional "flux minus $c$ times mean gradient" has a
unique minimizer among stationary gradient laws. That minimizer $\nu^r$ is
integer valued, can be realized as a function of the past clocks, and these
realizations are ordered in the price $r$.

**Theorem B (compressibility).** At equilibrium $\nu^r$, the static
compressibility $\chi(r) = \lim_n n^{-1}\,\mathrm{Var}(h_n - h_0)$ is finite,
strictly positive and locally Hölder continuous. Under diffusive scaling, the
stationary height profile converges to a two-sided Brownian motion with
variance $\chi(r)$ per unit length.

**Theorem C (convergence to the directed landscape).** Set

$$
\sigma(r) = \bigl(a(r)\,\chi(r)^2/2\bigr)^{1/3}, \qquad
\ell(r) = \bigl(2\,a(r)^2\,\chi(r)\bigr)^{1/3},
$$

and rescale heights by $D_S = \sigma(r) S^{1/3}$ and space by
$L_S = \ell(r) S^{2/3}$ around the characteristic direction $c = v'(r)$.
Along any deterministic sequence $S \to \infty$, with $r$ in an interior
compact, the rescaled four-parameter reward field converges in law to the
directed landscape $\mathcal{L}$ of Dauvergne, Ortmann and Virág [DOV22],
locally uniformly on $\{(x,s;y,t) : s < t\}$. The convergence can be
realized almost surely and in every moment norm in a coupling across scales.

**Theorem D (three growth laws).** In one common environment, the rescaled
heights from a seed, from a line and from equilibrium converge to
$\mathcal{L}(0,0;y,t)$, $\max_x \mathcal{L}(x,0;y,t)$ and
$\max_x \{\beta(x) + \mathcal{L}(x,0;y,t)\}$, with $\beta$ an independent
two-sided Brownian motion of variance two. The one-point limits are the GUE
Tracy–Widom law, $2^{-2/3}$ times the GOE Tracy–Widom law, and the
Baik–Rains law, with matching asymptotics for means and variances. For
instance, from flat initial data,

$$
\frac{h_0(S) - S\,v(0)}{\sigma(0)\,S^{1/3}} \Longrightarrow 2^{-2/3} G_1,
\qquad
\frac{\mathrm{Var}\,h_0(S)}{S^{2/3}} \longrightarrow 2^{-4/3}\,\sigma(0)^2\,\mathrm{Var}\,G_1,
$$

where $G_1$ has the GOE Tracy–Widom law.

**Theorem E (paths and the transverse exponent).** Near-optimal discrete
paths are precompact, and every limit is a geodesic of $\mathcal{L}$.
Conversely, every landscape geodesic is approximated by discrete optimizers.
Limiting geodesics are almost surely unique for deterministic endpoints.
Optimizers have transversal fluctuations of order $S^{2/3}$, with variance of
order $S^{4/3}$ at interior times.

The precise statements are on pp. 2–4 of the
[paper](paper/Universality_ballistic_deposition.pdf).

## Relation to previous work

For this growth rule, Seppäläinen [Sep00] proved a law of large numbers with
a deterministic concave shape. Chatterjee [Cha23a] proved the existence of a
translation-invariant stationary gradient distribution. For flat growth,
Penrose [Pen08] gave a logarithmic lower bound on the variance, Sudijono
[Sud26] a linear upper bound, and Chatterjee [Cha23b] an $S/\log S$ bound for
a discrete-time variant. Groisman, Ramírez, Saglietti and Zaninovich [GRSZ25]
obtained GUE fluctuations near the axis for a one-sided version of the model,
in which paths visit columns in increasing order.

The present work selects the stationary measure in each direction by a
variational principle and proves uniqueness. It also establishes the full
KPZ scaling limit of the two-sided model. The identification of the limit
builds on the characterization of the directed landscape by Dauvergne and
Zhang [DZ25] and uses the stationary horizon [BSS24].

## Strategy of the proof

The paper is organized in seven parts.

1. **Shape and stationary gradients** (§§1–4): concentration,
   differentiability of the shape, construction of the stationary gradients
   and exclusion of facets reaching the fronts.
2. **Spatial increments and contacts** (§§5–13): estimates on height
   differences, culminating in square-root spatial fluctuations.
3. **Intrinsic scales and random geometry** (§§14–22): fluctuation bounds in
   scales defined by differences of characteristic speeds, before any
   curvature is known; tightness in all four coordinates; coalescence.
4. **Local changes around a separation** (§§23–31): local modifications of
   the clocks near the separation point of two groups of paths.
5. **Response, compressibility and curvature** (§§32–40): a response estimate
   uniform in the terminal data, the Brownian limit of stationary profiles,
   strict curvature and identification of the scaling constants.
6. **Identification of the limit** (§§41–48): comparison with the directed
   landscape through short time intervals acting on Brownian data, then
   recovery of the joint law through the stationary horizon.
7. **Profiles, geodesics and height laws** (§§49–51): consequences for growth
   from a seed, a line and equilibrium, approximation of geodesics, and the
   Tracy–Widom and Baik–Rains limits.

| Theorem | Proved in |
| --- | --- |
| A | (1.8), Propositions 1.2, 2.1, 3.1, 4.2, 9.1 and Theorem 38.1 |
| B | Theorems 36.1 and 37.1 |
| C | Theorems 19.1, 48.2 and 49.1 |
| D | Theorem 49.1, Corollary 51.1 and (51.3) |
| E | Theorems 20.2 and 50.1, Corollary 22.2, §49.4 and (40.2) |

## Repository contents

| Path | Contents |
| --- | --- |
| [`paper/Universality_ballistic_deposition.pdf`](paper/Universality_ballistic_deposition.pdf) | The paper (working draft, December 2026). |
| [`lean/`](lean/) | Reserved for the Lean 4 formalization. Currently empty. |
| [`ReadMeLean.md`](ReadMeLean.md) | Status of the Lean formalization. |
| [`CITATION.cff`](CITATION.cff) | Citation metadata. |

## Citation

TODO: Replace with the final reference once the preprint is posted.

```bibtex
@misc{TODO2026ballistic,
  author = {TODO},
  title  = {{KPZ} Universality for Ballistic Deposition and Convergence to the Directed Landscape},
  year   = {2026},
  note   = {Working draft}
}
```

## References

- **[BSS24]** O. Busani, T. Seppäläinen and E. Sorensen. The stationary
  horizon and semi-infinite geodesics in the directed landscape. *Ann.
  Probab.* 52 (2024), 1–66.
- **[Cha23a]** S. Chatterjee. Existence of stationary ballistic deposition on
  the infinite lattice. *Random Structures Algorithms* 62 (2023), 600–622.
- **[Cha23b]** S. Chatterjee. Superconcentration in surface growth. *Random
  Structures Algorithms* 62 (2023), 304–334.
- **[DOV22]** D. Dauvergne, J. Ortmann and B. Virág. The directed landscape.
  *Acta Math.* 229 (2022), 201–285.
- **[DZ25]** D. Dauvergne and L. Zhang. Characterization of the directed
  landscape from the KPZ fixed point. arXiv:2412.13032, 2025.
- **[GRSZ25]** P. Groisman, A. F. Ramírez, S. Saglietti and S. Zaninovich.
  GUE fluctuations near the axis in one-sided ballistic deposition.
  arXiv:2504.15837, 2025.
- **[KPZ86]** M. Kardar, G. Parisi and Y.-C. Zhang. Dynamic scaling of
  growing interfaces. *Phys. Rev. Lett.* 56 (1986), 889–892.
- **[Pen08]** M. D. Penrose. Growth and roughness of the interface for
  ballistic deposition. *J. Stat. Phys.* 131 (2008), 247–268.
- **[Sep00]** T. Seppäläinen. Strong law of large numbers for the interface
  in ballistic deposition. *Ann. Inst. H. Poincaré Probab. Statist.* 36
  (2000), 691–736.
- **[Sud26]** T. Sudijono. A linear variance bound for ballistic deposition.
  arXiv:2609.24056, 2026.

The full bibliography is in the paper.
