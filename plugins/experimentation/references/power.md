# Power and duration

## What to send

- Before any plan exists: `estimate_power` with `sizing` (arm names, primary metric, daily traffic). It needs no
  title, dates or hypothesis, so never invent placeholders to size. Send only what the user gave: arm names alone
  (the platform splits equally), a `{arm: share}` map only for a split the user chose; `target_power`, `alpha` and
  `baseline_rho` only if the user gave them.
- Saved plan: `estimate_power` with `experiment_id` and only the changed assumptions.
- Unsaved full plan: `estimate_power` with `spec`.
- No split given yet: send arm names alone. The result's `platform_defaults` names what the platform supplied
  (an equal split, power 0.8, no CUPED); tell the user those were defaults they can change.
- A range (several MDEs or traffic levels): one call per value. Report each result as returned.

## What to report

From the result, verbatim: total units, units per arm, enrollment days, days including the outcome window
(maturation). The sizing's inputs (target power, alpha, baseline, standard deviation, MDE, daily traffic, CUPED
correlation) are under `assumptions` in the same result: quote them from there, never from memory or a template
default. Then the caveats, once each:

- Power is per registered comparison, not for the whole launch rule.
- A CUPED correlation (`baseline_rho`) is an assumption until measured.
- Guardrails are not sized, so pass no `mde` for them: baseline, window and harm margin only. At this sample size the test may not be able to rule out a drop as large as the margin,
  and then the guardrail stays `inconclusive` and the launch rule fails.

**Whole weeks are the recommended default.** When enrollment isn't a whole number of weeks, the result's
`weekly_cycles` gives the full-week option (`recommended_enrollment_days`, `recommended_days_with_maturation`) and a
`note` explaining it. Recommend it, quoting those figures and the note; the user decides. Never compute a rounded
duration yourself, and never propose a minimum the result doesn't state.

**Holidays.** With enrollment dates, the result's `holidays` lists holidays and seasonal periods in the enrollment
window (`in_enrollment`) and in the outcome windows after it (`in_outcome_windows`), with a `note`. When any are listed,
name them and say the effect may not carry over to a normal week or to general availability; offer to move the dates
if the user wants. Without dates, say holidays will be checked once dates are set. Readiness repeats this as a
`calendar` warning; it never blocks approval.
With CUPED, `without_cuped` gives the unadjusted total and enrollment days, and the differences (`extra_units`,
`extra_enrollment_days`, and a `note` stating them): put the two side by side and, if the difference matters, quote
those fields or the note. Never subtract the figures yourself.

## When it doesn't fit

Name the gap in the user's terms ("about 9 weeks at 2,000 a day; you wanted 4"), then the levers, and let them choose:

| Lever | Effect |
| --- | --- |
| Larger MDE | Fewer units; only bigger effects detectable |
| Fewer arms or comparisons | Less multiplicity correction, more units per arm |
| Longer enrollment | Same sample, more calendar time |
| CUPED (continuous only) | Fewer units if the covariate correlates well |

Never pick a lever for them and never change a saved plan without showing it first.

If a plan proceeds with fewer units than recommended, say it will likely be underpowered and that an inconclusive
result will then be expected, not evidence of no effect.

## Check design support first

Use `assess_design` before sizing when metric construction, assignment, allocation or stopping intent is unclear. For ratio metrics (`kind: "ratio"`), pass the per-unit linearized baseline SD in `baseline_sd`. The calculator has no cluster-aware, ramp-aware or guardrail power path. For a group-sequential plan, pass the spec: the result's `sequential` block gives the fixed-horizon total, the inflation factor, each look's boundary and planned information fraction (uniform enrollment assumed), and the expected sample under the MDE; `total_units` is then the maximum sample. Its daily traffic must describe units actually entering the experiment. For variable enrollment, use only a team-agreed constant-traffic scenario and retain that limitation; never imply the result integrated the ramp schedule.
