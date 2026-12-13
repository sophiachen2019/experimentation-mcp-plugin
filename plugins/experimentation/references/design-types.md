# Design types

Read the section for the design in hand. Each says what to ask for and what to tell the user.

## Two-arm, binary primary (default)

- MDE is an absolute difference in rates: "3 percentage points", not "3%". If the user says "3%", ask whether they mean
  3 points or 3% relative to the baseline, and record the absolute value.
- Practical threshold: the smallest lift worth shipping; usually at or below the MDE. It is a launch-rule input, not a
  sizing input.

## Two-arm, continuous primary

- Needs the baseline mean **and** standard deviation, in the metric's unit (for example USD per account). Without the
  standard deviation the platform cannot size it: ask for it, or for where it can be found.
- Heavy-tailed metrics (revenue) need more units than their mean suggests; say so if the standard deviation is large
  relative to the mean.

## Multi-arm (3–5 arms)

- Ask which comparisons the decision needs. Common: each treatment vs control; sometimes treatment vs treatment. Every
  registered comparison is corrected together with Holm, so each extra comparison costs power.
- Launch rules are per treatment: which comparisons a treatment must pass to be eligible.
- `estimate_power` reports power per comparison. Say once that a treatment needing two comparisons to pass has lower
  power for its whole rule than for each comparison.

## CUPED (continuous primary only)

- Uses a pre-treatment covariate (usually the same metric in a pre-period) to reduce variance. Ask what the
  covariate is, its window, and whether it is available for every unit.
- `baseline_rho` is the assumed correlation between the covariate and the outcome. Send it only when the user gave
  a value (measured or their guess) and say the sizing depends on it; without one, size without CUPED.
- Readouts show the adjusted estimate beside the unadjusted one.

## Cluster-randomized

Confirm assignment unit, analysis unit, cluster identifiers and likely spillover before selecting methods. The engine's analysis and declared assignment unit must agree; member/session rows under group assignment need design review. Valid repeated cluster identifiers select CR1 readout, but do not repair spillover. There is no cluster-aware power calculator: never present independent-unit sizing as a sufficient design for grouped randomization.

## Post-ship holdout

Ask about long-term intent during initial design; discuss delayed outcomes, retained control, enrollment, horizons and contamination without inventing values. Intent can remain undecided. This is planning context, not a saved holdout policy. After a human ship decision, `experiment-learning` handles the review path and a person registers the holdout.

## Ramps and variable denominators

Read `./method-selection.md`. Enrollment ramps retain one fixed arm split; changing arm shares are unsupported. General ratio-of-totals metrics also have no sizing/estimation path. Use `assess_design` rather than treating these as ordinary numeric means or fixed splits.

## Not supported

Always-valid (continuous-monitoring) sequential tests, futility boundaries, Bayesian analysis, and observational
designs. Pre-registered group-sequential looks are supported. Say so, offer the fixed-horizon or group-sequential plan,
and point observational questions to the causal inference agent.
