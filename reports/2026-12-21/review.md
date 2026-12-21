# Analysis decisions · 21 December 2026

[Monitoring overview](../../README.md) · [Full report](README.md)

These proposals cover how to interpret the runs already in the queue. L15 production settings and the final conductivity calibration remain separate decisions.

## A · How should we follow the Late halo?

**Open.** Use shared particle IDs to keep the primary and secondary distinct through the encounter. Show both branches when the tracer counts are close. Repeat the coarse-particle count inside 3 R₂₀₀c for the final host at z = 0.

[Evidence from the CDM controls](README.md#cosmological-controls) shows that selecting the most tracers at every output would switch branches near z = 2. At z = 1.227 both centers belong to the same group.

## B · How should we judge the NORI resolution test?

**Open.** Compare particle count at fixed softening first, then softening at fixed particle count. Report each seed separately. Measure the 0.5–0.75 kpc shell as the rising mean density within 0.5 kpc crosses 5 and 6 × 10⁸ M☉ kpc⁻³. Repeat the independent 0.2–0.5 kpc matching check. Flag any missing crossings.

[The baseline comparison](README.md#isolated-halo) shows a 31–32% shell excess at the higher stage. A consistent shift across both seeds would help identify sensitivity to resolution. If the difference persists, investigate the model assumptions before expanding the coefficient sweep.

## Record a decision

[Edit this page](https://github.com/XuejianShen/SIDM-runs-monitoring/edit/main/reports/2026-12-21/review.md) and propose the change in a pull request. Update the proposal status as appropriate and add a row below with the proposal letter, your name, date, decision and any conditions. Link the relevant discussion if available. Use a separate row for each review so earlier decisions stay visible.

| Proposal | Reviewer | Date | Decision | Conditions or discussion |
| --- | --- | --- | --- | --- |
