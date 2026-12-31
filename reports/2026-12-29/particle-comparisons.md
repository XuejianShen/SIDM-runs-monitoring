# Particle comparisons with Fischer Q and SIDM Concerto

29 December 2026 · [Dashboard](../../README.md) · [Data and checks](public-simulations.md) · [NORI settings](../2026-12-26/isolated-settings.md) · [AREPO-2 settings](../2026-12-26/cosmology-settings.md) · [Parameters](../2026-12-26/parameter-tables.md)

**The isolated halos follow similar core trajectories at different rates.** At a late stage of contraction, both particle codes give higher densities just outside the comparison aperture than their respective gravothermal models. The discrepancy persists across four conductivity choices. The two cosmological neighbors show opposite responses to GroupSIDM, with significant limits from heavier particles.

## Isolated halos

![The scaled contraction times separate while the half-density radii track one another across a wide range of central densities.](particle-core-scaling.png)

We measured all **1,407 NORI outputs** and **52 Fischer Q outputs** with the same shrinking-sphere centering algorithm and the [NORI §4.3 central-density estimator](https://arxiv.org/html/2610.37768v1#S4.SS3). The core radius is where the **local** density falls to half the central value. We use each halo’s initial NFW scales.

| Near maximum expansion | Core radius / rₛ | Central density / ρₛ | Central 1D dispersion / initial Vmax | Central Kn |
| --- | ---: | ---: | ---: | ---: |
| [Fluid reference](https://arxiv.org/pdf/2204.06568#page=8) | ≈0.45 | ≈2.4 | ≈0.64 | — |
| NORI-3d, four runs | 0.444–0.451 | 2.37–2.42 | 0.638–0.645 | 9.01–9.04 |
| [Fischer Q](https://arxiv.org/pdf/2506.06269#page=16), one run | 0.438 | 2.47 | 0.646 | 2.26 |

**Contraction slope.** Across the four NORI runs, the slope of log central density against log core radius is **−2.28 to −2.21** over 5–50 ρₛ. This agrees closely with our [1M analysis](../2026-12-28/nori-core-relation.md). Fischer Q has only eight qualifying measurements in the first two of six density bins. Its mean free path becomes shorter than the gravitational scale height much earlier in contraction. We cannot establish a common slope over the full range.

**Timing and shape.** Define D as the mean density within 0.14386 rₛ divided by ρₛ. On the rising branch at D = 10, the eight shell densities in Fischer Q agree with the NORI medians to within 1.1% over 0.058–1.15 rₛ after scaling. At D = 54.31, the largest difference is 7.9%. Q reaches those stages **18% and 24% later in scaled time**, respectively. Its physical evolution is much faster. The [AREPO-2 Eq. 29](https://arxiv.org/html/2607.05504v1#S5.SS3) timescale at a common Cκ = 0.80 is 31.18 Gyr for NORI and 3.97 Gyr for Q.

<details>
<summary>Run settings, resolution and fitting checks</summary>

- The [2M NORI controls](README.md#isolated-nori-controls) have rₛ = 3.476 kpc, ρₛ = 1.105 × 10⁷ M☉/kpc³ and σ/m = 30 cm²/g. Seeds 42 and 43 are paired at 13.13 and 26.26 pc softening. The calculations used quadrupoles, eight particles per leaf, α = 0.0025, η = 0.005, 32 ± 5 neighbors and C_SIDM = 0.1.
- [Fischer Q](https://homepages.usm.uni-muenchen.de/mfischer/data/Fischer2025b/isolated/r80_N5e7_RC15_OA5e-4_GT2.5e-2_SL1.0/) uses OpenGadget3, 50 million particles, 1 pc softening, rₛ = 1.28 kpc, ρₛ = 4.4175 × 10⁷ M☉/kpc³ and isotropic σ/m = 80 cm²/g. Dimensionless interaction strengths (σ/m)ρₛrₛ are **0.241 and 0.945**. The outer profiles, boundary conditions, resolution and algorithms also differ. This comparison cannot isolate an effect of code choice.
- We used 0.9778 Gyr per kpc/(km/s) in both runs. The public time index rounds this to 0.979. The table gives medians near the density minimum, at 4–6 Gyr for NORI and 0.5–1 Gyr for Q.
- We rejected central estimates at the 900-particle floor and checked the aperture and half-density shells against 2.8 softenings. The 0.10 dex shells require at least 100 particles. NORI supplies scattering lengths. For Q we estimated a 48-neighbor radius at the half-density boundary using uniform local density. Its resolution check is approximate.
- We used six equally weighted log-density bins after expansion, with central Kn ≥ 1. The 692 accepted NORI outputs have Kn = 1.64–5.83 and are correlated. Widening the shells to 0.16 dex gives slopes of −2.27 to −2.20. Restricting to 4–14 ρₛ and Kn ≥ 3 gives −2.42 to −2.24. The [−2.19 guide](https://arxiv.org/pdf/2204.06568#page=7) is illustrative.

</details>

## Does changing conductivity resolve the difference?

![At matched inner density the particle calculations retain more mass in the shell. Changing conductivity shifts the crossing times much more than the shell densities.](particle-fluid-profiles.png)

**Changing Cκ shifts the timing much more than the radial profile.** We compared each halo with a fluid calculation using its own initial profile and cross section. We measured a separate shell at 0.14386–0.21579 rₛ, corresponding to 500–750 pc in NORI and 184–276 pc in Fischer Q. D = 45.26 and 54.31 correspond to the previous NORI thresholds of 5 and 6 × 10⁸ M☉/kpc³. The table uses particle density divided by fluid density minus one, at Cκ = 0.80 with 620 fluid shells.

| Matched rising stage | NORI shell excess | Fischer Q shell excess |
| --- | ---: | ---: |
| D = 10 | 1.5–3.2% | 2.2% |
| D = 45.26 | 14.1–16.1% | 10.4% |
| D = 54.31 | **26.0–28.6%** | **15.9%** |
| Match the 0.05754–0.14386 rₛ shell instead, at 38.92 ρₛ | 14.1–15.4% | 10.3% |

At D = 54.31 the timing offsets have **opposite signs**. NORI reaches this stage 3.6–4.0% earlier than its 620-shell fluid reference. Q arrives 14.5% later. The table below uses the same 310-shell resolution across the conductivity sweep.

| Time to D = 54.31 in Gyr | Particles | Cκ = 0.70 | 0.75 | 0.80 | 0.85 |
| --- | ---: | ---: | ---: | ---: | ---: |
| NORI | 30.27–30.40 | 35.95 | 33.56 | 31.47 | 29.63 |
| Fischer Q | ≈4.79 | 4.75 | 4.44 | 4.18 | 3.94 |

For NORI, 0.80 and 0.85 bracket the measured time. For Q, 0.70 is closest among the tested values. Across the sweep, the predicted shell density changes by under 0.6% for NORI and 2.0% for Q. This comparison does not support a universal calibration from one crossing time.

<details>
<summary>Sampling and fluid checks</summary>

- We required two consecutive measurements at or above each threshold after expansion. We linearly interpolated between the bounding outputs. Q samples the later crossing between 4.791 and 4.889 Gyr. Matching the fluid directly to Q outputs 48 and 49, without interpolating either particle snapshot, gives **10.0% and 15.8%** excess. Monotone cubic interpolation changes the later shell estimate by 0.25%. Changing the shrinking-sphere center changes it by less than 0.01%.
- We used [Boddy’s GravothermalSIDM](https://github.com/kboddy/GravothermalSIDM/tree/fe5ed30436df46c08befb0999ec86f57385eb1ac) with our implicit heat step and the original hydrostatic adjustment. The Q model joins an exponential taper continuously in density and slope at 19.24 kpc with decay length 5.772 kpc. It reproduces the initial enclosed mass to within 0.17% at sampled radii beyond rₛ. Its outer shell starts at 100 rₛ. The [particle calculation](https://arxiv.org/pdf/2506.06269#page=3) reflects escaping particles at 200 kpc.
- At Cκ = 0.80 and D = 54.31, increasing from 310 to 620 shells changes the predicted shell density by less than 0.7% for either halo. Halving the maximum heat step from 0.0625 to 0.03125 Myr in the 620-shell Q model changes it by less than 0.01%. These tests address discretization only. The two halo setups and the shared fluid prescription limit interpretation.

</details>

## Cosmological dwarfs at z = 0

![Early and Late have larger central CDM speeds than the two Halo104 neighbors. The paired GroupSIDM speed is much lower in one neighbor and higher in the other.](field-dwarf-comparison.png)

The [SIDM Concerto release](https://zenodo.org/records/14933624) contains two nearby field dwarfs we could pair by fine-particle IDs. Inside each CDM virial radius, 90% of fine particles in A and 87% in B also lie inside the paired GroupSIDM virial radius. All speeds are in km/s.

| Halo | CDM virial mass in 10¹⁰ M☉ | CDM Vc at 500 pc | SIDM Vc at 500 pc | Speed ratio at 500 pc | Ratio at 1 kpc |
| --- | ---: | ---: | ---: | ---: | ---: |
| Early L14 | 1.78 | 35.71 | — | — | — |
| Late L14 | 2.09 | 28.01 | — | — | — |
| Halo104 neighbor A | 0.79 | 23.88 | 6.34 | 0.265 | 0.444 |
| Halo104 neighbor B | 0.60 | 20.14 | 33.56 | 1.667 | 1.250 |

We computed Vc² = GM(<r)/r with periodic distances. Using the catalog centers and two shrinking-sphere centers, each with all masses and with fine particles alone, gives 500 pc ratios of **0.256–0.265 for A** and **1.6668–1.6673 for B**. A contains only 702 fine particles and five heavier particles inside 500 pc in GroupSIDM. B contains 20,808 fine particles and no heavier particles there, but heavier particles supply 26–27% of all mass inside its virial radius. Removing them from the count cannot undo their gravitational history. A single epoch cannot establish core collapse.

[GroupSIDM](https://arxiv.org/html/2503.10748v2#S3.SS1) scatters isotropically with a cross section that falls with speed. Its effective σ/m is about 100 cm²/g in both neighbors, ten times the constant 10 cm²/g of [Pippin and Merry](sidm-benchmarks.md#pippin-and-merry-at-redshift-zero) in this plot. The two sets show the range of responses and do not test the same model. Their curves are estimates from figures.

**Next comparison.** Compare the queued 10.06 cm²/g NORI runs with the [matched 1M controls at 30 cm²/g](../2026-12-28/nori-scaling.md), holding seed, softening and gravity timestep criterion fixed. For cosmology, review the proposed Early and Late L14 runs at constant 10 cm²/g. Measure each against its own z = 0 CDM control. Our only SIDM zoom so far is a startup test at 30 cm²/g through z = 92.90.
