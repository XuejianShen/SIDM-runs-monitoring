# Cosmological run settings · 26 December 2026

[Report](README.md) · [All parameter tables](parameter-tables.md) · [Isolated runs](isolated-settings.md) · [Review decisions](review.md)

**L15 is the planned production level for Early and Late.** Its fine particle mass is **202.11 M☉**. The proposed 10 pc proper softening cap and the SIDM interaction model still need review. Only parameter previews exist for L15.

## Mass and force resolution

Masses use the entire matter density. Particle counts include the 25% enlargement of the zoom region. Each pair is **Early / Late**, in millions per simulation. The total includes the coarse particles outside the fine region.

| MUSIC level | Fine mass (M☉) | Proper cap (pc) | Fine particles | Total particles | Evidence |
| --- | ---: | ---: | ---: | ---: | --- |
| L11 | 827,841.09 | 344.27 | 0.118 / 0.166 | 2.552 / 2.627 | Pilot ICs |
| L13 | 12,935.02 | 40 | 6.975 / 9.937 | 11.019 / 14.271 | CDM ICs |
| L14 | 1,616.88 | 20 | 55.075 / 78.589 | 62.784 / 87.340 | CDM ICs and Early SIDM test |
| **L15** | **202.11** | **10 proposed** | **≈438 / 625** | **≈458 / 650** | Forecast from the refinement masks |

One additional MUSIC level halves the fine spacing and divides particle mass by eight. In the 38 Mpc/h box the L15 fine spacing is 1.160 ckpc/h, equivalent to 32,768 cells per side locally. The zoom uses lower resolution elsewhere. The measured L14 mass comes from `MassTable[1] × 10¹⁰ / h`. The L15 mass follows by scaling. Read final particle counts from the generated ICs.

**Inside R₂₀₀c at z = 0** we estimate 80.7 million fine particles in Early and 91.6 million in Late. These estimates divide the latest available final CDM masses by 202.11 M☉, using Early L14 (1.631 × 10¹⁰ M☉) and Late L13 (1.851 × 10¹⁰ M☉). Late L14 is still evolving. The final SIDM masses may differ.

### Softening convention

AREPO uses Plummer-equivalent lengths. Set the proper length in pc to `1000 × min(a × SofteningComovingType1, SofteningMaxPhysType1) / h`. For the current proposal, `h = 0.6737`.

| Level | Comoving tag (ckpc/h) | Proper cap tag (kpc/h) | Above z = 1 | At z ≤ 1 |
| --- | ---: | ---: | ---: | ---: |
| L13 | 0.053896 | 0.026948 | 80 comoving pc | 40 proper pc |
| L14 | 0.026948 | 0.013474 | 40 comoving pc | 20 proper pc |
| L15 proposal | 0.013474 | 0.006737 | 20 comoving pc | 10 proper pc |

