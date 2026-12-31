# Core density versus core radius · December 28, 2026

[Dashboard](../../README.md) · [Core timing and circular speeds](nori-scaling.md) · [Isolated settings](../2026-12-26/isolated-settings.md)

**The 1M runs reproduce the approximate scale of maximum core expansion and contract with a log slope near −2.2.** The earlier discrepancy in the radius of peak circular speed concerns a different part of the halo. These four trajectories test a single initial halo at σ/m = 30 cm²/g. We still need to vary the scattering strength and halo structure to test universality.

![NORI core density against half-density radius during expansion and contraction. Applying a common central aperture brings simulated and fluid radii closer at fixed density.](nori-core-relation.png)

## Which radius enters the relation?

Following [Outmezguine et al. (2023), Fig. 1 and §3](https://arxiv.org/pdf/2204.06568#page=4), we define the core radius by **ρ(r<sub>core</sub>) = ρc/2**, using the local density in a shell. Both axes use the initial NFW scales, rₛ = 3.476 kpc and ρₛ = 1.105 × 10⁷ M☉ kpc⁻³. We use the [NORI §4.3](https://arxiv.org/html/2610.37768v1#S4.SS3) central density estimator. Its typical aperture radius is only 42% of the half-density radius during the fit.

The green star marks the published maximum-core reference. The dashed line shows a slope of −2.19 through that point as a guide. [The self-similar argument](https://arxiv.org/pdf/2204.06568#page=7) applies to contraction in the long-mean-free-path regime. The normalization at maximum expansion is approximate. Open gray points trace early expansion. The two branches can have different radii at the same density.

## Measurements

The first three numerical columns are medians of six outputs per run from 4 to 6 Gyr, around the [NORI reference minimum](https://arxiv.org/html/2610.37768v1#S6). The velocity is the central one-dimensional dispersion divided by the initial NFW peak circular speed.

| Softening and IC seed | r<sub>core</sub>/rₛ | ρc/ρₛ | σ₁D,c/Vmax,0 | Contraction slope | Outputs in fit |
| --- | ---: | ---: | ---: | ---: | ---: |
| Published reference | ≈0.45 | ≈2.4 | ≈0.64 | ≈−2.19 | — |
| 26.26 pc · 42 | 0.454 | 2.33 | 0.637 | −2.22 ± 0.03 | 75 |
| 26.26 pc · 43 | 0.446 | 2.37 | 0.642 | −2.26 ± 0.03 | 84 |
| 52.53 pc · 42 | 0.449 | 2.36 | 0.642 | −2.27 ± 0.04 | 93 |
| 52.53 pc · 43 | 0.443 | 2.39 | 0.639 | −2.25 ± 0.04 | 81 |

We fitted log density against log radius separately per trajectory, allowing the intercept to vary. Large symbols show medians in six equally spaced log-density bins from 5 to 50 times ρₛ. Equal bin weights limit the influence of the higher output cadence at late times. The 333 outputs are correlated. The slope uncertainties come from resampling the outputs of each run. Resampling blocks of 5 or 10 neighboring outputs gives 0.03–0.04 as well. The ranges describe the four runs, with only two independent IC seeds.

The [central Knudsen number from AREPO-2 Eq. 47](https://arxiv.org/html/2607.05504v1) spans 1.65–5.84 over this interval. Restricting the calculation to 4–14 times ρₛ with four bins and Kn above 3 gives slopes from −2.21 to −2.29. The [short-mean-free-path transition](https://arxiv.org/pdf/2312.09296#page=7) limits extrapolation to deep collapse.

## Checking the density measurement

The right panel gives the radius offset relative to our saved Cκ = 0.80 fluid calculation. First we used its innermost cell to estimate the central density. Then we averaged the fluid density inside the exact central radius chosen by NORI at each output, matched the same enclosed density on the contracting branch, and applied the same shell measurement to both profiles. The pooled median offset falls from **+7.0% to +2.5%**. Repeating the matched measurement with 620 fluid shells gives +2.55%, compared with +2.49% for 310 shells. This is a measurement check. No conductivity was fitted.

Each right-panel symbol represents a run median within a bin. Circles and triangles identify seeds 42 and 43. Filled and open symbols indicate 26.26 and 52.53 pc. Lines show the median across runs and shading spans their range.

We discarded central estimates at their count floor or inside 2.8 ε or the median scattering smoothing length. We interpolated the half-density crossing in 0.10 dex shells, requiring at least 100 particles and a resolved inner shell boundary. Widening the shells to 0.16 dex gives slopes from −2.24 to −2.27. Pooling neighboring shells to enforce a decreasing density gives −2.22 to −2.26.

**Next check.** Repeat at 2M, first at fixed 26.26 pc and then at 13.13 pc. Compare the proposed 10.06 and 30 cm²/g runs directly in this plane, keeping expansion and contraction separate. A shared path with different crossing times would isolate a change in the rate of evolution. [The two cross sections are now compared](../2026-12-31/README.md).
