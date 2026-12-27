# NORI profiles and LMC parent preparation

**26 December 2026 · 18:03 CST** · [Overview](../../README.md) · [Run report](README.md) · [Review](review.md)

## How does the isolated halo differ from the fluid prediction?

At a common average density of 6 × 10⁸ M☉ kpc⁻³ inside 0.5 kpc, the largest measured local density difference occurs just outside the aperture. The one-dimensional velocity dispersion there shows a much smaller difference. We compare two NORI realizations with N₂₀₀ = 10⁶ and ε = 26.26 pc to the 310-shell fluid calculation with Cκ = 0.80. The halo mass is 10¹⁰ M☉ and σ/m = 30 cm²/g. [Simulation and solver settings](isolated-settings.md)

| Diagnostic at the later rising crossing | Fluid | NORI seed 42 | NORI seed 43 |
| --- | ---: | ---: | ---: |
| Time (Gyr) | 31.471 | 30.499 | 30.800 |
| Density at 0.5–0.75 kpc (10⁸ M☉ kpc⁻³) | 1.0826 | 1.3702 | 1.3682 |
| Mass enclosed by 0.75 kpc (10⁸ M☉) | 4.4878 | 4.8455 | 4.8430 |
| One-dimensional dispersion at 0.5–0.75 kpc (km/s) | 31.68 | 32.58 | 32.42 |

![NORI and fluid calculations compared at common enclosed mass. Varying conductivity moves the crossing time while the local density changes little. Reducing gravitational softening changes the NORI excess.](matched-structure.png)

**Reading the figure.** Panels a, c and d use the 1M runs with 26.26 pc softening. Panel b follows the seed labels across particle counts and softenings. Each point in the bottom panels is a physical shell at its geometric midpoint. Differences use the common fluid reference. The mass inside 0.5 kpc is fixed by construction, so the 7.9–8.0% mass excess within 0.75 kpc follows directly from the 26.4–26.6% shell density excess.

**Independent velocity information.** We measured the trace of the velocity covariance divided by three, subtracting the mean velocity in each shell. The fluid equivalent is the integral of pressure divided by the shell mass. We interpolated variances to the same rising crossing and took square roots. NORI has a 2.35–2.86% higher dispersion in the comparison shell. Initially the absolute differences for the 1M cases were below 1.2% in density and 0.8% in dispersion.

**Scope of the result.** From Cκ = 0.70 to 0.85 the fluid crossing time changes by 6.33 Gyr and the shell density by less than 0.6%. Halving ε at 1M changes the measured density excess by 3.9–5.5 percentage points. With only two seeds and remaining force sensitivity, a new calibration would be premature. This fixed-aperture comparison complements the core evolution tests in [AREPO-2, Appendix B.2](https://arxiv.org/html/2607.05504v1) and [NORI, Sections 4–6](https://arxiv.org/html/2610.37768v1). The fluid calculation uses [GravothermalSIDM](https://github.com/kboddy/GravothermalSIDM) with a local implicit heat step.

**Next paper check.** Four 2M trajectories are queued. Compare 1M to 2M at 26.26 pc, then 26.26 to 13.13 pc at 2M. Repeat at the earlier rising crossing and when matching only the 0.2–0.5 kpc shell. The 2M points are absent from this figure.

## Cosmological work prepared for review

| Case | Inputs and settings | Status |
| --- | --- | --- |
| Independent LMC parent | MUSIC seed 726031, 512³, 35.41 cMpc, z = 99, 2LPT, Ωₘ = 0.3146, h = 0.6737, DM only | IC validated, 13.109 million M☉ per particle. About 7,630 particles in a 10¹¹ M☉ host |
| Parent evolution | AREPO-2 CDM, PMGRID = 512, column FFT, η = 0.012, α = 0.0025, ε = 1.165 ckpc/h capped at 865 proper pc, FoF and SUBFIND | Independent 128³ integration passed. Full parent staged for 8 nodes |
| L14 timing | 8 and 16 SPR nodes, 56 ranks per node, 1,800 MB per rank, 8 domains and top-node factor 3, 20 pc cap, CDM and SIDM at 30 cm²/g | Input checks passed. Measure the same expansion interval after warmup |

The timing jobs each start from the original Early IC and separately from the evolved Early CDM snapshot at z ≈ 0.334. Enabling SIDM in the latter tests computational load only. The three new jobs were staged at this check. Late L14 CDM was running at z ≈ 0.214 with its current continuation queued.

The new box permits 3,200 M☉ at L13 and **400 M☉ at L14**. These projections apply to the LMC search. The classical Early and Late targets retain the [L15 proposal](cosmology-settings.md) of 202 M☉. Select LMC hosts only after tracing their assembly and measuring the refined volumes.
