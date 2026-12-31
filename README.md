# SIDM run monitoring

**31 December 2026 · 01:45 CST (UTC−6)**

**[Isolated halo at two cross sections](reports/2026-12-31/README.md)** · [First L14 SIDM pair and corrections](reports/2026-12-30/README.md) · [IC verification and final L14 controls](reports/2026-12-29/README.md) · [Review next steps](reports/2026-12-26/review.md) · [December 26 results](reports/2026-12-26/README.md)

**[Particle comparisons with Fischer Q and Halo104](reports/2026-12-29/particle-comparisons.md)** · The isolated halos reach similar core sizes at different scaled ages. [Both exceed their fluid predictions](reports/2026-12-29/particle-fluid-profiles.png) in a shell just outside the matching radius. [Two nearby cosmological dwarfs](reports/2026-12-29/field-dwarf-comparison.png) show opposite changes in circular speed.

**[Public simulations and particle checks](reports/2026-12-29/public-simulations.md)** · Both Halo104 models and all 52 Fischer Q outputs are available. The [diagnostic plot](reports/2026-12-29/public-checks.png) shows the host rotation curves and the isolated collapse.

**[SIDM settings and comparison simulations](reports/2026-12-29/sidm-benchmarks.md)** · Why the two codes use these parameters and how to compare the dwarfs with Pippin and Merry.

**[Core density versus radius](reports/2026-12-28/nori-core-relation.md)** · Four 1M runs compared with the proposed universal relation.

**[NORI against earlier simulations](reports/2026-12-28/nori-scaling.md)** · Core timing, peak circular speed and the radius of that peak.

[GPU time and fluid comparison](reports/2026-12-28/nori-diagnostics.md) · [Previous comparison](reports/2026-12-26/contraction-and-parent.md) · Shell density, enclosed mass, velocity dispersion and the LMC parent volume.

