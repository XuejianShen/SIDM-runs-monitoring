# First L14 SIDM pair and corrections

30 December 2026 · [Dashboard](../../README.md) · [Why these SIDM settings](../2026-12-29/sidm-benchmarks.md) · [CDM controls](../2026-12-29/README.md#buffered-l14-cdm-controls)

## Early and Late with SIDM at 10 cm²/g

Both runs are approved and queued. Each repeats its finished L14 CDM control with the same initial conditions, softening, gravity accuracy and 14 output times, so the comparison isolates the effect of scattering.

| Setting | Both runs |
| --- | --- |
| Cross section | Constant σ/m = 10 cm²/g, elastic and isotropic |
| Neighbors | 32 ± 5 |
| Scattering time-step factor C_SIDM | 0.1 |
| Fine particle mass | 1,616.88 M☉ |
| Plummer-equivalent softening | 40 comoving pc above z = 1, 20 proper pc below |
| Gravity | Relative force accuracy α = 0.0025, time-step accuracy η = 0.005 |
| Evolution | z = 99 to 0 |

**What we will compare.** Circular speed, density and velocity dispersion of each halo against its own CDM control, then against [Pippin and Merry](../2026-12-29/sidm-benchmarks.md#pippin-and-merry-at-redshift-zero) at the same cross section.

## Other runs

- **Isolated halo at 10.06 cm²/g.** Running with NORI for two time-step accuracies. It tests how the evolution scales with cross section. [Now finished and compared](../2026-12-31/README.md).
- **LMC parent volume.** Running again from its last checkpoint near z = 5.

## Corrections to earlier reports

We rechecked the published numbers. No simulation has to be repeated. The pages below are already corrected.

| Report | Correction |
| --- | --- |
| [NORI against earlier simulations](../2026-12-28/nori-scaling.md#the-published-particles-agree-with-nori) | In the particle halo of Yang et al. (2024) the peak of the circular speed moves inward at the same pace, as far as it can be compared (half the collapse time). Only their fitting formula disagrees with NORI. The figure now shows their particles. |
| [Dwarfs near Halo104](../2026-12-29/particle-comparisons.md#cosmological-dwarfs-at-z--0) | GroupSIDM scatters isotropically. Its effective cross section is about 100 cm²/g in the two dwarfs, against 10 cm²/g for Pippin and Merry. |
| [Halo104 contamination](../2026-12-29/public-simulations.md#sidm-concerto--halo104) | The heavy-particle percentages are shares of all mass inside the virial radius. |
| [Initial conditions](../2026-12-29/README.md#can-we-reconstruct-the-reference-initial-conditions) | Seeds 5101–5107 belong to Early. Late uses 6239–6245. |
| [1M](../2026-12-24/README.md#matched-density-comparison) and [2M](../2026-12-29/README.md#isolated-nori-controls) density excess | On the same 620-shell fluid grid, 1M gives 27.4% and 27.2% and 2M gives 27.9% and 28.6%. |
| [Peak times](../2026-12-21/README.md#isolated-halo) | All outputs give 31.39–32.18 Gyr. The first range used every fifth output. |
| [Core density and radius](../2026-12-28/nori-core-relation.md#measurements) | The contraction slopes now carry uncertainties of 0.03–0.04. |
