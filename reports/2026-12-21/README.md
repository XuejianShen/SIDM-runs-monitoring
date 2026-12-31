# SIDM run report · 21 December 2026

[Monitoring overview](../../README.md) · [Review the proposed analyses](review.md)

**Queue check at 10:51 CST (UTC−6).** Both cosmological runs and the isolated resolution experiment are queued. The scheduler currently estimates 22 December for all three starts. These estimates can change.

## Cosmological controls

The Early and Late labels describe assembly history. With the same Planck 2018 cosmology and MUSIC setup, their L13 controls had assembled 39% and 16% of their respective final masses by z ≈ 3. By z ≈ 1 the fractions were 72% and 85%, so the ordering changes with epoch.

In the L14 cold dark matter (CDM) controls, they reach 10.97 and 8.35 billion solar masses at the last shared output, z = 1.227.

![Mass growth and nearest coarse particle for the two L14 CDM halos from redshift three onward.](cosmology.png)

The horizontal axis is spaced by scale factor, a = 1/(1 + z). Lines connect measured catalogs from z ≈ 3. Each stops at its last available catalog. The shaded region marks the inner three halo radii.

| L14 target | Checkpoint z | Latest catalog | Catalog z | M₂₀₀c (10⁹ M☉) | Nearest coarse particle (R₂₀₀c) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Early | 0.381 | 011 | 0.499 | 12.99 | 6.26 |
| Late | 1.210 | 005 | 1.227 | 8.35 | 5.71 |

R₂₀₀c encloses a mean density 200 times the critical density at that epoch. M₂₀₀c is the mass within it. Checkpoints record integration progress. Halo measurements come from the preceding saved catalogs.

**Contamination.** All 11 Early and 5 Late catalogs checked, including z = 9, contain zero coarse particles inside 3 R₂₀₀c around the tracer-selected host. At z = 0 the lower-resolution L13 controls had their nearest coarse particles at 5.71 and 7.33 R₂₀₀c respectively. Repeat the check at L14 before judging the zoom regions for L15.

**Late host identity.** At z ≈ 2 the two candidates contain 44,344 and 43,670 target tracers. The plot follows the branch linked by shared particle IDs to the later primary. At this output it has the lower tracer count and a mass of 4.51 billion M☉, compared with 4.60 billion M☉ for the other branch. At z = 1.227 the secondary retains 85.7% of its previously bound fine particles and lies 2.02 R₂₀₀c away. Both centers now share a friends-of-friends group. Treating the next group in the catalog as the secondary would select an unrelated halo.

**Recovery.** Late lost its MPI connection during checkpoint verification. The cause is unresolved. Both checkpoint generations passed checksum and header checks. Confirm that Late advances past step 38,976 and writes a fresh checkpoint. Estimated integration time remaining is 54–61 hours for Early and 129–135 hours for Late, extrapolated from L13 timings and excluding queue waits.

**Setup.** AREPO-2, CDM physics, 25% enlarged zoom regions, 1,616.88 M☉ per fine particle. The Plummer-equivalent softening is 40 comoving pc above z = 1 and 20 proper pc thereafter. The planned L15 particle mass is 202 M☉. Production softening remains open.

## Isolated halo

For a 10¹⁰ M☉ halo with σ/m = 30 cm²/g, **Cκ = 0.80 reproduces the timing of the sampled density peak within the NORI spread**. Its peak density is about 22% lower. This comparison measures mean density inside 0.5 kpc. The peak of that observable alone cannot establish a physical collapse time or calibrate Cκ.

![Four NORI peaks and four fluid peaks, followed by the NORI shell-density excess over the Cκ = 0.80 model at two matched stages.](isolated.png)

**Left.** The vertical band spans the four NORI peak times in every fifth output, 31.44–32.14 Gyr. All outputs give 31.39–32.18 Gyr. Fluid peaks occur at 36.075, 33.675, 31.575 and 29.750 Gyr for Cκ = 0.70, 0.75, 0.80 and 0.85 respectively. All four model peaks were bracketed before the fluid solver reached its numerical stopping point.

**Right.** Match each trajectory on the rising mean density inside 0.5 kpc. Points show the median of three trajectories at the geometric midpoint of each shell. Bands span their range. Positive values mean NORI is denser than the 310-shell Cκ = 0.80 model. The highlighted shell lies just outside the matching aperture.

| Rising mean density | NORI shell density | Fluid shell density | NORI excess |
| ---: | ---: | ---: | ---: |
| 5 | 1.488–1.527 | 1.287 | 15.6–18.6% |
| 6 | 1.414–1.431 | 1.083 | 30.6–32.2% |

All densities in the table are in 10⁸ M☉ kpc⁻³. Shell values refer to 0.5–0.75 kpc. Both models lose density there during contraction. The fluid density declines faster.

- The baseline uses N₂₀₀ ≈ 500,000 and 52.53 pc softening. Seeds 42 and 43 each have runs with scattering timestep factors 0.10 and 0.05. Seed 42 at 0.05 lacked saved outputs bracketing the rising crossings. The profile ranges therefore span three trajectories from two independent seeds.
- Varying Cκ across the tested range changes the matched fluid shell density by less than 0.4% relative to Cκ = 0.80 and by 0.56% from end to end. Doubling the fluid grid to 620 shells shifts the matched profiles by less than 0.7%.
- Matching instead on the 0.2–0.5 kpc shell at 4.3 × 10⁸ M☉ kpc⁻³ gives a 15.9–18.9% excess in the adjacent shell. This check excludes the inner 0.2 kpc from both measurements.

### Queued resolution experiment

Four NORI-3d runs pair seeds 42 and 43 at N₂₀₀ ≈ 1 million with softenings of 52.53 and 26.26 pc. First compare against the 500,000-particle baseline at fixed softening, then halve softening at fixed particle count. Within each new seed pair, positions agree and velocities were regenerated for each softened potential.

All four use quadrupoles, eight particles per leaf, α = 0.0025, η = 0.005, 32 ± 5 neighbors and a scattering timestep factor of 0.10. The planned output interval drops to 24.4 Myr after 25.42 Gyr, targeting 32.27 Gyr. Reaching that age may take another job. Check energy drift, timestep warnings and output continuity before comparing profiles.

[Review the analysis choices](review.md)
