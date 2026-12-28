# NORI contraction and GPU time · December 28, 2026

[Dashboard](../../README.md) · [Campaign status](README.md) · [Density and velocities](../2026-12-26/contraction-and-parent.md) · [NORI settings](../2026-12-26/isolated-settings.md) · [All parameters](../2026-12-26/parameter-tables.md)

**At the later rising crossing, the 1M runs with 26.26 pc softening enclose 5 × 10⁸ M☉ at 775–776 pc. The reference fluid calculation gives 860 pc.** In the initial conditions the radii agree within 0.16%. We see the difference in both seeds, and it depends on softening. The 2M trajectories remain queued.

## Comparing the radius of the same enclosed mass

![Radius offsets as functions of enclosed mass at three stages, and the radius enclosing 500 million solar masses in the later comparison for each particle resolution and the fluid calculations.](mass-coordinate.png)

We match stages by the rising mean density inside 0.5 kpc. Here 1M and 2M count particles within the initial reference radius. The earlier and later thresholds are 5 and 6 × 10⁸ M☉ kpc⁻³. At each stage we invert the cumulative mass profile and compare the radius enclosing the same mass. The curves show the two-seed mean and shading spans both seeds. The dashed line in the right panel marks Cκ = 0.80. The symbols for the four fluid calculations are offset vertically for legibility.

| Stage | Fluid radius (pc) | NORI seed 42 (pc) | NORI seed 43 (pc) |
| --- | ---: | ---: | ---: |
| Initial | 1,947.8 | 1,950.8 | 1,946.7 |
| Earlier crossing | 891.1 | 836.3 | 833.3 |
| Later crossing | 859.7 | 775.8 | 775.3 |
| Alternate match using 0.2–0.5 kpc | 895.2 | 851.0 | 851.7 |

These rows use the 310-cell Cκ = 0.80 calculation and 1M particle runs with 26.26 pc softening. The last row uses a separate rising density threshold of 4.3 × 10⁸ M☉ kpc⁻³ in the indicated shell. It samples a different age. Its radius offset is about 4.9%.

- Changing Cκ from 0.70 to 0.85 shifts the later crossing from **35.95 to 29.63 Gyr**, while the radius changes by only **2.2 pc**. The two NORI runs reach it at 30.50 and 30.80 Gyr. Doubling the fluid resolution at Cκ = 0.80 changes it by about 2 pc.
- Halving the particle softening from 52.53 to 26.26 pc increases the radius by 8.4–12.7 pc. The remaining 84 pc gap is too large to explain by adjusting the tested constant coefficient alone. Particle convergence remains open.
- The offset changes sign near the mass used to match the stages. At the later crossing, fixing the mean density within 0.5 kpc fixes the enclosed mass there to 3.14 × 10⁸ M☉. Agreement near that mass follows from the definition.

We rechecked 36 crossings at 29 enclosed masses. For particle snapshots we used the existing shrinking-sphere centers and sorted radii. For fluid outputs we used the shell boundary masses and radii. We interpolated volume in enclosed mass, then volume between the two bracketing outputs. This comparison uses the same underlying profiles as the earlier density test.

## What limits NORI progress

![Per-trajectory timing through the later comparison, sampled peak and last checkpoint. The four preceding simulation jobs spent much longer waiting for a node than running.](nori-timing.png)

The four 1M trajectories ran concurrently, one per H100. Each reached the later threshold after **48–59 minutes** on its cumulative simulation timer. The highest sampled density inside 0.5 kpc occurred after 72–75 minutes. This maximum tracks the chosen aperture during the recorded interval. Establishing a core collapse time requires a separate core measurement.

Roughly 64–66% of integration time followed the sampled peak. During the whole run, gravity took about 79%, scattering about 18–19%, and output plus restarts less than 0.7%. Reducing the number of snapshots would save little for these cases.

The right panel shows elapsed time from scheduler eligibility. The four previous evolution jobs waited 92.9 hours combined and ran 10.8 hours. Waiting accounts for about 90% of those job hours. At noon CST the 2M batch had waited 43.5 hours. It has no measured evolution yet.

## Next decision

Check energy conservation, the three rising crossings and checkpoint integrity for each 2M trajectory. Compare 1M with 2M at 26.26 pc, then 26.26 with 13.13 pc at 2M. Record how many snapshots follow the sampled maximum. If all stages are covered, prioritize the paired comparison before extending every tail. Keep longer coverage where the downturn is ambiguous. No change to the queued job is needed.
