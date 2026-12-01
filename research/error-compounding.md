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

## Prior work (literature pass, 2026-12-01)

**Aggregate curve shape (METR data)**
- METR, *Measuring AI Ability to Complete Long Tasks* ([arXiv 2503.14499](https://arxiv.org/abs/2503.14499)): logistic in log2(human minutes), i.e. log-logistic; horizon doubles ~7 months. Run-level data: [METR/eval-analysis-public](https://github.com/METR/eval-analysis-public) (`reports/time-horizon-1-*/data/raw/runs.jsonl`).
- Ord, [half-life](https://arxiv.org/abs/2505.05115): constant-hazard (exponential) model fits roughly; proposed as null hypothesis (= H1 at the human-minute level).
- Hamilton, [Peto's Paradox and AI agents](https://gushamilton.github.io/lab/2026/01/23/petos-paradox-ai-agents/) and Ord's [follow-up](https://www.tobyord.com/writing/hazard-rates-for-ai-agents-decline): Weibull fits give k ≈ 0.6 for models, ≈ 0.37 for humans; k flat across model generations, improvement comes via λ. Weibull vs log-logistic tie on BIC but disagree ~20× at the 99% horizon.
- Zhao, [Within-task hazards… unidentified by time-horizon curves](https://arxiv.org/abs/2611.32415): any log-logistic curve with β ≤ 1 is a mixture of constant-hazard curves, so the cross-sectional curve **cannot** distinguish declining hazard from task heterogeneity (H1 vs H3). Repeated runs identify it: P(both of two runs succeed) is the single-run curve shifted by 1/k on the log2 axis. On METR data, intervals suggest k > 1 (rising within-task hazard) for TH1.0 frontier models, under unverifiable assumptions.
  → **Correction to the curve-shape test above:** k < 1 from the aggregate fit is not evidence for decreasing hazard; it is confounded with heterogeneity.

**Within-trajectory dynamics**
- Sinha et al., [The Illusion of Diminishing Returns](https://arxiv.org/abs/2509.09677) (ICLR 2026, [code](https://github.com/long-horizon-execution/measuring-execution)): per-step accuracy falls over turns; *self-conditioning*: errors in context raise later error rates (cascading, not memoryless). Thinking mitigates it.
- [Beyond pass@1](http://arxiv.org/abs/2603.29231): decay faster than geometric; positive inter-step error correlation.
- Arbuzov et al., [Beyond Exponential Decay](https://arxiv.org/abs/2505.24187): errors concentrate at sparse "key tokens" (5–10%), a two-rate model (the token-level analogue of H2). Position paper, synthesizes rather than measures.
- Miranda, [AR error compounding: real or fiction?](https://cs.stanford.edu/people/brando9/2026/05/26/ar-error-compounding-real-or-fiction.html): LeCun's (1−e)^n needs independent, unrecoverable errors; proposes a recoverable on/off-manifold Markov model (closest published analogue of the G/B/D chain).
- Meyerson et al., [MAKER: million-step task with zero errors](https://arxiv.org/abs/2511.09030): with decomposition + per-step voting, per-step error is driven down enough that geometric compounding is beaten on Towers of Hanoi; evidence that error *correction* changes the scaling law.

**Locating the decisive step**
- Zhang et al., [Which Agent Causes Task Failures and When?](https://arxiv.org/abs/2505.00212) (Who&When): formal *decisive error* = earliest step whose counterfactual fix flips failure to success; this is our "fatal step". Who&When Pro uses error injection into successful traces. AgentRx annotates "first unrecoverable critical failure". Step-level attribution accuracy is still low (~30–70%).

**Theory background**
- Ross & Bagnell (2010), [Efficient Reductions for Imitation Learning](https://proceedings.mlr.press/v9/ross10a.html): behaviour cloning's cost grows O(T²ε) from distribution shift; DAgger (recovery data) restores O(Tε).

### What this changes for the project
1. The H1-vs-H2 question is open and recognised; the aggregate METR curve alone can't settle it (Zhao). Repeated-run analysis on METR run data is a concrete, cheap first experiment.
2. Evidence already points away from memoryless steps: self-conditioning (cascading) and key-token concentration (commitment-like).
3. Our contribution should be the *bridge*: a recoverable-state model whose parameters (error, recovery, fatality, commitment density) predict the METR curve, estimated from decisive-step annotations.
