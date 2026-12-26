# Decisions for review · 26 December 2026

[Evidence](README.md) · [Previous review](../2026-12-24/review.md) · [Overview](../../README.md)

Both [December 24 tests](../2026-12-24/review.md) passed their technical checks. Proposals A, B and D remain open. The isolated runs in C are queued.

[Cosmological settings](cosmology-settings.md) · [Isolated settings](isolated-settings.md) · [Parameter tables](parameter-tables.md)

## A · Repeat the layout comparison

Run (8, 3), (4, 6), then (4, 3) from fresh copies of the same Early L14 CDM checkpoint. Compare elapsed time, tree exchange and wait, decomposition cost and peak memory over the same expansion interval. Keep the current Late job unchanged. If the savings repeat, compare the winner against the baseline on evolved L14 SIDM.

## B · Test L14 SIDM before L15

Check the final Late contamination and tracked core at z = 0. Agree on the interaction model before starting matched runs from the same MUSIC phases at z = 99. Compare 10, 20 and 40 pc proper softening caps with identical output times. Measure central density, velocity dispersion, scattering, timestep limits and memory. Review the L15 initial condition memory estimate and rank layout before committing to production.

## C · Resolve the isolated softening dependence

**Submitted on 26 December.** The four [2M runs](README.md#isolated-halo-and-storage) use seeds 42 and 43 at both 26.26 and 13.13 pc. Use the same matched rising density crossings as before. Retain the four 1M checkpoints while the new runs are pending.

## D · L15 production settings

**Proposed.** Keep the 1.25 mask scale and 202.11 M☉ fine mass. The [L15 parameter preview](parameter-tables.md#arepo-softenings) uses 20 comoving pc above z = 1 and a 10 proper pc cap below it. Review the 5, 10 and 20 pc candidates after the L14 comparison. Record separate decisions for the interaction law, softening, output cadence and memory-tested MPI layout. The 30 cm²/g startup test and the fastest CDM layout do not settle those choices.

## Review record

[Propose an edit](https://github.com/XuejianShen/SIDM-runs-monitoring/edit/main/reports/2026-12-26/review.md) in a pull request. Add one row per decision. In the last column name the target, level, code option and value. Include a link to the evidence for any requested change.

| Proposal | Reviewer | Date | Decision | Conditions or discussion |
| --- | --- | --- | --- | --- |
