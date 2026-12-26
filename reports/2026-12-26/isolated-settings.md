# Isolated run settings · 26 December 2026

[Report](README.md) · [All parameter tables](parameter-tables.md#nori-build) · [Cosmological runs](cosmology-settings.md) · [Review decisions](review.md)

The isolated collapse comparisons use **NORI-3d**. The private NORI-SIDM and independent AREPO-2 cases provide shorter cross-checks. The queued 2M settings come from the staged ICs, binaries and launcher. Their evolution has yet to start.

## Particle runs

N₂₀₀ is the target particle count inside R₂₀₀c. Total count includes the taper out to 5 R₂₀₀c. Each pair uses seeds 42 and 43. The public SIDM runs use σ/m = 30 cm²/g throughout.

| Trajectory | Target N₂₀₀ | Total particles | Particle mass (M☉) | ε (proper pc) | Scattering step factor | Status |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Original and late replay | 500k | 768,282 | 20,000.02 | 52.53 | 0.10 | Measured |
| Tighter late replay | 500k | 768,282 | 20,000.02 | 52.53 | 0.05 | Measured |
| 1M fixed | 1M | 1,536,565 | 10,000.00 | 52.53 | 0.10 | Checkpointed |
| 1M half | 1M | 1,536,565 | 10,000.00 | 26.26 | 0.10 | Checkpointed |
| 2M fixed | 2M | 3,073,130 | 5,000.002 | 26.26 | 0.10 | Queued |
| 2M half | 2M | 3,073,130 | 5,000.002 | 13.13 | 0.10 | Queued |

**How to compare.** Compare 500k with 1M fixed at 52.53 pc, then 1M half with 2M fixed at 26.26 pc. For the softening test compare fixed and half at one particle count. At fixed count each seed shares particle positions across softenings. Velocities are sampled separately in each softened potential. Changing N₂₀₀ changes the particle realization even with the same seed.

## Initial conditions

SoftIsoICs revision `7be38b9` supplies the historical physical-unit generator. The original seed-42 baseline uses the supplied reference IC. The other cases use the reproduced halo. Each binary’s `PARTICLE_MASS` matches the Type 1 mass header. [Exact code-unit values](parameter-tables.md#nori-variations)

| Input | Value |
| --- | --- |
| Density profile | Isotropic NFW, exponential taper outside R₂₀₀c, Eddington velocity sampling |
| M₂₀₀c, c₂₀₀c | 10¹⁰ M☉, 13.08 |
| R₂₀₀c, rₛ, ρₛ | 45.4603 kpc, 3.47556 kpc, 1.10473 × 10⁷ M☉ kpc⁻³ |
| Profile and sampling | 10,000 bins from 10⁻⁵ rₛ to 1,000 R₂₀₀c. Sample from 10⁻⁴ rₛ to 5 R₂₀₀c. |
| Unit system | Physical kpc, 10¹⁰ M☉ and km/s, h = 1. One time unit ≈ 0.9778 Gyr. Internal G = 43,007.1. |

The queued 2M ICs have 1,999,358 and 1,998,809 particles inside R₂₀₀c respectively. The [IC validation](README.md#isolated-halo-and-storage) found one particle inside 4 pc for seed 43 and none for seed 42. Interpret only resolved radii.

## NORI options

**Public revision `bfb26c1`.** The 1M and 2M builds use GCC 13.2, Intel MPI 21.9, HDF5 1.14.6 and CUDA 12.8 targeting sm_90. The [compile-time options](parameter-tables.md#nori-build) and [runtime clocks](parameter-tables.md#nori-runtime) were checked against saved runs. For 2M we checked both CUDA executables and previewed the parameters written by the frozen launcher.

| Choice | Values used |
| --- | --- |
| Gravity | `MULTIPOLE_ORDER = 3` (quadrupoles), `FORCETREE_BUCKET = 8`, randomized domain center |
| Opening and integration | `ERRTOLFORCEACC = 0.0025` (α), `ERRTOLINTACCURACY = 0.005` (η), `ERRTOLTHETA = 0.7` |
| Scattering | Constant cross section, `SIDM_DESNUMNGB = 32`, `SIDM_MAXNUMNGBDEVIATION = 5`, `SIDM_HSML_MAX = 100` kpc. See the table above for `SIDM_DTIMEFACRARE`. |
| Execution | `GPU_CUDA`, `LEAN`, double-precision output. One MPI rank and one GPU per trajectory. Four simultaneous trajectories per resolution job. |
| Runtime | `MaxSizeTimestep = 0.005` (4.89 Myr), `MinSizeTimestep = 0`, `TimeBetStatistics = 0.05`, restart interval 300 wall seconds |

The 500k parent switches from 97.8 to 12.2 Myr output spacing at 28 code units. The 500k replays start from the IC and first save near 31.5 code units, then every 6.11 Myr. The 1M and 2M jobs use 195.6 Myr spacing through output 130 at 25.42 Gyr, then 24.4 Myr. The driver targets output 410 near 32.27 Gyr and may checkpoint earlier. `TimeMax = 64` preserves the integration clock.

### Independent controls

- **500k seed 42.** Public CDM used `SIDM_CONST_CROSS = 0`. Private NORI-SIDM revision `6069a4ba` used 30 cm²/g with the same gravity and SIDM settings as the public reference and without `LEAN`. Both control clocks end at 8 code units.
- **AREPO-2 isolated check.** Revision `af03ba3f`, 48 MPI ranks, isolated gravity, 52.53 pc softening, α = 0.0025 and η = 0.005. CDM and constant 30 cm²/g runs span 0 to 0.1 code units (97.8 Myr). [Side-by-side options](parameter-tables.md#arepo-build)

## Gravothermal comparison

**GravothermalSIDM revision `fe5ed304`** with the same tapered density and mass profiles. The local integration driver uses backward Euler for heat transport with conductivity fixed during each step and retains the solver’s hydrostatic adjustment. Initial pressure comes from integrating the isotropic Newtonian Jeans equation inward.

| Setting | Value |
| --- | --- |
| Scattering and transport | Constant σ/m = 30 cm²/g. Combine inverse short- and long-mean-free-path conductivities. Vary the long-path coefficient Cκ through 0.70, 0.75, 0.80 and 0.85. |
| Grid | 310 shells, initial radii 0.01 to 65.4 rₛ. Repeat Cκ = 0.80 with 620 shells. |
| Time and accuracy | Adaptive heat steps capped at 0.0625 Myr, with 0.125 Myr comparisons. Hydrostatic radius tolerance 10⁻¹⁰ and up to 20 adjustments. The sweep samples every 25 Myr from 27 Gyr. |
| Profile comparison | On the rising branch match mean density inside 0.5 kpc at 5 and 6 × 10⁸ M☉ kpc⁻³. Independently match the 0.2–0.5 kpc shell at 4.3 × 10⁸ M☉ kpc⁻³. Measure the 0.5–0.75 kpc shell. |

Cκ = 0.80 is the plotting reference. Its calibration remains open. Numerical stopping times do not establish physical collapse times. [Review the proposed comparison](review.md)
