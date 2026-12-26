# SIDM run monitoring

**26 December 2026 · 15:53 CST (UTC−6)**

[Full report](reports/2026-12-26/README.md) · [Review next steps](reports/2026-12-26/review.md) · [Earlier report](reports/2026-12-24/README.md)

| Campaign | Current evidence | Next step |
| --- | --- | --- |
| Early · L14 CDM | Finished at z = 0 with 10.09 million fine particles inside R₂₀₀c. | Compare final profiles with Late. |
| Late · L14 CDM | Running at z ≈ 0.228. One continuation is queued. | Allow 41–43 more compute hours plus queue time. Check the final catalog. |
| Early · L14 SIDM | Startup, scattering and restart passed through z = 92.90. | Test dense halo evolution and softening. |
| Isolated · NORI | All four runs passed their sampled peaks. | Compare particle counts at fixed 26.26 pc softening. |

## [Cosmological controls](reports/2026-12-26/README.md#cosmological-controls)

**All 25 L14 catalogs checked are clean within 3 R₂₀₀c.** Early’s final mass is 1.631 × 10¹⁰ M☉. By z = 0.499 the Late central subhalo contained all 2,000 inner particles tagged in the two merger progenitors.

![Halo growth and contamination checks through the final Early catalog and the latest saved Late catalog.](reports/2026-12-26/cosmology.png)

## [MPI performance](reports/2026-12-26/README.md#mpi-performance)

**Eight domains with TopNodeFactor = 3 reduced elapsed time by 30.1%** over 276 late-time Early CDM steps. Repeat the comparison in reverse order before changing production settings.

![Timing breakdown for three domain decompositions and four portions of the same trial.](reports/2026-12-26/timing.png)

## [Isolated halo](reports/2026-12-24/README.md#isolated-halo)

Halving the softening reduced the shell-density excess to about 26.5% in both seeds. Doubling particle count alone left the excess near 31%. The conductivity comparison remains sensitive to numerical choices.

![NORI contraction histories and matched shell excess relative to the fluid model for three resolution choices.](reports/2026-12-24/isolated.png)

[Review the proposed runs](reports/2026-12-26/review.md) · [Browse dated reports](reports/)

Times and queue states reflect the last manual check.
