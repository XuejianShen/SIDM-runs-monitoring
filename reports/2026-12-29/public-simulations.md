# Public SIDM simulations

29 December 2026 · [Dashboard](../../README.md) · [Settings and benchmark selection](sidm-benchmarks.md) · [Parameter tables](../2026-12-26/parameter-tables.md)

**[Particle comparison results](particle-comparisons.md)** include all 52 Fischer Q outputs, all 1,407 NORI 2M outputs and two field dwarf pairs near Halo104.

**Available for analysis.** We retrieved both Halo104 realizations and the complete high-resolution isolated Fischer Q run. All 61 source files (93.1 GB) have a second copy verified by SHA-256. The releases cover different halo masses, environments and interaction laws. The figure shows separate checks of the particle data.

![The Halo104 CDM and GroupSIDM circular speeds at redshift zero and the time history of the mass inside 50 pc in Fischer Q.](public-checks.png)

## SIDM Concerto · Halo104

The [Zenodo release](https://zenodo.org/records/14933624) supplies two z = 0 snapshots, Rockstar and Symfind catalogs, and parametric predictions. All seven Halo104 files matched the published MD5 digests. Both Symfind time grids have 236 entries from z = 19 to 0. **The particle data cover only z = 0.**

All 16 pieces of each snapshot agree on 67,853,710 particles. Both realizations contain the same 43,987,968 unique fine-particle IDs at 6,294 M☉ each. [Nadler et al.](https://arxiv.org/html/2503.10748v2#S2) define the model by σ₀/m = 147.1 cm²/g and w = 120 km/s. The [GroupSIDM runs](https://arxiv.org/html/2503.10748v2#S3.SS1) scatter isotropically and use the matching viscosity cross section, which depends on speed. Compare these runs with our future LMC sample.

| Quantity | CDM | GroupSIDM |
| --- | ---: | ---: |
| Catalog Mvir (10¹⁰ M☉) | 9.13 | 8.71 |
| Circular speed at 1 kpc (km/s) | 45.7 | 20.4 |
| Nearest heavier particle (kpc) | 0.790 | 1.024 |
| Heavier mass fraction within 1 kpc | 0.021% | 0% |
| Heavier fraction by number within Rvir | 0.825% | 0.837% |
| Heavier share of all mass within Rvir | 6.24% | 6.33% |

We used periodic distances from the catalog centers and included all particles inside each sphere without a binding cut. Type 2 particles are eight times heavier than Type 1. Two independent readers agreed on the counts, one using the ordered particle blocks and the other the particle ID ranges. These fractions describe the contents of geometric spheres. The [source paper](https://arxiv.org/html/2503.10748v2#S3.SS2) calls the fraction of low-resolution particles negligible without saying whether it counts particles or mass. By number it is below 1% in the host. By mass it is 6%, and 26–27% in neighbor B below. These fractions alone cannot establish a bias in the published halo properties.

Two neighboring field dwarfs have CDM virial masses of 7.91 and 6.03 × 10⁹ M☉. Of the fine particles within each CDM virial radius, 90% and 87% respectively lie within the corresponding GroupSIDM virial radius. Heavier particles supply about 7% and 26–27% of all mass inside those radii. Use these as exploratory comparisons. Keep [Pippin and Merry](sidm-benchmarks.md#pippin-and-merry-at-redshift-zero) as the primary constant-cross-section dwarf references.

## Fischer Q · isolated collapse

[Darkium](https://www.darkium.org/) provides the [initial conditions, 52 snapshots and energy history](https://homepages.usm.uni-muenchen.de/mfischer/data/Fischer2025b/isolated/r80_N5e7_RC15_OA5e-4_GT2.5e-2_SL1.0/). This OpenGadget3 run has 50 million particles of 55.66 M☉, 1 pc softening and isotropic σᵥ/m = 80 cm²/g. For this angular distribution the stated viscosity cross section equals the total cross section. See [Fischer et al., Table A.1](https://arxiv.org/pdf/2506.06269#page=16).

Each snapshot passed particle-count, ID, mass and finite-value checks. Darkium supplies file sizes. We generated local digests because the directory listed no publisher checksums. The plot measures mass within 50 pc of a shrinking-sphere center. The final two outputs are about 98 Myr apart, during which the enclosed mass rises by a factor of 2.79. This illustrates why resolving the final stages requires denser sampling. The [matched comparison](particle-comparisons.md#isolated-halos) uses each halo’s own initial scales and interaction strength.