At the proposed low-redshift cap the spline force becomes Newtonian at 2.8ε = 28 pc. The radius where an inner density profile converges still requires a numerical test. The [class table](parameter-tables.md#arepo-softenings) lists all softenings. Type 2 boundary particles use individual classes scaled with the cube root of mass.

## Initial conditions

- **MUSIC** revision `8c8ff7bb` with local fixes for AREPO header length units and CAMB column handling. Use 2LPT at z = 99, an ellipsoidal mask, `levelmin = 7`, `levelmin_TF = 8`, padding 16 and overlap 4. [All MUSIC settings and seeds](parameter-tables.md#music)
- **Early** uses target 100, shift (45, 28, −5), seeds 5101 through 5109. **Late** uses target 238, shift (11, −37, −41), seeds 6239 through 6247. The levels use each target’s sequence in order from 7 through 15. L11 tested linear mask factors 1.00, 1.15 and 1.25. L13 and L14 used 1.25.
- **Planck 2018 target parameters** retain the supplied phases and values. Ωm = 0.3146, ΩΛ = 0.6854, Ωb = 0.0492, H₀ = 67.37 km s⁻¹ Mpc⁻¹, σ₈ = 0.8101, nₛ = 0.9671. MUSIC normalizes the matter spectrum to σ₈ at z = 0.
- **Transfer function** uses the supplied z = 99 density table at L11. L13, L14 and the L15 preview use the same table plus 18 amplitude-matched CAMB 2.0.5 rows out to 5,200 h/Mpc. The L15 Fourier diagonal requires about 4,692 h/Mpc. The extension uses zero massive-neutrino mass, Nₑff = 3.046 and T<sub>CMB</sub> = 2.7255 K.
- **Dark matter only.** MUSIC uses the baryon density in the transfer model. With `baryons = no`, fine Type 1 and coarse Type 2 particles carry all Ωm. AREPO uses `OmegaBaryon = 0`, periodic boundaries and comoving integration. Coordinates are ckpc/h, masses 10¹⁰ M☉/h and peculiar velocities in km/s are the stored velocities multiplied by √a.

## AREPO physics and numerics

The zooms use AREPO-2 branch `Arepo2_SIDM`, revision `af03ba3f`. The L14 executable uses Intel C++17 with precise floating-point mode, Intel MPI 21.11, HDF5 1.14.6 and FFTW 3.3.10. The [build flags](parameter-tables.md#arepo-build) and [runtime inputs](parameter-tables.md#arepo-runtime) were checked against the saved HDF5 configuration and parameter attributes.

| Setting | Used for the L13 and L14 controls |
| --- | --- |
| Gravity | Hierarchical TreePM, `PMGRID = 256`, `GRIDBOOST = 1`, `RCUT = 5`, `PLACEHIGHRESREGION = 2`, `ENLARGEREGION = 1.2` |
| Force and time integration | Opening criterion 1, `ErrTolForceAcc = 0.0025`, `ErrTolTheta = 0.7`, `ErrTolIntAccuracy = 0.005`. L11 used 0.012 for the last tag. |
| Halo finding | FOF links Type 1, attaches Type 2 and runs SUBFIND with `DesLinkNgb = 20`. Check zero coarse particles within 3 R₂₀₀c around the tracer-selected target. |
| CDM | SIDM disabled. Early and Late use the same numerical parameters at each control level. |
| Early L14 SIDM test only | Same IC as Early CDM. `SIDM = 2` selects Type 1, `SIDM_CONST_CROSS` enables constant σ/m = 30 cm²/g, 32 ± 5 SIDM neighbors, `DtimeFacRare = 0.1`, `SidmTreeAllocFactor = 0.7`. One elastic state, one 0 + 0 → 0 + 0 channel. |

The SIDM test covered z = 99 to 92.90 and one restart. No SIDM step reduction occurred. The ordinary neighbor tags 64 ± 4 are distinct from the SIDM settings. Dense-halo behavior remains untested at L14.

## Execution and output

- The original L11 pilots used 24 MPI ranks. The buffered L11 pilots and L13 controls used 48. L14 used 192 ranks across four nodes. The main CDM runs used `(MultipleDomains, TopNodeFactor) = (4, 3)`, 2,500 MB per rank and one concurrent I/O file. Short and long CDM segments requested restart writes every 900 and 3,600 seconds respectively.
- The [timing trial](README.md#mpi-performance) used one Early L14 CDM checkpoint at step 89,818. It varied the pair through (4, 3), (4, 6) and (8, 3). The benchmark and SIDM startup test used `MaxFilesWithConcurrentIO = 8` and `CpuTimeBetRestartFile = 7200`. The CDM control runs retained (4, 3).
- L13 and L14 request one HDF5 snapshot per scale factor at `0.01, 0.1, 0.25, 0.333333, 0.4, 0.45, 0.475, 0.5, 0.525, 0.55, 0.6, 0.666667, 0.75, 1`. The 15% L11 test used this list. The original and 25% L11 pilots requested `0.01, 0.1, 0.25, 0.5, 0.75, 1`.

## Production review

[Record decisions on the review page](review.md). The proposed L14 comparison uses caps of 10, 20 and 40 pc with matched phases. The corresponding L15 candidates are 5, 10 and 20 pc. Before launch, select the interaction law and output cadence, check contamination and test memory, force accuracy and MPI layout. The L14 per-rank memory budget would exceed node memory at 112 ranks on the proposed 128 GB nodes.
