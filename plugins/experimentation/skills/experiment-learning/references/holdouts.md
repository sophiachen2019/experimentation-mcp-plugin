# Post-ship holdouts

A holdout keeps a small share of units on the old experience after a ship decision, to measure whether the effect
lasts. It is registered by a person against the ship decision.

## Tools

- `list_holdouts` (experiment id): the experiment's holdouts with ids, policy, status, latest review and decisions.
- `inspect_holdout` (holdout id): policy (horizons, share, retire-by date), sizing per horizon, status, reviews and
  decisions.
- `preview_holdout_csv_import`: checks holdout CSVs against the integrity rules without saving. Saving needs a person.
- `review_holdout`: records a review at a cutoff; decides nothing. Show what you will record, wait for a yes, and pass
  an `idempotency_key` (for example `<holdout id>:review:<cutoff date>`).

## Reading a review

Find the experiment, use `list_holdouts` to select its relevant holdout, then call `inspect_holdout` before answering
whether the shipped result held up. Check current versus stale evidence, open traffic-release requests and the last
monitoring transition. Start with the completed horizon's answer and the next pending checkpoint; give a full metric
table only when useful for the question. Explain watch as waiting for remaining horizons. If the next action is an
agent review after approval, name the agent as the executor and the person as approver, rather than assigning both
to the person in the closing line.

1. **Integrity first.** Report failed or warning checks: control size, contamination (including crossover from the
   parent experiment), treatment receipt, prior participation, attrition, segment coverage, instrumentation. A blocked
   review has no usable estimates: say so and stop.
2. **Complete horizon** (its window has closed and the data cover it): a planned read on a frozen window. Copy its
   effect, interval and adjusted p exactly, with the interval label (Bonferroni simultaneous across the registered
   horizons). Give the primary read (positive, negative, inconclusive) and each guardrail's status against its margin,
   including observed harm.
3. **Pending horizon:** no estimate. Give the date its window completes; never quote or extrapolate a descriptive
   figure.
4. Effects at different horizons are separate estimates. Never call a smaller later effect decay or fading: the
   difference is not tested.

## Decisions (a person's)

Keep, close, redesign or mitigate, in the workbench (Decide). Closing requires every horizon estimated with
integrity passing; keep cannot run past the retire-by date.


## Operational checkpoints and early termination

The daily check checks current snapshot integrity between planned horizon reads, including contamination, receipt,
attrition, logging and segment coverage. It alerts on missing assignment data at the registered start, lagging source
coverage, review deadlines, unresolved traffic-release requests, the final horizon and the retire-by date. Inspect the
monitoring timestamp: an old alert is not a fresh source attestation. The scheduler refreshes configured synthetic
feeds; enterprise sources still need an adapter or human import.

If another critical experiment needs the traffic, ask the owner to identify that experiment, explain the priority and
set a review deadline in a human traffic-release request. Do not infer priority from overlap. A person can keep the
holdout and resolve the request, or end it early with the operational reason and the chosen traffic action. An early
end closes monitoring and preserves unfinished horizons as unavailable evidence; it is not a successful long-term
readout or a basis for claiming full GA from completed evidence. A damaged or data-less holdout can also be ended
for contamination, safety or an operational reason without manufacturing a review first.

At the planned final horizon, obtain a current complete review, then ask a person to record closure and the rollout
choice explicitly. Full GA requires every registered horizon estimated, integrity passing and safe guardrails. All
rollout choices are manual records; the platform does not reassign units or operate feature flags.
