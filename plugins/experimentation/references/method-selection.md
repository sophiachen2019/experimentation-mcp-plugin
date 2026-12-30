# Method selection before sizing

Use `assess_design` to assess the declared design. It computes no numbers and saves no record. Start with what the user already supplied; ask the next relevant unanswered question, not every item below at once.

## Metric and estimand

Ask what each randomized unit contributes and what the denominator counts. A binary conversion rate has one 0/1 outcome per assigned unit. A numeric mean uses an outcome total per assigned unit. Revenue per session with user-level assignment is a ratio of totals: its numerator and denominator vary per user, and the service supports it via `kind: "ratio"` using delta-method variance on unit-level numerator/denominator pairs (without CUPED; sizing requires the per-unit linearized baseline SD). Never relabel a ratio of totals as a continuous mean, average per-user ratios, or analyze sessions independently.

Confirm eligibility before treatment, assignment unit, analysis row unit and any shared account/team dependence. The denominator retains assigned units; selecting only exposed or converted units can change the question.

## Assignment and timing

Ask whether units are independently randomized, randomized in clusters, or not randomized. Observational questions belong in the causal workflow. Different assignment and analysis units need design review; CR1 alone does not establish support. Clustered designs have no cluster-aware power calculator: name that gap before discussing feasibility, even though readout can use valid cluster identifiers.

Ask whether the team can wait for a fixed final horizon or wants to be able to stop early for efficacy. Early stopping is supported only as a pre-registered group-sequential plan (Lan-DeMets spending at 1–4 registered look dates); a descriptive interim report is never a substitute. O'Brien-Fleming keeps the final read close to fixed-horizon power for a few percent more maximum sample; Pocock stops earlier on average but needs more. There is no futility boundary or always-valid continuous monitoring. Operational incident response remains possible under either plan.

## Ramps

If a ramp is planned, ask for stage dates, total enrollment shares, the split between arms at each stage, and whether previously assigned units retain their arm. The service's enrollment steps represent increasing experiment participation with one fixed arm split. Changing arm shares over time is unsupported, even if pooled counts eventually match. Calendar changes combined with unequal time composition can reverse aggregate effects (Simpson's paradox); aggregate SRM cannot rule that out. Do not recommend discarding ramp days or inventing a weighted correction after viewing results.

Sizing needs actual eligible units entering the experiment, not total site traffic. A ramp can make traffic vary; the current calculator takes one daily-traffic assumption. Ask the team for an agreed planning scenario, label its limitation, and do not invent a ramp-aware duration.

## CUPED

For a numeric primary metric, ask whether a relevant pre-treatment covariate exists and whether its history covers the intended population, including new users. Confirm its window and that treatment cannot affect it. Ask about missing history and population changes; an old correlation need not represent a new cohort. Use only a correlation the user supplied for adjusted sizing; otherwise offer unadjusted sizing. Binary and ratio CUPED are unsupported. Guardrails and secondary metrics are unadjusted. Missing-history support is conditional on sufficient observed/missing groups; the assessment does not inspect actual data.

## Long-term holdout intent

Ask now: if this ships, does the team need a long-term control for delayed benefits or harms? Yes, no or undecided is sufficient. If yes, discuss delayed outcome definitions, expected retained control, cohort enrollment, review horizons, retire-by intent and how to avoid control contamination. Ask only what the team can decide; never invent shares, horizons or dates. Delayed outcomes may change what a useful initial test needs to measure.

Keep intent and unresolved decisions in the conversation's hypothesis/design brief, clearly separate from saved plan fields. Registration and holdout sizing occur only after a person records a ship decision; use `experiment-learning` then. Do not register a holdout, reserve live traffic or claim the plan persists a holdout policy. If undecided, carry it to the reviewer before rollout.

## Other method limits

The primary calculator does not size guardrails/noninferiority or the joint launch rule. Use the agreed harm margin as a margin, never as an invented guardrail MDE. If the launch decision depends on safety precision, name the need for a separate calculation by the analyst.

HTE uses registered pre-treatment segments, exploratory segment effects and interaction tests. Ask which groups answer an existing business question; do not discover favorable audiences after seeing results or promise individual-effect modeling. Exploratory findings motivate a new prospective test.
