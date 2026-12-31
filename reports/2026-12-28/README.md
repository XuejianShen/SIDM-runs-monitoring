# SIDM run status · 28 December 2026

[Dashboard](../../README.md) · [Previous results and plots](../2026-12-26/README.md) · [Review decisions](../2026-12-26/review.md)

## Late L14 is approaching z = 0

At 12:18 CST, Late had advanced to z ≈ 0.0659 after a successful restart. The most recent checkpoint we inspected had the same step and scale factor on all 192 ranks. The final snapshot and halo catalog are due at z = 0. Check the tracked central halo and contamination within 3 R₂₀₀c before comparing with Early.

We estimate about 14 hours of integration remain based on the noon logs. Scaling L13 timings over matched intervals gives 13.5–14.3 hours. Extrapolating the latest 512–4,096 L14 steps gives 13.8–14.0 hours. Final catalog generation and I/O may add time.

## Three startup failures on SPR

The 8- and 16-node Early L14 benchmarks and the 512³ LMC search volume each reported a bus error after the CPU test and before the first initial-condition read. AREPO next exercises every MPI rank pair. No log shows this exchange finishing. The cause remains open. We have no SPR speedup measurement or LMC host catalog yet.

The parent and 8-node benchmark are queued. The 16-node benchmark will run only after a successful 8-node job.

| Submitted retry | Settings and decision |
| --- | --- |
| LMC search | Keep the validated 35.41 cMpc CDM volume, seed 726031, PMGRID = 512 and column FFT. Run independently on 8 SKX nodes with 48 ranks each. |
| Early L14 timing | Use 8 SPR nodes, then 16 only if all four cases pass on 8. Keep 56 ranks per node, 8 domains, top-node factor 3, 1,800 MB per rank and a 20 pc proper cap. Defer 32 nodes. |
| Startup check | The benchmark builds add `DISABLE_HEALTHTEST_FULL_HYPERCUBE`. The CPU, local and between-node tests remain enabled. Each binary advanced 2.55 million particles and wrote a full checkpoint in a 12-rank SKX test. Multi-node SPR remains untested with this change. |

Both timing layouts start CDM and SIDM at a = 0.01 and separately at a = 0.749894. The latter uses an evolved CDM snapshot to measure load. It cannot establish SIDM core evolution. Keep σ/m = 30 cm²/g, η = 0.005, α = 0.0025 and 32 ± 5 neighbors for the timing test.

## NORI paper

[Core density versus half-density radius](nori-core-relation.md) shows the expected maximum-core scale and a contraction slope close to −2.2 in all four 1M trajectories. This tests the inner core independently of the radius of peak circular speed. The proposed cross-section comparison will check whether the same relation holds across scattering strengths.

[Simulation scaling tests](nori-scaling.md) · [GPU time and fluid comparison](nori-diagnostics.md)

The two 1M seeds at 26.26 pc reach 100 times the NFW scale density at 30.07 and 30.34 Gyr. The [NORI paper](https://arxiv.org/html/2610.37768v1#S6) gives about 29.5 Gyr. The peak circular speed and its radius follow the [particles of Yang et al.](nori-scaling.md#the-published-particles-agree-with-nori) through half the collapse time. Their fit places the peak too far out. At the 10,000-fold central density milestone every 1M measurement falls inside the gravitational force support.

![Comparison of the core timing and rotation curves with published particle simulations.](nori-scaling.png)

The four 2M runs are queued together. First compare 1M and 2M at 26.26 pc, then 26.26 and 13.13 pc at 2M. The proposed paired cross-section test will use the same IC realizations for both scattering strengths. Keep [fluid profiles](../2026-12-26/contraction-and-parent.md) as a secondary diagnostic.

[Cosmological settings](../2026-12-26/cosmology-settings.md) · [NORI settings](../2026-12-26/isolated-settings.md) · [Original parameter tables](../2026-12-26/parameter-tables.md)
