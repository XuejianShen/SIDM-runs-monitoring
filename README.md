# SIDM run monitoring

**24 December 2026 · 22:59 CST (UTC−6)**

[Full report](reports/2026-12-24/README.md) · [Review next steps](reports/2026-12-24/review.md) · [Earlier report](reports/2026-12-21/README.md)

| Campaign | Current evidence | Next step |
| --- | --- | --- |
| Early · L14 CDM | Checkpoint at z = 0.0535 | One continuation queued. About 10 compute hours remain. |
| Late · L14 CDM | Recovery succeeded. Checkpoint at z = 0.5105 | Two segments queued. About 75–80 compute hours remain. |
| Isolated · NORI | All four runs reached the two density crossings and passed their sampled peaks | Compare sensitivity to softening before extending the runs. |

## [Cosmological controls](reports/2026-12-24/README.md#cosmological-controls)

**All 22 L14 catalogs checked are clean within 3 R₂₀₀c.** The Late merger briefly changes which halo the catalog calls central. Tracking the inner particles recovers the companion 1.80 kpc from the primary at the latest Late output.

![Early and Late catalog masses and contamination distances. The hollow point marks a change of center near z = 1.11.](reports/2026-12-24/cosmology.png)

## [Isolated halo](reports/2026-12-24/README.md#isolated-halo)

**Halving the softening reduced the shell-density excess to about 26.5% in both seeds.** Doubling particle count alone left the excess near 31%. The conductivity comparison remains sensitive to numerical choices.

![NORI contraction histories and matched shell excess relative to the fluid model for three resolution choices.](reports/2026-12-24/isolated.png)

## [Decision requested](reports/2026-12-24/review.md)

**Update at 23:30 CST.** Both short tests have been submitted and were pending at this check. One tests the cosmological SIDM startup and restart at L14. The other compares three MPI domain decompositions. The next isolated resolution test and L15 production settings remain open for review.

[Browse dated reports](reports/). Times and queue states reflect the last manual check.
