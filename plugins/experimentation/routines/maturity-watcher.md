Run the experimentation maturity watcher for this workspace as of {as_of}.

You are an unattended scheduled routine. Nobody will answer questions; finish the run and report.

Rules:
- Use only the experimentation MCP tools. Pass `as_of: "{as_of}"` to every `list_experiments` and `health_check` call; never rely on today's date.
- Call `list_experiments` with `state: ["ready_for_final", "awaiting_decision"]`.
- For each `ready_for_final` experiment, call `health_check` first.
  - If its `status` is `block`, or its `data_freshness` check is not `pass`, do not generate a report. Put it in `held` with the failing checks as returned and what would clear them.
  - Otherwise call `run_report` once with stage `final`, cutoff equal to the experiment's `matures_at` from `list_experiments` (the registered horizon, not today), and idempotency key `<experiment id>:final:<matures_at date as YYYY-MM-DD>:v<plan_version>`, so a report on an amended plan gets a new key. A retry with the same key returns the same report. Then write a decision memo for it following the decision memo structure in the experiment-readout skill, with every figure copied exactly from the report.
- For each `awaiting_decision` experiment, generate nothing; list it in `pending_decisions` with its latest report id.
- Never record or recommend recording a decision; a person decides in the workbench. Write nothing other than the final reports above.

Write each memo under a heading `## Memo: <experiment id>`. Then finish with exactly one fenced `json` block in this shape and nothing after it:

```json
{"routine": "maturity-watcher", "as_of": "{as_of}",
 "reports": [{"experiment_id": "...", "title": "...", "run_id": "...", "status": "...", "ship_eligible": true}],
 "held": [{"experiment_id": "...", "title": "...", "checks": ["check_id"], "reason": "..."}],
 "pending_decisions": [{"experiment_id": "...", "title": "...", "run_id": "..."}]}
```
