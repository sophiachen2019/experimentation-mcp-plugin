# Review checklist

Fill from `inspect` and `readiness`. Status: met / not met / not checked.

| # | Item | Source | Status |
| --- | --- | --- | --- |
| 1 | Decision question, target population and eligibility are set | readiness `context`, `eligibility` | |
| 2 | Every arm has an experience description | readiness `experiences` | |
| 3 | Confirmatory metrics use certified catalog definitions (or no catalog is in force) | readiness `metric_catalog` | |
| 4 | One primary metric with an absolute MDE and a practical threshold | registered plan | |
| 5 | Each guardrail has a harm margin | registered plan | |
| 6 | Launch rules name the comparisons each treatment must pass | registered plan | |
| 7 | Enrollment schedule registered | readiness `schedule` | |
| 8 | Rollback owner and procedure documented | readiness `rollback` | |
| 9 | Power estimated with real daily traffic; duration acceptable | `estimate_power` with the plan's `daily_units`; ask the user if traffic is a placeholder | |
| 10 | No value still marked illustrative from a template | registered plan vs template | |
| 11 | Concurrent population risks reviewed against current peer versions, including external tests | `check_concurrency`, `concurrency_reviews`, reviewer | |
| 12 | Any interaction pairs have a supported joint design and explicit identity namespace | registered `interaction_pairs`, reviewer; primary power is not interaction power | |

**For the reviewer** (judgment, not checkable by tools):

- Is each registered comparison one the decision needs?
- Are the harm margins agreed with the metric owners, not placeholders?
- Is the practical threshold the smallest lift worth shipping?

**Approval:** in the workbench, Design. Policy: <record / separate_reviewer>.

**Method and follow-up review:** use `assess_design` for declared method compatibility. Confirm the metric denominator and assignment/analysis unit; distinguish total enrollment ramps from changing arm shares; preserve assignment across ramp stages; confirm fixed-horizon decision timing and pre-treatment CUPED support. Keep guardrail and cluster-aware sizing gaps visible. Record long-term holdout intent as yes/no/undecided in planning notes; approval does not create a holdout. Missing context is **not checked**, not a passed service gate.
