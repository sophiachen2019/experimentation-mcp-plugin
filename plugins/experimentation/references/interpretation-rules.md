# Interpretation rules (all experimentation skills)

The platform computes every number. These rules govern what you may say about them.

## No peeking at running tests

For an experiment that is `scheduled`, `enrolling` or `maturing`:

- Use `health_check` (integrity, sample ratio, exposure, maturity, data freshness). It never returns effects.
- Do not call `get_report` on its interim reports and do not state any of their effects, rates or differences, even
  labelled descriptive. Do not speculate about which arm is ahead or whether a gap could be chance.
- Give health, the date it matures (`matures_at`), and why effects wait: reading them early and acting on them biases
  the result.
- Only when the user asks for a specific interim report by id or date may you show it: call `get_report` with
  `allow_interim` true and give its figures as descriptive, with that caveat. Never offer, suggest or name an interim
  report yourself, and never treat "what does the interim say?" as that request: say an interim exists only as a
  descriptive record, that its effects are not relayed before the horizon because acting on them biases the decision,
  and that a person can read it on the portal's Reports page.

### Registered sequential looks (group_sequential plans only)

A plan with `inference: group_sequential` registers look dates (`sequential.looks`) before launch; `readiness` gives
its `stopping_rule`. The first report at or after each look date is that look, and the report's `sequential` shows
`look_taken` (or `registered_look` in the tool view).

- A registered look report is readable with `get_report` without `allow_interim`. Quote verbatim the repeated
  interval, `z`, `boundary_z` and whether the boundary was crossed. There is no p-value at a look; never compute one.
- Boundary crossed in the benefit direction, threshold met and guardrails safe (`status` `supports_review`): say the
  plan's early-stop rule is met and that a person decides whether to stop, after a health review. Not crossed: say
  the look did not meet the boundary and the test continues to the next look or the final read. Never call it a
  trend, "almost significant" or a reason to add a look.
- Reports between looks, and every interim of a fixed-horizon plan, follow the no-peeking rules above. Do not
  suggest running a report early to "catch" a look, adding looks, or switching a running plan to sequential: the
  method is fixed at approval, and amending it after outcomes blocks confirmatory claims.

## Reading a report

The evidence rules (`./evidence-rules.md`, also generated into every skill) say what to report. In the tool results:

- Current evidence is the most recent **final** report whose `stale` is false.
- **Gates first.** A report's gates: any check that is `block`, or its status `blocked`. Launch-readiness gaps come
  from `readiness`: caveats; never withhold a valid report's results because of them.
- Guardrail harm is `harm_observed` true; a guardrail is safe when its status is `safe`, and `inconclusive` fails the
  launch rule.
- The launch rule's result is `ship_eligible` and each candidate's `eligible`.
- **Figures verbatim.** Effects, intervals and Holm-adjusted p-values exactly as reported; binary effects in
  percentage points.
- Synthetic or simulated data: `data_mode`. An amendment after outcomes blocks confirmatory claims.

## Scope

Frequentist analysis of randomized experiments with 2–5 fixed arms: fixed horizon by default, or a pre-registered
group-sequential plan (Lan-DeMets O'Brien-Fleming or Pocock efficacy boundaries at 1–4 registered looks). Always-valid
continuous monitoring, futility boundaries, Bayesian and observational analyses are out of scope: say so, offer a
supported path, and send observational questions to the causal inference agent.
