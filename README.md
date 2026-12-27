# SIDM run monitoring

**26 December 2026 · 18:03 CST (UTC−6)**

[Full report](reports/2026-12-26/README.md) · [Review next steps](reports/2026-12-26/review.md) · [Earlier report](reports/2026-12-24/README.md)

**[New NORI comparison and LMC parent](reports/2026-12-26/contraction-and-parent.md)** · Density, enclosed mass and velocity dispersion at matched contraction stages.

| Campaign | Current evidence | Next step |
| --- | --- | --- |
| Early · L14 CDM | Finished at z = 0 with 10.09 million fine particles inside R₂₀₀c. | Compare final profiles with Late. |
| Late · L14 CDM | Running at z ≈ 0.214. One continuation is queued. | Check the handoff to the queued continuation. Check the final catalog. |
| Early · L14 SIDM | Startup, scattering and restart passed through z = 92.90. | Test dense halo evolution and softening. |
| LMC · independent parent | The 512³ IC passed validation. | Evolve the CDM search volume and identify candidate field halos. |
| Isolated · NORI | Four 2M runs are queued. The 1M shell dispersion differs from the fluid calculation by 2.35–2.86% at the later crossing. | Compare particle counts at 26.26 pc and test 13.13 pc at fixed count. |

## Run settings for review

**Production target · L15** uses 202.11 M☉ per fine particle. The proposed force softening is 20 comoving pc above z = 1 and 10 proper pc thereafter. The softening and SIDM interaction law remain open for review.

| Review | What to check |
| --- | --- |
| [Cosmological runs](reports/2026-12-26/cosmology-settings.md) | MUSIC targets and seeds, L11–L15 resolution, AREPO gravity, SIDM test, MPI layouts and output times |
| [Isolated runs](reports/2026-12-26/isolated-settings.md) | NORI builds, particle counts, softening pairs, timesteps, output clocks and the gravothermal model |
| [Parameter tables](reports/2026-12-26/parameter-tables.md) | Compare individual build flags and runtime values across cases. |
| [Record a decision](reports/2026-12-26/review.md) | Identify the run, option, value and conditions for approval or a change. |

## [Cosmological controls](reports/2026-12-26/README.md#cosmological-controls)

**All 25 L14 catalogs checked are clean within 3 R₂₀₀c.** Early’s final mass is 1.631 × 10¹⁰ M☉. By z = 0.499 the Late central subhalo contained all 2,000 inner particles tagged in the two merger progenitors.

![Halo growth and contamination checks through the final Early catalog and the latest saved Late catalog.](reports/2026-12-26/cosmology.png)

## [MPI performance](reports/2026-12-26/README.md#mpi-performance)

**Eight domains with TopNodeFactor = 3 reduced elapsed time by 30.1%** over 276 late-time Early CDM steps. Repeat the comparison in reverse order before changing production settings.

![Timing breakdown for three domain decompositions and four portions of the same trial.](reports/2026-12-26/timing.png)

## [Isolated halo](reports/2026-12-26/README.md#isolated-halo-and-storage)

Halving the softening reduced the shell-density excess to about 26.5% in both seeds. Doubling particle count alone left the excess near 31%. The conductivity comparison remains sensitive to numerical choices.

![NORI contraction histories and matched shell excess relative to the fluid model for three resolution choices.](reports/2026-12-24/isolated.png)

[Review the proposed runs](reports/2026-12-26/review.md) · [Browse dated reports](reports/)

Times and queue states reflect the last manual check.
