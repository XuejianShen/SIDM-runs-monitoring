# SIDM run monitoring

**28 December 2026 · 12:18 CST (UTC−6)**

[Current status and retry settings](reports/2026-12-28/README.md) · [Review next steps](reports/2026-12-26/review.md) · [December 26 results](reports/2026-12-26/README.md)

**[Core density versus radius](reports/2026-12-28/nori-core-relation.md)** · Four 1M runs compared with the proposed universal relation.

**[NORI against earlier simulations](reports/2026-12-28/nori-scaling.md)** · Core timing, peak circular speed and the radius of that peak.

[GPU time and fluid comparison](reports/2026-12-28/nori-diagnostics.md) · [Previous comparison](reports/2026-12-26/contraction-and-parent.md) · Shell density, enclosed mass, velocity dispersion and the LMC parent volume.

| Campaign | Current evidence | Next step |
| --- | --- | --- |
| Early · L14 CDM | Finished at z = 0 with 10.09 million fine particles inside R₂₀₀c. | Compare final profiles with Late. |
| Late · L14 CDM | The restart succeeded and reached z ≈ 0.0659. About 14 hours of integration remain. | Verify the final central halo and contamination at z = 0. |
| Early · L14 SIDM | Startup, scattering and restart passed through z = 92.90. | Test dense halo evolution and softening. |
| LMC · independent parent | The 512³ IC passed validation. The SPR run stopped before reading it. | The 8-node SKX retry is queued. Identify field halos after it finishes. |
| L14 scaling | Both SPR layouts failed at startup. No speedup measurement yet. | The 8-node retry is queued. The 16-node run depends on its success. Hold 32. |
| Isolated · NORI | At 26.26 pc the 1M runs reach 100 times the scale density 2–3% later than the NORI reference. All four 2M cases remain queued. | Check peak radii and core timing at 2M. Compare two cross sections with matched seeds. |

## Run settings for review

[December 28 changes](reports/2026-12-28/README.md) cover the new MPI startup option and parent layout. The links below retain the previous settings for comparison.

**Production target · L15** uses 202.11 M☉ per fine particle. The proposed force softening is 20 comoving pc above z = 1 and 10 proper pc thereafter. The softening and SIDM interaction law remain open for review.

| Review | What to check |
| --- | --- |
| [Cosmological runs](reports/2026-12-26/cosmology-settings.md) | MUSIC targets and seeds, L11–L15 resolution, AREPO gravity, SIDM test, MPI layouts and output times |
| [Isolated runs](reports/2026-12-26/isolated-settings.md) | NORI builds, particle counts, softening pairs, timesteps, output clocks and the gravothermal model |
| [Parameter tables](reports/2026-12-26/parameter-tables.md) | Compare individual build flags and runtime values across cases. |
| [Record a decision](reports/2026-12-26/review.md) | Identify the run, option, value and conditions for approval or a change. |

## [Density and radius of the isolated core](reports/2026-12-28/nori-core-relation.md)

Near maximum expansion, the half-density radius is 0.443–0.454 times the initial NFW scale radius. As the core contracts, the log slope of central density against core radius is −2.22 to −2.27. The long-mean-free-path reference is about −2.19. All four runs use the same halo and scattering strength.

![NORI core expansion and contraction, plus a comparison of central density measurements.](reports/2026-12-28/nori-core-relation.png)

## [Isolated halo against earlier simulations](reports/2026-12-28/nori-scaling.md)

At 26.55 Gyr, our 1M runs give a peak speed 3–4% above [Yang et al. (2024)](https://arxiv.org/html/2305.16176v2#S2). The peak occurs near 2.6 kpc, compared with 5.0 kpc in the fit. Because the rotation curve is broad, the simulated speed at 5.0 kpc is still about 96% of its maximum. Testing the dependence on scattering strength requires another cross section.

![Core timing compared with NORI, circular-speed curves, peak speeds and radii compared with the Yang fit.](reports/2026-12-28/nori-scaling.png)

[Earlier radius and fluid comparison](reports/2026-12-28/nori-diagnostics.md) · [GPU time](reports/2026-12-28/nori-timing.png)

The last four completed NORI evolution jobs spent about 90% of their combined time waiting for GPUs. Each 1M trajectory reached the later comparison in 48–59 minutes.

![Time spent integrating each 1M run and waiting for a GPU node across five jobs.](reports/2026-12-28/nori-timing.png)

## [Cosmological controls](reports/2026-12-26/README.md#cosmological-controls)

**All 25 L14 catalogs checked are clean within 3 R₂₀₀c.** Early’s final mass is 1.631 × 10¹⁰ M☉. By z = 0.499 the Late central subhalo contained all 2,000 inner particles tagged in the two merger progenitors.

![Halo growth and contamination checks through the final Early catalog and the latest saved Late catalog.](reports/2026-12-26/cosmology.png)

## [MPI performance](reports/2026-12-26/README.md#mpi-performance)

**Eight domains with TopNodeFactor = 3 reduced elapsed time by 30.1%** over 276 late-time Early CDM steps. Repeat the comparison in reverse order before changing production settings.

![Timing breakdown for three domain decompositions and four portions of the same trial.](reports/2026-12-26/timing.png)

[Earlier contraction histories and shell densities](reports/2026-12-26/README.md#isolated-halo-and-storage) · [Review the proposed runs](reports/2026-12-26/review.md) · [Browse dated reports](reports/)

Times and queue states reflect the last manual check.
