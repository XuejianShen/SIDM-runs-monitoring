# SIDM run report · 26 December 2026

[Overview](../../README.md) · [Review next steps](review.md) · [24 December report](../2026-12-24/README.md)

**Early reached z = 0 and passed the contamination check.** Both development tests finished successfully. Late is still running at z ≈ 0.228 as of 15:53 CST. The remaining integration should take about 41–43 hours, excluding queue delays, based on the timing of the same epochs at L13 scaled to L14. One continuation is queued.

**18:03 CST update.** [New NORI measurements and independent LMC parent](contraction-and-parent.md) include a density and velocity comparison, the prepared timing jobs and the new parent settings.

## Run settings

[Cosmology and L15 resolution](cosmology-settings.md) · [NORI and fluid model](isolated-settings.md) · [Build flags and runtime tables](parameter-tables.md) · [Record a decision](review.md)

Settings for completed runs come from saved inputs, runtime records and snapshot metadata. The queued 2M parameters are staged. The L15 values are proposals.

## Cosmological controls

| L14 CDM host | Catalog | z | M₂₀₀c (10⁹ M☉) | R₂₀₀c (kpc) | Fine particles inside R₂₀₀c | Nearest coarse particle (R₂₀₀c) |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Early | 013 | 0 | 16.31 | 53.67 | 10,085,397 | 5.39 |
| Late | 011 | 0.499 | 16.04 | 44.33 | 9,918,854 | 5.14 |
| Late | 012 | 0.334 | 16.89 | 48.18 | 10,444,990 | 5.15 |

Early’s final mass agrees with the L13 result to 0.2%. That comparison tests total halo mass. Inner density convergence still needs a separate check. Late's last saved catalog precedes its current integration point.

![Early and Late halo masses and nearest coarse particles. Early reaches redshift zero. Late ends at the latest saved catalog.](cosmology.png)

No coarse particle entered 3 R₂₀₀c in any of the 13 Early or 12 Late catalogs checked. The closest came to 4.80 R₂₀₀c. The plot starts at z ≈ 3, omits the z ≈ 9 measurements, and spaces points by scale factor. The hollow square marks the [temporary switch of the Late center](../2026-12-24/README.md#a-temporary-change-of-center).

### Late merger

At z = 1.227 we tagged the 1,000 innermost fine particles of each progenitor. At z = 0.670 the companion still held 910 of its tags in a separate subhalo. At z = 0.499 and 0.334, SUBFIND assigned all 2,000 tags to the central subhalo. Their median distances from the center at z = 0.334 were 167 pc for the original primary and 205 pc for the companion. These outputs bracket the loss of a distinct tagged core. The precise merger time and degree of mixing remain uncertain.

## Cosmological SIDM test

The Early L14 test started at z = 99 with a constant 30 cm²/g cross section, a 20 pc proper softening cap and 55,074,904 eligible fine particles. It wrote a checkpoint at step 27, resumed on 192 ranks and reached step 56 at z = 92.90. The 413 scatters before restart and 444 after restart sum to the reported 857. The cumulative count matched at every step.

The test validates startup, scattering and continuation at high redshift. The SIDM timestep limiter never had to shorten a step. A dense halo will test that regime and the memory budget. Peak allocation already reached 2,201 of 2,500 MB per rank including temporary buffers.

## MPI performance

Each layout started from the same Early CDM checkpoint on the same four nodes. The comparison covers 276 synchronization steps at a = 0.949588–0.951951 after warmup.

| MultipleDomains | TopNodeFactor | Elapsed time (s) | Time saved | Tree exchange and wait | Domain decomposition |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 4 | 3 | 1,588.7 | Baseline | 60.5% | 13.0% |
| 4 | 6 | 1,173.0 | 26.2% | 46.0% | 17.8% |
| 8 | 3 | 1,110.2 | **30.1%** | 43.5% | 17.6% |

![Elapsed time per decomposition and per consecutive interval. Eight domains with TopNodeFactor three finished first in each interval.](timing.png)

The tree timer fell from 961 to 483 seconds. It includes communication and waiting, so it cannot isolate network throughput. The separate Early production job took 1,604 seconds with the baseline layout over the same interval, within 1% of the benchmark.

**Repeat with the layouts in reverse order.** The fastest layout won all four intervals, but they come from a single trial with reported network variability. Its advantage over (4, 6) was only 5.3% in elapsed time. Measure the gain again in an evolved SIDM halo before extrapolating to L15.

## Isolated halo and storage

The [NORI comparison](../2026-12-24/README.md#isolated-halo) is unchanged. The smaller softening still gives a 26–27% shell-density excess relative to the Cκ = 0.80 model at the later crossing. The conductivity question remains open.

**Update at 16:39 CST.** The four new NORI-3d runs are queued together on one H100 node. Each targets two million particles inside R₂₀₀. Seeds 42 and 43 each use 26.26 and 13.13 pc softening. At 26.26 pc we can compare with the 1M runs. The new pair of softenings then measures the force-resolution effect at fixed particle count. Check both rising density crossings before deciding on a continuation.

The initial conditions share positions within each seed pair. Reintegrating the velocity distribution recovers the target density to within 0.0003% across 0.2–0.75 kpc. Errors above 1% occurred only below 4 pc, inside both softenings. Each seed-43 realization has one particle there. No seed-42 particle lies there.

The verified 24 December archive includes all four NORI trajectories through their checkpoints, Early through 012 and Late through 010. Include later catalogs, snapshots, final restart sets and both tests in the next increment after Late reaches z = 0.
