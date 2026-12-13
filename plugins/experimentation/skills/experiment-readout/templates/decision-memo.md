# Decision memo

Every figure copied from the report. Keep it to one screen.

**<Experiment title> (`<id>`): decision memo**

1. **Decision needed:** <registered decision question>. Recorded by a person in the workbench (Decide).
2. **Evidence:** final report `<run id>`, cutoff <date>, current (not stale) / stale, data mode <mode>.
3. **Gates:** every report check that is not `pass`. If any is `block`, stop here: the memo recommends fixing it, not
   shipping. Open launch-readiness gaps go under caveats.
4. **Primary results:**

   | Comparison | Effect | Interval | Holm-adjusted p |
   | --- | --- | --- | --- |
   | <treatment vs control> | <…> | <…> | <…> |

5. **Guardrails:**

   | Guardrail | Effect | Interval | Margin | Status | Harm observed |
   | --- | --- | --- | --- | --- | --- |

6. **Launch rule:** `ship_eligible` <true/false>; per treatment: <eligible / not eligible because …>.
7. **Caveats:** synthetic or simulated data; amendment after outcomes; exploratory segment findings; sample shortfall
   against the power plan.
8. **What the evidence supports:** one or two sentences that follow from 3–6. Informs the decision; does not make it.
