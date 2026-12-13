# Design summary (shown before saving)

Show the plan compactly and ask for a yes before `create_draft` or `update_plan`:

| | |
| --- | --- |
| Title / owner | <title> / <owner> |
| Hypothesis | <hypothesis, as it will be saved> |
| Decision | <decision_question> |
| Population | <target_population>; eligibility <…>; exclusions <…> |
| Unit and arms | <unit>; <arm: share — experience> for each arm |
| Comparisons | <treatment vs control, …> (Holm-corrected together) |
| Primary | <metric id: name>, <kind>, <window> days, baseline <…>, MDE <…>, practical threshold <…> |
| Guardrails | <metric id: harm margin> for each, or none |
| Launch rule | <treatment> must pass <comparisons> |
| Schedule | enrollment <start> → <end>; ramp <steps>; rollback <owner/procedure> |
| Sizing | <from estimate_power, verbatim>, at <daily_units> a day |
| Catalog | <every confirmatory metric certified / not configured / gaps> |

Mark every value the user didn't give as **placeholder** (for example an end date or owner), so the yes covers it.

Then: "Save this as a draft?" For an existing plan: "Save as version <n+1>? This clears its approval."

Before the save question, show separate **planning notes**: method-assessment limits; fixed-horizon/early-stopping agreement; ramp interpretation and persistent assignment; CUPED history gaps; long-term holdout intent (yes/no/undecided). Mark unknowns explicitly. These notes are conversational context, not additional schema fields, a saved assessment or a registered holdout. A supported method check is not approval or validation of data.
