# Steps that need a person

These change what the evidence authorizes. A person takes them, in the workbench or, unless the workspace set
MCP_PERSON_STEPS=off, from this client with their own explicit confirmation. Never say or imply the agent decided them.

**From this client (person-confirmed tools).** Each step is a tool of the same name, run in two calls:

1. Call it without `confirmation`. It checks the arguments and returns `will_record` (exactly what would be saved)
   and a `confirmation_token`. Nothing is saved.
2. Show the person `will_record` in plain words and ask them to confirm in a sentence of their own, at least five
   words (tell them a bare "yes" is not enough). Only if they answer yes in their own words, call the
   same tool with the same arguments and `confirmation` = the token and `person_said`, their reply quoted verbatim.

Rules: preview and confirm are never in the same turn: show the preview and end your turn, even when the person has
already asked for the step (a request to approve is not a yes to a preview they have not seen); an expired preview is
shown again before anyone confirms it. The person must be signed in with their own token (a service token cannot confirm); never confirm for them,
never treat "go ahead with the plan" or an earlier yes as a yes to this preview, and never change an argument after
the preview (preview again and show what changed). The reviewer and rationale are the person's, in their words. The
record keeps their reply, the channel and who confirmed. If the person prefers, point to the workbench page below.

| Step | Where | What the person sees |
| --- | --- | --- |
| Approve a plan version | Workbench, Design | The plan, readiness checks, catalog check, and whether they authored this version |
| Attach or refresh data on an existing experiment | Workbench, Monitor | The attach checks and health the agent may already have previewed |
| Confirm monitoring health before final report | Workbench, Monitor | Integrity checks, SRM, exposure, and data maturity |
| Review an enrollment ramp | Workbench, Monitor | Health at the ramp step |
| Record a ship, hold, stop, iterate or rollback decision | Workbench, Decide | The final report, launch-rule result and any open proposal |
| Record a rollout | Workbench, Decide | The ramp steps and rollback procedure |
| Register a holdout, attach holdout data, decide keep/close/redesign/mitigate | Workbench, Decide | Holdout policy, sizing, reviews |

**Simulated data (private pilot sandbox only).** Where `simulate_data` is listed, a person may attach simulated data
to their own approved plan: the same two calls, the person's own yes. Its preview can come back `cannot_run` with no
token (for example, a plan dated ahead has nothing to simulate yet); say why and offer what it suggests
(`backdated_plan`). The how-to is in the experiment-data-import skill.

What the agent can leave for that person, only when the user asks for it:

- `request_approval`: a note to the reviewer on what to check. Approves nothing.
- `propose_decision`: a proposed action from a specific report, with rationale. Decides nothing.

**Approval policy.** `whoami` and `readiness` report the workspace's policy. Under `record` (personal workspaces),
anyone may approve and approval by the plan's own author is recorded and shown as self-approved; mention it when
reporting the approval. Under `separate_reviewer`, the author cannot approve: say a different reviewer must.

**Metric catalog.** When the workspace has a catalog, confirmatory metrics (primary, guardrails, required secondary)
must use certified catalog ids of the same kind; otherwise approval is refused with `metric_not_cataloged`.
