# Decisions for review · 24 December 2026

[Evidence](README.md) · [Earlier proposals](../2026-12-21/review.md) · [Overview](../../README.md)

## A · Two short cosmological tests

**Submitted on 24 December.** Both tests were queued at 23:30 CST. They run independently of the CDM controls. Review the checkpoint and timing results before extending either test.

1. **L14 SIDM startup and restart.** Start Early at z = 99 with the same validated MUSIC initial conditions as CDM. Use a constant 30 cm²/g as a technical test case, a 20 pc proper softening cap and scattering on fine particles only. Check that the expected 55,074,904 particles participate, that SIDM steps run, and that time advances after a verified checkpoint reload.
2. **MPI performance.** From identical copies of the latest Early CDM checkpoint, compare (MultipleDomains, TopNodeFactor) of (4, 3), (4, 6) and (8, 3) on the same four nodes. Compare elapsed time over the same expansion interval after warmup. Repeat a promising result before changing any science run.

The tests leave the production interaction model and softening undecided. Before starting L15, review the final contamination checks, measure memory and timing on a production layout, and compare force softenings in L14 SIDM.

## B · What should the next isolated runs measure?

**Open.** Preserve the four restart sets. Prioritize a matched particle-count test at the smaller 26.26 pc softening before extending all four trajectories to a common final age. Keep the two seeds and compare the same rising crossings. If the goal shifts to post-peak evolution, choose a physical stopping criterion and cost it from the late timesteps.

The [resolution results](README.md#isolated-halo) show an effect of softening on both the peak and the later shell-density excess. A single fitted conductivity would obscure that sensitivity.

## Review record

[Edit this page](https://github.com/XuejianShen/SIDM-runs-monitoring/edit/main/reports/2026-12-24/review.md) and propose the change in a pull request. Add one row per review with the proposal, reviewer, date, decision and any conditions. Keep previous entries intact.

| Proposal | Reviewer | Date | Decision | Conditions or discussion |
| --- | --- | --- | --- | --- |
