# Zoom initial conditions and final CDM controls

29 December 2026 · [Dashboard](../../README.md) · [SIDM settings and comparisons](sidm-benchmarks.md) · [Parameter tables](../2026-12-26/parameter-tables.md) · [Review decisions](../2026-12-26/review.md)

**Recommendation for review.** Keep MUSIC 1.53 for the matched Early and Late simulations and for refinements of the current LMC parent. MUSIC2 is a useful candidate for a new parent and its own zooms. No production change has been approved.

## Can we reconstruct the reference initial conditions?

Both supplied L13 recipes ran unchanged with the campaign MUSIC build. Two independent single-thread runs matched all 64 GRAFIC2 files per target byte for byte. At 12 threads the largest absolute differences in the shared L13 displacement and velocity components were 0.000168 ckpc/h and 0.000094 km/s. Use the serial products as the reproducible local reference. The supplied files are the complete historical reference. Historical output equality cannot be checked.

| Input or check | Early | Late |
| --- | ---: | ---: |
| Region points | 241,303 | 316,150 |
| Fine particles | 3,591,208 | 5,109,472 |
| Boundary particles | 3,572,131 | 3,766,956 |
| Matched particles in the AREPO export | 7,163,339 | 8,876,428 |

The reference uses a 38 cMpc/h periodic volume, levels 7–13, transfer grid minimum 8, seeds 5101–5107 for Early and 6239–6245 for Late, an unexpanded ellipsoid, padding 16, overlap 4, dark matter only and 2LPT at z = 99. Each finest particle represents 12,935 M☉. The campaign build handles legacy density-only tables and writes the converted AREPO box size.

The GRAFIC2 writer requests extra mesh padding. An isolated comparison build enabled the same padding for AREPO. After periodic wrapping and unit conversion, all particle positions and velocities agreed with the regenerated single-precision grids within 0.000008 ckpc/h and 0.000004 km/s per component. These new ICs have no evolution or contamination measurement.

## Independent cosmology check

We used [standalone CLASS 3.4.5](https://github.com/lesgourg/class_public/tree/v3.4.5) and CAMB 2.0.5. Both used h = 0.6737, Ωₘ = 0.3146, Ωᵦ = 0.0492, nₛ = 0.9671, T₀ = 2.7255 K, massless neutrinos with N_eff = 3.046 and a flat background. The target σ₈ today is 0.8101.

- The largest z = 99 total-matter transfer shape difference was 0.0281% against the supplied table and 0.0444% against a fresh CAMB calculation. Replacing only the table with CLASS gave fine-grid density correlations above 0.99999999 in both targets.
- At equal present-day normalization, CLASS gives σ₈ = 0.010484 at z = 99. The matter-plus-Λ growth used in the gravity simulations gives 0.010286. Preserve this 1.89% convention difference when reproducing the target.
- The default z = 0 linear spectra differ by up to 26% at high k. Switching off reionization in both solvers reduces the peak difference below 0.09% at fixed primordial amplitude. The ICs use the z = 99 transfer.

![CLASS compared with the supplied and independently calculated transfers, with a separate present-day power diagnostic.](class-transfer.png)

## Could MUSIC2 replace MUSIC 1.53?

The [MUSIC2 authors](https://github.com/cosmo-sims/MUSIC2/tree/e66441e6266df62af7dc29eecb848463fddf0e46) document a change to the noise hierarchy. The tested build rejected the seven-column transfer file. Both versions then received identical, genuine 13-column CAMB inputs with zero neutrino mass and the same seeds and point files. We corrected the logged domain shifts before comparing common cells.

| Measurement | Early | Late |
| --- | ---: | ---: |
| Peak memory in GiB, v1 → v2 | 6.12 → 1.76 | 4.14 → 2.04 |
| Refined mask intersection / union | 99.85% | 99.88% |
| Full L7 density correlation | 0.808 | 0.811 |
| Shared L13 density correlation | 0.347 | 0.350 |

Both MUSIC2 AREPO files passed the structural and unit checks. A future MUSIC2 parent needs a matching zoom, host identification, assembly and contamination tests before production.

![A slice through each shared fine grid shows why seed equality does not guarantee phase agreement.](music-phases.png)

## Buffered L14 CDM controls

These evolved controls used the [B1.25 settings](../2026-12-26/cosmology-settings.md). Both finished at z = 0 with zero boundary particles within 3 R₂₀₀c. Early assembled a larger fraction by z ≈ 3. Late overtook it by z ≈ 1.

| Target | Final M₂₀₀c in M☉ | Fine particles inside R₂₀₀c | Nearest coarse particle | Mass fraction at z ≈ 3 | At z ≈ 1 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Early | 1.631 × 10¹⁰ | 10,085,397 | 5.392 R₂₀₀c | 39.1% | 71.4% |
| Late | 1.858 × 10¹⁰ | 11,493,161 | 5.573 R₂₀₀c | 15.8% | 84.0% |

[Compare with Pippin and Merry](sidm-benchmarks.md#pippin-and-merry-at-redshift-zero) using the z = 0 circular speeds and densities. The [SIDM parameter review](sidm-benchmarks.md) explains the proposed 10 cm²/g test and the existing 30 cm²/g startup run.

The independent 35.41 cMpc LMC parent stopped advancing near z = 3.99. A checkpoint retry is queued. The separate scaling tests remain under investigation. A candidate extended transfer now covers the L15 corner at k = 7,474 h/Mpc in this box. No host has been selected.

## Isolated NORI controls

All four 2M cases sampled the three planned rising-density comparisons and checkpointed. Each has 3,073,130 particles total at 5,000 M☉ per particle. Runs used seeds 42 and 43, 30 cm²/g, quadrupoles, eight particles per leaf, α = 0.0025, η = 0.005, 32 ± 5 neighbors and C_SIDM = 0.1. Fine output spacing was 0.025 code units.

| Softening | Age at 5 × 10⁸ | Age at 6 × 10⁸ | Shell density excess at the second crossing |
| --- | ---: | ---: | ---: |
| 26.2646 pc | 30.038–30.098 Gyr | 30.331–30.396 Gyr | 27.9–28.6% |
| 13.1323 pc | 29.996–30.014 Gyr | 30.266–30.316 Gyr | 26.0–27.0% |

The crossings use mean density inside 0.5 kpc in M☉/kpc³. The excess compares the 0.5–0.75 kpc shell with the 620-shell Cκ = 0.80 fluid trajectory. On the same fluid grid the 1M runs at 26.26 pc give 27.4% and 27.2%, so doubling the particle number changes the excess by 0.5 and 1.4 percentage points. Halving the softening leaves a substantial difference. Two seeds and two to six outputs after the sampled maximum provide limited evidence for the late decline. Prioritize resolved core and circular-speed scaling across cross sections before fitting conduction.
