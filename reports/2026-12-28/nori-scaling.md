# NORI against earlier particle simulations · December 28, 2026

[Dashboard](../../README.md) · [Run settings](../2026-12-26/isolated-settings.md) · [Full parameters](../2026-12-26/parameter-tables.md) · [GPU time and fluid comparison](nori-diagnostics.md)

**At 26.26 pc softening, the central density reaches the NORI reference milestone about 2–3% later than in the paper. The peak circular speed and its radius follow the particle halo of [Yang et al. (2024)](https://arxiv.org/html/2305.16176v2#S2). Their fitting formula places the peak too far out.** All four trajectories have the same halo and cross section. They test one point in the proposed scaling relation. Changing mass, concentration or cross section remains to be tested.

![NORI core timing and circular speeds compared with the high-resolution NORI benchmark and with the particles and fit of Yang et al.](nori-scaling.png)

## Comparing the same halo with NORI and AREPO-2

We used 892 outputs from four isolated NORI-3d runs. All start with M₂₀₀c = 10¹⁰ M☉, c = 13.08, N₂₀₀ = 10⁶ and σ/m = 30 cm²/g. The two IC seeds are paired across softenings. The reference in [NORI Fig. 30](https://arxiv.org/html/2610.37768v1#S6) reaches ρc/ρs ≈ 100 at about 29.5 Gyr with 100M particles, smaller softening, tighter gravity and an outer cutoff at 3 R₂₀₀c. Our ICs extend to 5 R₂₀₀c.

| Softening | Seed 42 | Seed 43 | Interpretation at the 100-fold crossing |
| --- | ---: | ---: | --- |
| 26.26 pc | 30.07 Gyr | 30.34 Gyr | Both brackets pass our count, gravity and scattering-length checks. |
| 52.53 pc | 30.54 Gyr | 30.21 Gyr | Both brackets fall inside the 147 pc force support. |

We recentered by shrinking spheres and used the [NORI §4.3](https://arxiv.org/html/2610.37768v1#S4.SS3) density test with shells of 100 particles and a 900-particle minimum. We interpolated the first rising crossing with three consecutive samples at or above threshold. A marker is open if the aperture is inside 2.8 ε. We also checked the median SIDM smoothing length and whether the estimate stopped at its particle minimum. At 26.26 pc the crossing brackets span 24.4 Myr each. A five-output median shifts either estimate by less than 50 Myr.

Using [AREPO-2 §5.3](https://arxiv.org/html/2607.05504v1#S5.SS3) thresholds with 50 logarithmic bins per decade, merged to at least 400 particles, gives 30.10 and 30.36 Gyr at 26.26 pc. Those apertures stop at the first eligible bin above 2,500 particles. Treat this as an estimator check. At ρc/ρs = 10⁴, **every 1M NORI aperture lies inside the force support**. The outputs cannot establish a resolved late collapse time.

A separate check follows the ratio of one-dimensional velocity dispersions in the 0.2–0.5 and 1–2 kpc shells. It rises from 0.90–0.91 at 0.39 Gyr to 0.99–1.01 at 4.89 Gyr and 1.02–1.03 at 29.5 Gyr, consistent with the change from a cool to a hot center in Fig. 30.

## Testing the published circular-speed relation

We used [Yang et al. (2024), §2](https://arxiv.org/html/2305.16176v2#S2) without refitting. The initial NFW profile gives Vmax,0 = 39.49 km/s and Rmax,0 = 7.516 kpc. Their C = 0.75 gives tc = 33.26 Gyr for our initial conditions. This is a time normalization. The 100-fold density crossing is a separate observable.

| Age (Gyr) | t/tc | NORI Vmax (km/s) | Fit | NORI Rmax (kpc) | Fit |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 4.89 | 0.147 | 40.45–40.57 | 40.22 | 6.17–6.36 | 7.42 |
| 16.43 | 0.494 | 42.03–42.14 | 41.67 | 4.71–4.83 | 6.47 |
| 26.55 | 0.798 | 45.03–45.29 | 43.71 | 2.54–2.61 | 4.99 |

The lower panels show the two-seed means and ranges from the enclosed-mass circular speed, smoothed with a Gaussian of width 0.04 in ln r. The dotted lines mark the upper right panel, which uses the published density fit integrated in radius. The lower curves use the paper’s separate peak fits.

At 26.55 Gyr, a second centering procedure and a direct search over particle radii give 2.52–2.61 kpc. The speed at 4.99 kpc is still 95.4–95.9% of the peak. The broad maximum amplifies changes in curve shape. Matching the observed Vmax instead of the age still predicts 4.25–4.33 kpc. A simple change of clock cannot align both observables. The discrepancy belongs to the fit, as the published particle profiles show.

### The published particles agree with NORI

We digitized the particle density profiles in [Yang et al., Fig. 1](https://arxiv.org/html/2305.16176v2#S2) and integrated them to get the peak of the circular speed. The table gives its radius relative to the initial value.

| t/tc | Yang et al. particles | NORI, range of four runs | Yang et al. fit |
| ---: | ---: | ---: | ---: |
| 0.09 | 0.854 | 0.863–0.878 | 0.995 |
| 0.18 | 0.825 | 0.817–0.834 | 0.980 |
| 0.35 | 0.724 | 0.713–0.737 | 0.927 |
| 0.50 | 0.647 | 0.624–0.642 | 0.857 |

The digitized radii are uncertain by about 3%. The peak speeds agree to about 0.5% at the same four ages. The paper shows no particle profile near t/tc = 0.80, so our radius of 2.6 kpc at 26.55 Gyr has no direct counterpart. At t/tc = 1 their particles give 0.25 and the fit gives 0.49.

*Corrected December 30. The first version presented the inward shift as a difference from earlier simulations.*

## Next comparison for review

1. Repeat the rotation curves and core measurements at 2M with the same 26.26 pc softening, then with 13.13 pc. Check the whole circular-speed curve alongside its maximum.
2. Use identical ICs for paired **10.06 and 30 cm²/g** trajectories with each seed. The scattering strength (σ/m)ρs rs would be 0.0807 and 0.2406. The first value matches the original constant 10 cm²/g run of [Yang & Yu (2022), Table 1](https://arxiv.org/pdf/2205.03392#page=8) after converting to our halo scales. [Yang et al. §1](https://arxiv.org/html/2305.16176v2#S1) also present a time-rescaled 7.1 cm²/g case. The original BM2 halo has c = 19.7 and a different scattering kernel.
3. Compare the tracks at t/tc = 0.15, 0.5 and 0.8, and at fixed Vmax. Test the approximate inverse cross-section dependence of the time to a common density while the long-mean-free-path assumption holds. Check the local Knudsen number before interpreting departures from that limit. Check timestep sensitivity on the longer runs. A second concentration can then separate halo structure from cross-section dependence.

These are proposed runs. The queued 2M runs retain their existing parameters. The fluid profiles remain a secondary diagnostic.
