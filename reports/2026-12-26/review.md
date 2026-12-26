# Decisions for review · 26 December 2026

[Evidence](README.md) · [Previous review](../2026-12-24/review.md) · [Overview](../../README.md)

Both [December 24 tests](../2026-12-24/review.md) passed their technical checks. Proposals A and B remain open. The isolated runs in C are queued.

## A · Repeat the layout comparison

Run (8, 3), (4, 6), then (4, 3) from fresh copies of the same Early L14 CDM checkpoint. Compare elapsed time, tree exchange and wait, decomposition cost and peak memory over the same expansion interval. Keep the current Late job unchanged. If the savings repeat, compare the winner against the baseline on evolved L14 SIDM.

## B · Test L14 SIDM before L15

Check the final Late contamination and tracked core at z = 0. Agree on the interaction model before starting matched runs from the same MUSIC phases at z = 99. Compare 10, 20 and 40 pc proper softening caps with identical output times. Measure central density, velocity dispersion, scattering, timestep limits and memory. Review the L15 initial condition memory estimate and rank layout before committing to production.

## C · Resolve the isolated softening dependence

**Submitted on 26 December.** The four [2M runs](README.md#isolated-halo-and-storage) use seeds 42 and 43 at both 26.26 and 13.13 pc. Use the same matched rising density crossings as before. Retain the four 1M checkpoints while the new runs are pending.

## Review record

[Propose an edit](https://github.com/XuejianShen/SIDM-runs-monitoring/edit/main/reports/2026-12-26/review.md) in a pull request. Add one row per decision.

| Proposal | Reviewer | Date | Decision | Conditions or discussion |
| --- | --- | --- | --- | --- |
