# SIDM run report · 24 December 2026

[Overview](../../README.md) · [Review next steps](review.md) · [21 December comparison](../2026-12-21/README.md)

## Cosmological controls

**Late recovered from the interrupted checkpoint and advanced for another 47 hours.** Both L14 CDM runs wrote new checkpoints. All 192 files per target passed AREPO's checksum and clock checks. The remaining queue covers the current runtime estimates.

| Target | Checkpoint z | Latest catalog | Catalog z | M₂₀₀c (10⁹ M☉) | Nearest coarse particle (R₂₀₀c) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Early | 0.0535 | 012 | 0.334 | 13.37 | 6.15 |
| Late | 0.5105 | 010 | 0.670 | 16.23 | 5.02 |

Checkpoint redshifts describe integration progress. The mass measurements come from earlier saved catalogs. At the last common catalog, z = 0.670, Early had 12.84 billion M☉ and Late had 16.23 billion M☉. The Early and Late labels refer to their initial assembly histories.

![Catalog mass and nearest coarse particle in the two controls. The isolated square at z = 1.11 marks a switch in the Late center.](cosmology.png)

The figure starts at z ≈ 3 and uses scale factor for horizontal spacing. It follows the [previously identified Late branch](../2026-12-21/README.md#cosmological-controls) near z = 2. Across 12 Early and 10 Late outputs, including z = 9, no coarse particle entered 3 R₂₀₀c around the selected host. The smallest recorded separation was 4.80 R₂₀₀c. Final checks at z = 0 remain pending.

### A temporary change of center

At z = 1.227 we tagged the 1,000 innermost fine particles around each of the two bound centers. We then located those same IDs among all bound subhalos. Rank zero denotes the catalog central in this group.

| z | Primary rank | Companion rank | Companion tags in that subhalo | Separation (proper kpc) |
| ---: | ---: | ---: | ---: | ---: |
| 1.227 | 0 | 1 | 1,000 | 53.89 |
| 1.110 | 1 | 0 | 1,000 | 43.06 |
| 0.999 | 0 | 1 | 999 | 24.72 |
| 0.911 | 0 | 1 | 997 | 9.07 |
| 0.811 | 0 | 1 | 997 | 23.51 |
| 0.670 | 0 | 4 | 910 | 1.80 |

At z = 1.110 all 1,000 tags from each center changed catalog rank. At z = 0.999 the original primary was again central. The hollow point in the plot measures the other center. Interpreting the mass change across that point as growth of one continuous object would be misleading.

By z = 0.670 the companion has 27,968 bound fine particles. It still contains 910 of its original 1,000 tags. The other 90 are assigned to the central. Measure profiles around both centers while they remain distinct.

### Computing time

Scaling L13 elapsed times over matching intervals in scale factor gives about 10 more hours for Early and 75–80 for Late, excluding queue waits. These estimates cover CDM only. Over the last 2,048 synchronization steps, tree exchange and waiting accounted for 59.1% of Early runtime and 56.6% of Late. The timer includes synchronization and bookkeeping. Comparing domain decompositions is the next performance test.

## Isolated halo

**The density excess survives the first resolution test.** The four new NORI runs cover both matched density crossings and the subsequent sampled peak. Each stopped at its wall-time checkpoint before the planned 32.27 Gyr endpoint.

![Aperture density during contraction and shell excess at the later matched stage. The two seeds give similar responses to halving the softening.](isolated.png)

On the left, solid lines are seed 42 and dashed lines are seed 43. The dotted fluid curve uses Cκ = 0.80. Its numerical endpoint has no physical interpretation. On the right, the comparison uses only the 0.10 scattering timestep factor. The horizontal labels give the approximate number of particles inside R₂₀₀ and the force softening. At a given particle count the two softenings use the same positions per seed and velocities regenerated for each potential. Different particle counts sample different realizations.

### Matched density comparison

For a 10¹⁰ M☉ halo with σ/m = 30 cm²/g, compare the mean density in the 0.5–0.75 kpc shell to the 310-shell fluid model at the same contraction stage. Each cell gives **100 × (NORI / fluid − 1)** for seeds **42 / 43**. The first two stages use the rising mean density inside 0.5 kpc. The last row uses the rising density in a disjoint shell to exclude the inner 0.2 kpc.

| Matching density (10⁸ M☉ kpc⁻³) | 500k · 52.53 pc | 1M · 52.53 pc | 1M · 26.26 pc |
| --- | ---: | ---: | ---: |
| 5 inside 0.5 kpc | 15.6% / 18.6% | 18.2% / 14.3% | 13.8% / 14.8% |
| 6 inside 0.5 kpc | 32.2% / 30.6% | 32.1% / 30.2% | 26.6% / 26.4% |
| 4.3 at 0.2–0.5 kpc | 16.0% / 18.9% | 16.2% / 14.7% | 15.1% / 14.6% |

At the higher stage, doubling particle count at fixed softening changed the excess by less than 0.4 percentage points for each seed. Halving softening at one million particles reduced it by 5.5 and 3.9 percentage points. The earlier stage has a less consistent response. Against the 620-shell fluid grid used for the later 2M runs, the 1M values at 26.26 pc and the higher stage are 27.4% and 27.2%. Two seeds cannot establish convergence or isolate the cause of the remaining offset.

### Peak timing and numerical checks

| Softening | Seed | Last age (Gyr) | Sampled peak (Gyr) | Peak density (10⁸ M☉ kpc⁻³) | Outputs after peak |
| --- | ---: | ---: | ---: | ---: | ---: |
| 52.53 pc | 42 | 32.047 | 31.680 | 8.08 | 15 |
| 52.53 pc | 43 | 31.754 | 31.412 | 8.01 | 14 |
| 26.26 pc | 42 | 31.118 | 30.923 | 7.39 | 8 |
| 26.26 pc | 43 | 31.412 | 31.216 | 7.36 | 8 |

The Cκ = 0.80 fluid peak at 31.575 Gyr falls between the fixed-softening peaks and later than both smaller-softening peaks. Its density of 6.30 × 10⁸ M☉ kpc⁻³ remains below all four. Keep Cκ provisional.

- All 1,532 snapshot headers passed chronology and particle-count checks. The maximum sampled energy drift relative to the initial total energy was below 0.016% in each run.
- The logs flagged a pair probability above 0.10 on six steps per fixed-softening run and four per smaller-softening run, over roughly 280,000–293,000 steps per trajectory. These counts measure affected steps. They do not quantify the magnitude of each excess.
- The final 24.4 Myr interval took about 17 minutes at fixed softening and 38 minutes at half softening. A longer run would probe the evolution after the peak. It cannot change the rising crossings already measured.

[Review the proposed tests and interpretation](review.md)
