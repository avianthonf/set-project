# How errors compound over long horizons

**Question:** Is agent failure roughly geometric per step (constant hazard), or dominated by a few
unrecoverable "commitment" steps? Each hypothesis predicts a different curve for success vs. task length,
which we can check against METR-style time-horizon data.

## Competing models

| Model | Assumption | Predicted P(success) vs. length `t` |
|---|---|---|
| H1: Geometric / constant hazard | Each step fails independently with prob `p` | `S(t) = exp(-λt)`: log-success linear in `t` |
| H2: Commitment steps | Most steps recoverable; rare irreversible decisions arrive at rate `ρ`, fail w.p. `q` | `S(t) = exp(-ρ q t)`: still exponential, but in *#commitments*, not steps |
| H3: Heterogeneous difficulty | Hazard varies across tasks/agents (frailty) | Mixture of exponentials: heavier-than-exponential tail, `S(t) ~ t^{-k}` possible |
| H4: Recovery with budget | Errors fixable until cumulative damage exceeds a threshold | Sigmoid-like: flat then sharp drop near a critical length |

Key point: H1 and H2 both look exponential in aggregate. Telling them apart needs **within-trajectory**
evidence, not just the endpoint curve.

## Discriminating tests

1. **Curve shape.** Fit exponential, Weibull (`exp(-(t/τ)^k)`), and log-logistic to success vs. human-time.
   - `k ≈ 1`: constant hazard (H1/H2). `k < 1`: decreasing hazard / heterogeneity (H3). `k > 1`: threshold (H4).
   - METR reports a logistic fit in log(task length), i.e. log-logistic, which implies a *decreasing* hazard. That is a point for H3 over pure H1.
2. **Hazard localization.** Annotate failed trajectories with the first irrecoverable step.
   Under H2 failures cluster at identifiable decision points (choice of approach, destructive actions, wrong file/schema);
   under H1 they are spread roughly uniformly.
3. **Recoverability probe.** Inject errors at step `i` and measure P(recovery). H1 predicts high recovery for most
   steps; H2 predicts near-zero recovery at a small subset of steps.
4. **Commitment density.** Count commitment points per task (by annotation or by branching analysis). If success
   tracks #commitments better than wall-clock/human-minutes, that supports H2.
5. **Scaling across models.** Under H1, doubling the horizon needs halving `λ`. Check whether METR's ~7-month
   doubling time corresponds to steady per-step reliability gains or to discrete gains on commitment-heavy tasks.

## Plan

- [ ] Gather data: METR time-horizon task results (per-task success, human-time estimates); any public trajectories.
- [ ] Fit H1/H3/H4 survival models; compare via AIC/held-out likelihood.
- [ ] Simulate: toy agent with tunable per-step error, recovery prob, and commitment rate; see which parameters reproduce the METR curve.
- [ ] Annotate a sample of failed trajectories for first-irrecoverable-step location.
- [ ] Write up: what success-vs-length curve we should expect, and what it implies for horizon extrapolation.

## Open questions

- Is "human time" a good proxy for step count or commitment count?
- Does verification/backtracking turn commitment steps into recoverable ones (shifting H2 to H1)?
- How much of the long tail is task heterogeneity rather than agent behavior?
