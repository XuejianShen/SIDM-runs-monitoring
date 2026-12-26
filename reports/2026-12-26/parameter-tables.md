# Parameter tables · 26 December 2026

[Cosmological runs](cosmology-settings.md) · [Isolated runs](isolated-settings.md) · [Review](review.md)

Use these tables to check individual tags. “On” means a switch was enabled without a numeric value. A dash means the key is absent. Values are in each code’s input units. File locations, machine-specific identifiers and inactive resubmission commands are omitted.

[MUSIC](#music) · [AREPO build](#arepo-build) · [AREPO runtime](#arepo-runtime) · [Softenings](#arepo-softenings) · [NORI build](#nori-build) · [NORI runtime](#nori-runtime)

## MUSIC

L14 initial conditions. `levelmax` follows the requested zoom level. The seed lists retain the unused higher levels. See the [mask and transfer choices](cosmology-settings.md#initial-conditions) for differences between levels.

| Option | Early | Late |
| --- | --- | --- |
| `boxlength` | 38 | 38 |
| `zstart` | 99 | 99 |
| `levelmin` | 7 | 7 |
| `levelmin_TF` | 8 | 8 |
| `levelmax` | 14 | 14 |
| `padding` | 16 | 16 |
| `overlap` | 4 | 4 |
| `align_top` | no | no |
| `baryons` | no | no |
| `use_2LPT` | yes | yes |
| `use_LLA` | yes | yes |
| `periodic_TF` | yes | yes |
| `region` | ellipsoid | ellipsoid |
| `region_point_shift` | 45,   28,   -5 | 11,  -37,  -41 |
| `region_point_levelmin` | 7 | 7 |
| `Omega_m` | 0.3146 | 0.3146 |
| `Omega_L` | 0.6854 | 0.6854 |
| `Omega_b` | 0.0492 | 0.0492 |
| `H0` | 67.37 | 67.37 |
| `sigma_8` | 0.8101 | 0.8101 |
| `nspec` | 0.9671 | 0.9671 |
| `transfer` | camb_file | camb_file |
| `seed[7]` | 5101 | 6239 |
| `seed[8]` | 5102 | 6240 |
| `seed[9]` | 5103 | 6241 |
| `seed[10]` | 5104 | 6242 |
| `seed[11]` | 5105 | 6243 |
| `seed[12]` | 5106 | 6244 |
| `seed[13]` | 5107 | 6245 |
| `seed[14]` | 5108 | 6246 |
| `seed[15]` | 5109 | 6247 |
| `format` | arepo | arepo |
| `arepo_doubleprec` | yes | yes |
| `arepo_longids` | yes | yes |
| `arepo_num_files` | 1 | 1 |
| `arepo_coarsetype` | 2 | 2 |
| `arepo_unitlength` | 3.085678e+21 | 3.085678e+21 |
| `arepo_unitmass` | 1.989e+43 | 1.989e+43 |
| `arepo_unitvel` | 100000 | 100000 |
| `fft_fine` | yes | yes |
| `accuracy` | 1e-05 | 1e-05 |
| `pre_smooth` | 3 | 3 |
| `post_smooth` | 3 | 3 |
| `smoother` | gs | gs |
| `laplace_order` | 6 | 6 |
| `grad_order` | 6 | 6 |

## AREPO build

These are the active build options for L13 and L14. The L11 CDM pilots change only `NSOFTTYPES` to 6. The isolated columns cover the short independent AREPO check. NORI supplied the isolated collapse trajectories.

| Option | Zoom CDM | Zoom SIDM test | Isolated CDM | Isolated SIDM |
| --- | --- | --- | --- | --- |
| `NTYPES` | 6 | 6 | 6 | 6 |
| `VORONOI` | on | on | on | on |
| `VORONOI_DYNAMIC_UPDATE` | on | on | on | on |
| `SELFGRAVITY` | on | on | on | on |
| `HIERARCHICAL_GRAVITY` | on | on | — | — |
| `ALLOW_DIRECT_SUMMATION` | on | on | — | — |
| `DIRECT_SUMMATION_THRESHOLD` | 500 | 500 | — | — |
| `NSOFTTYPES` | 10 | 10 | 2 | 2 |
| `MULTIPLE_NODE_SOFTENING` | on | on | — | — |
| `INDIVIDUAL_GRAVITY_SOFTENING` | 4 | 4 | — | — |
| `PMGRID` | 256 | 256 | — | — |
| `RCUT` | 5 | 5 | — | — |
| `PLACEHIGHRESREGION` | 2 | 2 | — | — |
| `ENLARGEREGION` | 1.2 | 1.2 | — | — |
| `GRIDBOOST` | 1 | 1 | — | — |
| `PM_ZOOM_OPTIMIZED` | on | on | — | — |
| `DOUBLEPRECISION` | 1 | 1 | 1 | 1 |
| `DOUBLEPRECISION_FFTW` | on | on | — | — |
| `NGB_TREE_DOUBLEPRECISION` | on | on | on | on |
| `INPUT_IN_DOUBLEPRECISION` | on | on | on | on |
| `OUTPUT_IN_DOUBLEPRECISION` | on | on | on | on |
| `OUTPUT_COORDINATES_IN_DOUBLEPRECISION` | on | on | on | on |
| `IDS_64BIT` | on | on | on | on |
| `FOF` | on | on | — | — |
| `FOF_PRIMARY_LINK_TYPES` | 2 | 2 | — | — |
| `FOF_SECONDARY_LINK_TYPES` | 4 | 4 | — | — |
| `SUBFIND` | on | on | — | — |
| `HAVE_HDF5` | on | on | on | on |
| `GADGET2_HEADER` | on | on | on | on |
| `REDUCE_FLUSH` | on | on | on | on |
| `DEBUG` | on | on | on | on |
| `SIDM` | — | 2 | — | 2 |
| `SIDM_CONST_CROSS` | — | on | — | on |
| `GRAVITY_NOT_PERIODIC` | — | — | on | on |
| `SHIFT_BY_HALF_BOX` | — | — | on | on |
| `TREE_BASED_TIMESTEPS` | — | — | on | on |

## AREPO runtime

The zoom columns use the L14 control and startup test inputs. The L13 controls share L14’s dynamical parameters except for softening. L11 used `ErrTolIntAccuracy = 0.012`. The checkpoint intervals for short and long segments differ. [MPI tests and segment overrides](cosmology-settings.md#execution-and-output) give the exceptions. Gas and mesh fields are present in the inputs even for these dark-matter-only runs.

| Option | Zoom CDM | Zoom SIDM test | Isolated CDM | Isolated SIDM |
| --- | --- | --- | --- | --- |
| `SnapshotFileBase` | snap | snap | snap | snap |
| `ICFormat` | 3 | 3 | 3 | 3 |
| `SnapFormat` | 3 | 3 | 3 | 3 |
| `FlushCpuTimeDiff` | 120 | 120 | 120 | 120 |
| `ResubmitOn` | 0 | 0 | 0 | 0 |
| `MaxMemSize` | 2500 | 2500 | 2500 | 2500 |
| `TimeBegin` | 0.01 | 0.01 | 0 | 0 |
| `TimeMax` | 1 | 1 | 0.1 | 0.1 |
| `ComovingIntegrationOn` | 1 | 1 | 0 | 0 |
| `PeriodicBoundariesOn` | 1 | 1 | 0 | 0 |
| `CoolingOn` | 0 | 0 | 0 | 0 |
| `StarformationOn` | 0 | 0 | 0 | 0 |
| `Omega0` | 0.3146 | 0.3146 | 1 | 1 |
| `OmegaLambda` | 0.6854 | 0.6854 | 0 | 0 |
| `OmegaBaryon` | 0 | 0 | 0 | 0 |
| `HubbleParam` | 0.6737 | 0.6737 | 1 | 1 |
| `BoxSize` | 38000 | 38000 | 1000 | 1000 |
| `OutputListOn` | 1 | 1 | 1 | 1 |
| `TimeBetSnapshot` | 0 | 0 | 0.05 | 0.05 |
| `TimeOfFirstSnapshot` | 0 | 0 | 0 | 0 |
| `TimeBetStatistics` | 0.01 | 0.01 | 0.01 | 0.01 |
| `NumFilesPerSnapshot` | 1 | 1 | 1 | 1 |
| `MaxFilesWithConcurrentIO` | 1 | 8 | 1 | 1 |
| `TypeOfTimestepCriterion` | 0 | 0 | 0 | 0 |
| `ErrTolIntAccuracy` | 0.005 | 0.005 | 0.005 | 0.005 |
| `CourantFac` | 0.3 | 0.3 | 0.3 | 0.3 |
| `MaxSizeTimestep` | 0.01 | 0.01 | 0.005 | 0.005 |
| `MinSizeTimestep` | 1e-10 | 1e-10 | 0 | 0 |
| `InitGasTemp` | 0 | 0 | 0 | 0 |
| `MinGasTemp` | 5 | 5 | 0 | 0 |
| `MinimumDensityOnStartUp` | 1e-20 | 1e-20 | 0 | 0 |
| `LimitUBelowThisDensity` | 0 | 0 | 0 | 0 |
| `LimitUBelowCertainDensityToThisValue` | 0 | 0 | 0 | 0 |
| `MinEgySpec` | 0 | 0 | 0 | 0 |
| `TypeOfOpeningCriterion` | 1 | 1 | 1 | 1 |
| `ErrTolTheta` | 0.7 | 0.7 | 0.7 | 0.7 |
| `ErrTolForceAcc` | 0.0025 | 0.0025 | 0.0025 | 0.0025 |
| `MultipleDomains` | 4 | 4 | 4 | 4 |
| `TopNodeFactor` | 3 | 3 | 2.5 | 2.5 |
| `ActivePartFracForNewDomainDecomp` | 0.01 | 0.01 | 0.01 | 0.01 |
| `DesNumNgb` | 64 | 64 | 64 | 64 |
| `MaxNumNgbDeviation` | 4 | 4 | 4 | 4 |
| `UnitLength_in_cm` | 3.085678e+21 | 3.085678e+21 | 3.08568e+21 | 3.08568e+21 |
| `UnitMass_in_g` | 1.989e+43 | 1.989e+43 | 1.989e+43 | 1.989e+43 |
| `UnitVelocity_in_cm_per_s` | 100000 | 100000 | 100000 | 100000 |
| `GravityConstantInternal` | 0 | 0 | 43007.1 | 43007.1 |
| `GasSoftFactor` | 1.5 | 1.5 | 1.5 | 1.5 |
| `CellShapingSpeed` | 0.5 | 0.5 | 0.5 | 0.5 |
| `CellShapingFactor` | 1 | 1 | 2.25 | 2.25 |
| `ErrTolThetaSubfind` | 0.7 | 0.7 | — | — |
| `DesLinkNgb` | 20 | 20 | — | — |
| `SIDMDesNumNgb` | — | 32 | — | 32 |
| `SIDMMaxNumNgbDeviation` | — | 5 | — | 5 |
| `DtimeFacRare` | — | 0.1 | — | 0.1 |
| `CrossSectionPerMass_in_cgs` | — | 30 | — | 30 |
| `SidmTreeAllocFactor` | — | 0.7 | — | 0.7 |
| `OmegaCurvature` | — | — | 0 | 0 |
| `TimestepSnapshotAlignment` | — | — | 0.000390625 | 0.000390625 |
| `NumberOfGlobalTimestepsToStopAfter` | — | — | 0 | 0 |

### Time limits by segment

Both tags use seconds. The launcher calculates the long CDM budget from the time remaining in the allocation. Values here come from the recorded parameter files at the time of review.

| Run | `CpuTimeBetRestartFile` | `TimeLimitCPU` |
| --- | --- | --- |
| L11 CDM | 900 | 4300, 4304, 6600 |
| L13 CDM | 900 | 6600 |
| L13 CDM | 3600 | 199052, 199054 |
| L14 CDM | 900 | 6600 |
| L14 CDM | 3600 | 199025, 199031, 199032, 199034, 199037, 199038, 199040 |
| L14 SIDM test | 7200 | 1400 |
| L14 MPI comparison | 7200 | 2150 |
| Isolated AREPO | 900 | 4800 |

## AREPO softenings

Zoom lengths are in ckpc/h for `SofteningComovingType` and proper kpc/h for `SofteningMaxPhysType`. The isolated columns use kpc. The L15 column is a **parameter preview** at the candidate 10 pc cap. See the [physical interpretation](cosmology-settings.md#mass-and-force-resolution).

| Option | L11 | L13 | L14 | L15 proposal | Isolated |
| --- | --- | --- | --- | --- | --- |
| `SofteningComovingType0` | 0.4638671875 | 0.053896 | 0.026948 | 0.013474 | 0.0525292058839983 |
| `SofteningMaxPhysType0` | 0.23193359375 | 0.026948 | 0.013474 | 0.006737 | 0.0525292058839983 |
| `SofteningTypeOfPartType0` | 0 | 0 | 0 | 0 | 0 |
| `SofteningComovingType1` | 0.4638671875 | 0.053896 | 0.026948 | 0.013474 | 0.0525292058839983 |
| `SofteningMaxPhysType1` | 0.23193359375 | 0.026948 | 0.013474 | 0.006737 | 0.0525292058839983 |
| `SofteningTypeOfPartType1` | 1 | 1 | 1 | 1 | 1 |
| `SofteningComovingType2` | 0.927734375 | 0.107792 | 0.053896 | 0.026948 | — |
| `SofteningMaxPhysType2` | 0.4638671875 | 0.053896 | 0.026948 | 0.013474 | — |
| `SofteningTypeOfPartType2` | 2 | 2 | 2 | 2 | 1 |
| `SofteningComovingType3` | 1.85546875 | 0.215584 | 0.107792 | 0.053896 | — |
| `SofteningMaxPhysType3` | 0.927734375 | 0.107792 | 0.053896 | 0.026948 | — |
| `SofteningTypeOfPartType3` | 2 | 2 | 2 | 2 | 1 |
| `SofteningComovingType4` | 3.7109375 | 0.431168 | 0.215584 | 0.107792 | — |
| `SofteningMaxPhysType4` | 1.85546875 | 0.215584 | 0.107792 | 0.053896 | — |
| `SofteningTypeOfPartType4` | 2 | 2 | 2 | 2 | 1 |
| `SofteningComovingType5` | 7.421875 | 0.862336 | 0.431168 | 0.215584 | — |
| `SofteningMaxPhysType5` | 3.7109375 | 0.431168 | 0.215584 | 0.107792 | — |
| `SofteningTypeOfPartType5` | 2 | 2 | 2 | 2 | 1 |
| `SofteningComovingType6` | — | 1.724672 | 0.862336 | 0.431168 | — |
| `SofteningMaxPhysType6` | — | 0.862336 | 0.431168 | 0.215584 | — |
| `SofteningComovingType7` | — | 3.449344 | 1.724672 | 0.862336 | — |
| `SofteningMaxPhysType7` | — | 1.724672 | 0.862336 | 0.431168 | — |
| `SofteningComovingType8` | — | 6.898688 | 3.449344 | 1.724672 | — |
| `SofteningMaxPhysType8` | — | 3.449344 | 1.724672 | 0.862336 | — |
| `SofteningComovingType9` | — | 13.797376 | 6.898688 | 3.449344 | — |
| `SofteningMaxPhysType9` | — | 6.898688 | 3.449344 | 1.724672 | — |

## NORI build

The reference column uses 500k particles inside R₂₀₀, `SIDM_DTIMEFACRARE = 0.10` and 52.53 pc softening. All public resolution cases share the options below except for the variations listed next. See [the experiment design](isolated-settings.md#particle-runs).

| Option | NORI-3d reference |
| --- | --- |
| `PARTICLE_MASS` | 2.00000211710776e-06 |
| `SOFTENING_LENGTH` | 0.0525292058839983 |
| `GRAVITY_CONSTANT_INTERNAL` | 43007.1 |
| `MULTIPOLE_ORDER` | 3 |
| `FORCETREE_BUCKET` | 8 |
| `ERRTOLFORCEACC` | 0.0025 |
| `ERRTOLINTACCURACY` | 0.005 |
| `ERRTOLTHETA` | 0.7 |
| `SIDM_HSML_MAX` | 100 |
| `SIDM_DESNUMNGB` | 32 |
| `SIDM_MAXNUMNGBDEVIATION` | 5 |
| `SIDM_DTIMEFACRARE` | 0.1 |
| `RANDOMIZE_DOMAINCENTER` | on |
| `OUTPUT_IN_DOUBLEPRECISION` | on |
| `UNIT_LENGTH_IN_CM` | 3.08568e+21 |
| `UNIT_MASS_IN_G` | 1.989e+43 |
| `UNIT_VELOCITY_IN_CM_PER_S` | 100000 |
| `SIDM_CONST_CROSS` | 30 |
| `LEAN` | on |
| `GPU_CUDA` | on |

### NORI variations

| Run | `PARTICLE_MASS` | `SOFTENING_LENGTH` | `SIDM_CONST_CROSS` | `SIDM_DTIMEFACRARE` | `LEAN` |
| --- | --- | --- | --- | --- | --- |
| 500k reference | 2.0000021171077624e-06 | 0.052529205883998342 | 30.0 | 0.1 | on |
| 500k tighter timestep | 2.0000021171077624e-06 | 0.052529205883998342 | 30.0 | 0.05 | on |
| 500k CDM | 2.0000021171077624e-06 | 0.052529205883998342 | 0 | 0.1 | on |
| 500k private check | 2.0000021171077624e-06 | 0.052529205883998342 | 30.0 | 0.1 | — |
| 1M fixed | 1.0000004077509159e-06 | 0.052529205883998342 | 30.0 | 0.1 | on |
| 1M half | 1.0000004077509159e-06 | 0.026264602941999171 | 30.0 | 0.1 | on |
| 2M fixed · queued | 5.0000020387545797e-07 | 0.026264602941999171 | 30.0 | 0.1 | on |
| 2M half · queued | 5.0000020387545797e-07 | 0.013132301470999586 | 30.0 | 0.1 | on |

## NORI runtime

Shared runtime tags for the 500k and 1M trajectories and the staged 2M launch. The 2M job has no measured outputs yet. `TimeLimitCPU` varies with remaining wall time. Each launch subtracts a 120 s reserve. NORI requests a checkpoint at 85% of that budget.

| Option | Value |
| --- | --- |
| `SnapshotFileBase` | snapshot |
| `NumFilesPerSnapshot` | 1 |
| `MaxFilesWithConcurrentIO` | 0 |
| `MaxMemSize` | 2048 |
| `MaxMemSizeNode` | 8192 |
| `GpuMaxMemSize` | 4096 |
| `CpuTimeBetRestartFile` | 300 |
| `TimeBegin` | 0 |
| `MaxSizeTimestep` | 0.005 |
| `MinSizeTimestep` | 0 |
| `TimeBetStatistics` | 0.05 |

### Snapshot clocks

The scheduler uses `TimeOfFirstSnapshot + output index × TimeBetSnapshot`. The first saved time can fall just after the requested time. The driver can stop at a checkpoint before `TimeMax`. All times in the table are code units.

| Trajectory | `TimeMax` | `TimeBetSnapshot` | `TimeOfFirstSnapshot` |
| --- | --- | --- | --- |
| 500k CDM and private SIDM controls | 8 | 0.1 | 0 |
| 500k public parent · through output 280 | 32 | 0.1 | 0 |
| 500k public parent · from output 281 | 32 | 0.0125 | 24.5 |
| 500k collapse replay · from output 000 | 64 | 0.00625 | 31.5 |
| 1M and queued 2M · through output 130 | 64 | 0.2 | 0 |
| 1M and queued 2M · from output 131 | 64 | 0.025 | 22.75 |

[Back to report](README.md) · [Review settings](review.md)