**[MUSIC 1 and MUSIC 2](reports/2026-12-29/README.md#could-music2-replace-music-153)** · Same seeds and transfer file, different fine structure. The [independent CLASS check](reports/2026-12-29/README.md#independent-cosmology-check) supports the supplied z = 99 transfer.

![Density contrast in matched regions of the two zooms.](reports/2026-12-29/music-phases.png)

| Campaign | Current evidence | Next step |
| --- | --- | --- |
| Early · L14 CDM | Finished at z = 0. The nearest coarse particle lies at 5.392 R₂₀₀c. | Compare with its SIDM run. |
| Late · L14 CDM | Finished at z = 0. The nearest coarse particle lies at 5.573 R₂₀₀c. | Compare with its SIDM run. |
| Early and Late · L14 SIDM | [Approved at constant 10 cm²/g](reports/2026-12-30/README.md) and queued. | Measure each halo against its own CDM control. |
| LMC · independent parent | The first run stopped advancing near z = 3.99. The retry from its last checkpoint has passed that point and reached z ≈ 1.27. | Finish the run, then choose a host. |
| L14 scaling | The 8-node SPR retry failed a startup memory allocation. The dependent run was cancelled. | Resolve startup before larger tests. |
| Isolated · NORI | [All 2M controls](reports/2026-12-29/README.md#isolated-nori-controls) reached the planned comparisons. At [10.06 cm²/g](reports/2026-12-31/README.md) the 1M core contracts along the same path as at 30 cm²/g, 3–4% sooner than exact inverse scaling. | Repeat the comparison at higher resolution. |

## Run settings for review

[December 28 changes](reports/2026-12-28/README.md) cover the new MPI startup option and parent layout. The links below retain the previous settings for comparison.

**Production target · L15** uses 202.11 M☉ per fine particle. The proposed force softening is 20 comoving pc above z = 1 and 10 proper pc thereafter. The softening and SIDM interaction law remain open for review.

| Review | What to check |
| --- | --- |
| [Cosmological runs](reports/2026-12-26/cosmology-settings.md) | MUSIC targets and seeds, L11–L15 resolution, AREPO gravity, SIDM test, MPI layouts and output times |
| [Isolated runs](reports/2026-12-26/isolated-settings.md) | NORI builds, particle counts, softening pairs, timesteps, output clocks and the gravothermal model |
| [SIDM choices](reports/2026-12-29/sidm-benchmarks.md) | Physical cross sections, neighbor counts, timestep limits and the NORI search cap |
| [Parameter tables](reports/2026-12-26/parameter-tables.md) | Compare individual build flags and runtime values across cases. |
| [Record a decision](reports/2026-12-26/review.md) | Identify the run, option, value and conditions for approval or a change. |

## [Dwarf zooms compared with Pippin and Merry](reports/2026-12-29/sidm-benchmarks.md#pippin-and-merry-at-redshift-zero)

At 500 pc the final L14 CDM circular speeds are 35.7 km/s for Early and 28.0 km/s for Late. The [published curves](https://arxiv.org/pdf/1412.1477#page=6) give about 23.8 km/s for Pippin and 26.4 km/s for Merry. Only the published pair has evolved SIDM profiles in this comparison.

![CDM profiles for four dwarfs and the SIDM response of Pippin and Merry.](reports/2026-12-29/dwarf-comparison.png)

## [Density and radius of the isolated core](reports/2026-12-28/nori-core-relation.md)

Near maximum expansion, the half-density radius is 0.443–0.454 times the initial NFW scale radius. As the core contracts, the log slope of central density against core radius is −2.22 to −2.27, each with an uncertainty of 0.03–0.04. The long-mean-free-path reference is about −2.19. All four runs use the same halo and scattering strength. [Runs at 10.06 cm²/g](reports/2026-12-31/README.md) follow the same path.

![NORI core expansion and contraction, plus a comparison of central density measurements.](reports/2026-12-28/nori-core-relation.png)

## [Isolated halo against earlier simulations](reports/2026-12-28/nori-scaling.md)

Our 1M runs follow the particle halo of [Yang et al. (2024)](https://arxiv.org/html/2305.16176v2#S2) in both the peak speed and its radius through half of the collapse time. Their fitting formula puts the peak too far out, at 5.0 kpc against 2.6 kpc in NORI at 26.55 Gyr. [A second cross section](reports/2026-12-31/README.md) gives the same peak speed and radius at equal central density.

![Core timing compared with NORI, circular-speed curves, and peak speeds and radii compared with the particles and fit of Yang et al.](reports/2026-12-28/nori-scaling.png)

[Earlier radius and fluid comparison](reports/2026-12-28/nori-diagnostics.md) · [GPU time](reports/2026-12-28/nori-timing.png)

Four NORI evolution jobs reviewed on December 28 spent about 90% of their combined time waiting for GPUs. Each 1M trajectory reached the later comparison in 48–59 minutes.

![Time spent integrating each 1M run and waiting for a GPU node across five jobs.](reports/2026-12-28/nori-timing.png)

## [Cosmological controls](reports/2026-12-29/README.md#buffered-l14-cdm-controls)

**Both final L14 halos are clean within 3 R₂₀₀c.** At z ≈ 3, Early had assembled 39.1% of its final mass and Late had assembled 15.8%. The plot below shows the earlier December 26 snapshot of progress.

![Halo growth and contamination checks through the final Early catalog and the latest saved Late catalog.](reports/2026-12-26/cosmology.png)

## [MPI performance](reports/2026-12-26/README.md#mpi-performance)

**Eight domains with TopNodeFactor = 3 reduced elapsed time by 30.1%** over 276 late-time Early CDM steps. Repeat the comparison in reverse order before changing production settings.

![Timing breakdown for three domain decompositions and four portions of the same trial.](reports/2026-12-26/timing.png)

[Earlier contraction histories and shell densities](reports/2026-12-26/README.md#isolated-halo-and-storage) · [Review the proposed runs](reports/2026-12-26/review.md) · [Browse dated reports](reports/)

Times and queue states reflect the last manual check.
