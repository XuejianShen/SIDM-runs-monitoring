# SIDM settings and dwarf benchmarks

29 December 2026 · [Dashboard](../../README.md) · [L14 controls](README.md#buffered-l14-cdm-controls) · [AREPO-2](../2026-12-26/cosmology-settings.md) · [NORI](../2026-12-26/isolated-settings.md) · [Full parameters](../2026-12-26/parameter-tables.md)

**Proposed comparison.** Evolve Early and Late from the buffered L14 MUSIC ICs at z = 99 with **10 cm²/g**, constant, elastic and isotropic. The [AREPO-2 zoom test](https://arxiv.org/html/2607.05504v1#S5.SS4) used 10 in a Milky Way halo. [Elbert et al.](https://arxiv.org/pdf/1412.1477#page=3) used it in both Pippin and Merry. This connects a code validation case to two independent dwarf profiles. **Only our CDM zooms have reached z = 0.** The L15 model remains open.

## What sets the cross section?

The physical model sets σ/m. The scattering rate per particle scales as ρ ⟨(σ/m) v_rel⟩. Neither Planck cosmology nor the MUSIC seeds fix its value.

- **30 cm²/g** reproduces the interaction strength of the [AREPO-2](https://arxiv.org/html/2607.05504v1#S5.SS3) and [NORI](https://arxiv.org/html/2610.37768v1#S4.SS3) isolated collapse tests at M₂₀₀ = 10¹⁰ M☉ and c₂₀₀ = 13.08. The Early L14 startup check reused 30. It recorded 857 scatters and one restart between z = 99 and 92.90. Scattering never limited the timestep.
- **10.06 cm²/g** in the [queued NORI test](../2026-12-28/nori-scaling.md) matches the dimensionless strength σ̂ = (σ/m)ρₛrₛ ≈ 0.0807 of [Yang & Yu’s constant 10 run](https://arxiv.org/pdf/2205.03392#page=16). Using [their halo scales](https://arxiv.org/pdf/2205.03392#page=8) and ours gives 10 × (2.74 × 10⁸ × 0.141)/(1.10473 × 10⁷ × 3.47556) ≈ 10.06. Concentration and scattering algorithms still differ.

In AREPO-2, `SIDM=2` selects equal-mass Type 1 particles by bit mask. Coarse Type 2 particles contribute gravity only. We use one elastic channel, 0 + 0 → 0 + 0. `SIDM_CONST_CROSS` enables the model and `CrossSectionPerMass_in_cgs` sets its value at runtime. NORI sets the number directly in `SIDM_CONST_CROSS` at compile time. The fluid conductivity Cκ is separate.

## Why these numerical settings?

| Setting | Evidence and interpretation |
| --- | --- |
| **32 ± 5 other particles** | Both codes vary the scattering radius to target 27–37 neighbors. More neighbors reduce sampling noise but smooth a larger volume. [AREPO-2 §5](https://arxiv.org/html/2607.05504v1#S5) tested 16, 32 and 64. [NORI §3.3](https://arxiv.org/html/2610.37768v1#S3.SS3) uses 32 ± 5. AREPO’s ordinary 64 ± 4 tags are separate. |
| **C_SIDM = 0.10** | AREPO `DtimeFacRare` and NORI `SIDM_DTIMEFACRARE` target an upper bound on probability per directed pair trial. Each direction carries half the rate. The bound uses previous conditions and can be exceeded. NORI’s first step relies on gravity and the maximum timestep. [AREPO-2 Eq. 18](https://arxiv.org/html/2607.05504v1#S4.SS4) · [NORI §3.4](https://arxiv.org/html/2610.37768v1#S3.SS4) |
| **AREPO `SidmTreeAllocFactor = 0.7`** | Default initial allocation for the neighbor tree. It can grow as needed. It has no role in the scattering rate. |
| **NORI `SIDM_HSML_MAX = 100` kpc** | The original test reached 43.2 kpc. Across 16 snapshots of the four 2M runs, stored search lengths inside the initial R₂₀₀ stayed below 2.62 kpc. At the final outputs 0.38–0.40% were at the cap, all beyond 579 kpc. |
| **Gravity** | Retain α = 0.0025 and η = 0.005 for the comparison. Our NORI quadrupole builds use eight particles per leaf and a tighter opening than the [paper’s α = 0.0081 calibration](https://arxiv.org/html/2610.37768v1#S4.SS1). |

The estimated scattering step limit is `2 C_SIDM / [mₚ W(0,h) max(v_rel σ/m)]`, using the peak of the smoothing kernel W. Halving C_SIDM halves this limit at fixed conditions. Gravity can already require shorter steps.

At 500 pc in the L14 CDM controls, the median distance to the 32nd neighbor is **41.5 pc in Early and 49.3 pc in Late**. These CDM distances illustrate the scattering scale at fixed particle count. The gravitational softening is 20 pc. The scattering radius will change as a core develops.

In the 500k NORI run with seed 43, halving C_SIDM delayed the rising 5 and 6 × 10⁸ M☉/kpc³ crossings inside 500 pc by 45 and 81 Myr. Changing the step sequence also changes scatter realizations. One seed cannot establish a systematic bias.

## Pippin and Merry at redshift zero

![CDM speed and density for four dwarfs. The ratio panels use only Elbert’s two SIDM and CDM pairs.](dwarf-comparison.png)

| CDM control | Mvir (10¹⁰ M☉) | Vmax (km/s) | Vc at 500 pc (km/s) | Vc at 1 kpc (km/s) |
| --- | ---: | ---: | ---: | ---: |
| Early | 1.78 | 51.6 | 35.7 | 44.4 |
| Late | 2.09 | 46.0 | 28.0 | 34.8 |
| Pippin | 0.90 | 37 | ≈23.8 | ≈29.7 |
| Merry | 1.20 | 38 | ≈26.4 | ≈32.3 |

**Late is closer in inner speed.** Both of our halos are more massive. Compare SIDM to **each halo’s own CDM control**. At 500 pc and 10 cm²/g, the circular speed ratios are ≈0.46 and 0.48 for Pippin and Merry. Local density ratios are ≈0.34 and 0.37. These two cases illustrate the size of the effect. Increasing σ/m from 10 to 50 cm²/g raises Pippin’s speed there from ≈11 to 14 km/s, consistent with [mild contraction](https://arxiv.org/pdf/1412.1477#page=5).

**Measurement.** We counted particles around each matched central at output 013 using periodic distances, Vc² = GM(<r)/r and 0.10 dex density shells. Counts reproduce the Bryan–Norman virial masses. The dashboard reports M₂₀₀c separately. Elbert’s masses and peak speeds come from [Table 1](https://arxiv.org/pdf/1412.1477#page=3). We sampled [Fig. 3](https://arxiv.org/pdf/1412.1477#page=5) and [Fig. 4](https://arxiv.org/pdf/1412.1477#page=6) on their logarithmic axes. We could verify only the published profiles for Pippin and Merry. For precision work, request the binned density, enclosed mass, velocity dispersion and convergence radii from the authors. Their cosmology, phases, halo finder and fixed scattering kernel differ from ours.

## Other simulations we can use

**[Download and validation results](public-simulations.md)** cover both Halo104 snapshots, the tracking catalogs and the full Fischer Q series. They include the contribution from heavier particles at each host’s virial radius.

- **Dwarfs at 1 cm²/g.** [Robles et al. Fig. 3](https://arxiv.org/pdf/1706.07514#page=5) adds four pairs, m10b, m10d, m10f and m10k. Use the thin dark-matter-only profiles. Pippin and Merry also have this case.
- **Future LMC zooms.** We downloaded and verified the [SIDM Concerto Halo104 catalogs](https://zenodo.org/records/14933624). At z = 0, host Mvir is 9.13 and 8.71 × 10¹⁰ M☉ in CDM and GroupSIDM. Particle snapshots are available. [GroupSIDM](https://arxiv.org/html/2503.10748v2#S3.SS1) scatters isotropically with a cross section that falls with speed, about 100 cm²/g at dwarf masses.
- **Isolated collapse.** Prioritize the [NORI and AREPO-2 comparison](../2026-12-28/nori-scaling.md). The [NORI](https://arxiv.org/html/2610.37768v1) and [AREPO-2](https://arxiv.org/html/2607.05504v1) papers offer data on request. [Fischer et al.](https://arxiv.org/html/2506.06269v2) provide [50 million particles, ICs and 52 outputs](https://homepages.usm.uni-muenchen.de/mfischer/data/Fischer2025b/isolated/r80_N5e7_RC15_OA5e-4_GT2.5e-2_SL1.0/). Compare scaled core density and radius at matched contraction stages.

## Next test for review

Repeat the contamination check and measure density, speed, velocity dispersion, scatter counts and timestep limits at common epochs. For the denser target, vary one setting at a time around the baseline. Test C_SIDM = 0.05, then 16 and 64 neighbors, then 10 and 40 pc softening. Retain 30 cm²/g for a separate contraction test. [Record the L14 choice separately from L15 approval](../2026-12-26/review.md#review-record).
