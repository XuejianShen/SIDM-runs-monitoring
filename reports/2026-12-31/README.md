# Isolated halo at two cross sections

31 December 2026 · [Dashboard](../../README.md) · [Core density and radius at 30 cm²/g](../2026-12-28/nori-core-relation.md) · [Isolated settings](../2026-12-26/isolated-settings.md) · [Parameter tables](../2026-12-26/parameter-tables.md)

**A smaller cross section slows the contraction and leaves its path unchanged.** We repeated the 1M halo at 10.06 cm²/g and compared it with the runs at 30 cm²/g. At the same central density the core radius agrees to about 1%. Each stage arrives 3–4% sooner than it would if the rate were exactly proportional to the cross section.

![Left: core radius against central density for both cross sections, with differences of a few per cent or less. Right: the ratio of ages at equal density, between 2.84 and 2.91, below the value of 2.98 for exact inverse scaling.](cross-section.png)

## Runs

All runs start from the same two realizations of a 10¹⁰ M☉ NFW halo.

| Setting | Existing runs | New runs |
| --- | --- | --- |
| Cross section | 30 cm²/g | 10.06 cm²/g |
| Time-step accuracy η | 0.005 | 0.005 and 0.001 |
| Realizations (seeds) | 42 and 43 | 42 and 43 |
| Particles inside R₂₀₀ | 10⁶ | 10⁶ |
| Plummer-equivalent softening | 26.26 pc | 26.26 pc |
| Gravity | Quadrupoles, α = 0.0025 | Same |
| Scattering | Elastic, isotropic, 32 ± 5 neighbors, C_SIDM = 0.1 | Same |

## Comparison at equal central density

The core radius is where the local density falls to half its central value, [as before](../2026-12-28/nori-core-relation.md#which-radius-enters-the-relation). Offsets are averages over 5–50 ρₛ, relative to the 30 cm²/g run with the same seed.

| 10.06 against 30 cm²/g | η = 0.005, seeds 42 / 43 | η = 0.001, seeds 42 / 43 |
| --- | ---: | ---: |
| Core radius | +0.3 ± 0.7% / +0.6 ± 0.5% | −0.8 ± 0.6% / +1.1 ± 0.6% |
| Vmax | +0.1% / +0.1% | +0.2% / +0.1% |
| Radius of Vmax | +0.6% / −0.6% | −0.2% / −0.4% |
| Log slope of density against radius (−2.22 / −2.26 at 30 cm²/g) | −2.30 / −2.27 | −2.21 / −2.32 |
| Ratio of ages (2.98 for exact inverse scaling) | 2.88 / 2.84 | 2.88 / 2.89 |

**Size of the other effects.** The two seeds differ by 0.5–1.1% in radius. The shorter time step changes the radius by −1.1% and +0.5%. The offsets between the two cross sections are no larger.

**Rate.** At 30 cm²/g the core is closer to the short-mean-free-path regime, so its heat flow grows less than in proportion to the cross section. The gray line in the figure estimates this from the [formula of Balberg et al. (2002)](https://arxiv.org/abs/astro-ph/0110561) and the measured central Knudsen numbers. It predicts 2–4% and uses only central values, so it is a rough check.

**Higher densities.** The paths agree within about 2% up to 240 ρₛ. Beyond that each run has only three to seven outputs, too few for a conclusion.

**Energy** changed by at most 1.5 × 10⁻⁴ in every run.

## Limits

- One halo structure and two seeds. A universal path needs other concentrations and masses.
- No run with the shorter time step at 30 cm²/g.
- This is a test at modest resolution and not a reference calculation. For comparison, the [NORI reference solution](https://arxiv.org/html/2610.37768v1#S6) at 30 cm²/g has 10⁸ particles inside R₂₀₀.
