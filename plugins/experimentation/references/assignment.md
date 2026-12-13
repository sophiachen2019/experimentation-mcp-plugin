# Assignment: how units get their arm

A randomized test needs each unit's arm decided by a random rule before treatment, kept stable, and logged. The
mechanism varies; the requirements don't.

| Mechanism | Typical owner | Enrollment | What "assignment ready" means |
| --- | --- | --- | --- |
| `feature_flag` | Engineering | Continuous: units assigned when they become eligible (for example at workspace creation) | The flag assigns by a stable hash or stored assignment and logs arm and time for every unit |
| `campaign_audience` | Marketing operations | Continuous for dynamic or triggered audiences (customers assigned on entry); snapshot for a fixed list | The audience split is live at the entry point, a customer who re-enters keeps their first arm, and every assignment is logged, holdout included |
| `in_product_targeting` | Product or engineering | Usually continuous | As for a flag: stable, logged, decided before the unit sees anything |

- **Holdouts must be logged.** The group that receives nothing is the one most often missing from logs, and it is the
  comparison.
- **Exposure is not assignment.** For campaigns, sent, delivered, opened and clicked are diagnostics; the analysis
  keeps everyone assigned (intention-to-treat).
- **Changing the split or the eligibility rule during the test is a plan amendment**, not an operational tweak.
- **If units can't be randomized** (broad paid media, an announcement to everyone), it is not an A/B test: say so, and
  that estimating the effect afterwards is an observational question (the causal specialist's), not this platform's.
