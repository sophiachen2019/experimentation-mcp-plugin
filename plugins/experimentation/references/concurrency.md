# Concurrent experiments

`check_concurrency` accepts exactly one of `id` or an unsaved `spec`. It checks all workspace plans (including drafts,
each labelled with its lifecycle `state`) and open post-ship holdouts (`holdout_candidates`) over enrollment plus
required outcome follow-up. Missing starts remain possible conflicts. Different free-text eligibility or population
labels do not prove separation. Counts require the same nonempty `identity_namespace` and assignment unit; otherwise
shared unit/cluster counts are unknown. No effects are returned.

For each risk, obtain the owner's strategy and rationale. Save `concurrency_reviews` entries with `experiment_id`,
the peer's returned `plan_hash`, `strategy` (`independent`, `mutually_exclusive`, or `serialize`) and `rationale`.
The scan marks substantive peer plan changes stale and observed overlap contradicting exclusion/serialization claims.
Changes only to a peer's concurrency reviews or interaction registrations do not invalidate an otherwise identical
historical reviewed plan; this avoids circular review-version updates. Other fields must still match.
The readiness warning is advisory; it does not execute exclusions or validate an owner declaration. Include external
tests and shipped experiences in the human review. Never label a zero observed intersection proof of no overlap.

## Register an interaction analysis prospectively

Save a shared, owner-confirmed `identity_namespace` on both plans. It identifies the actual unit/cluster ID source;
never invent a matching value simply to allow a join. Register `interaction_pairs` on the focal plan, each containing:

- `experiment_id` and `plan_hash` from the peer's current plan.
- `focal_contrast` and `peer_contrast`, each with registered `treatment` and `control` arm IDs.
- `design_attested`: true only after the owner confirms independent randomization, eligibility fixed before either
  assignment, simultaneous assignment, persistent receipt through the focal outcome window, and no spillover.

The supported estimator is deliberately limited to two-arm experiments with identical cohorts, synchronized
assignment timestamps and matching cluster identifiers. It refuses partial intersections and asynchronous
assignment instead of selecting a potentially post-treatment overlap subset. Multi-arm and higher-order
interactions need a separate design. Interaction power is not supplied by the primary sample-size calculator.

After both experiments have clean, approved, current final reports, call `cross_experiment_interactions` with `id`.
It returns all focal registered pairs in one multiplicity family. The estimand on the focal primary outcome is:

`(A treatment − control when B is treatment) − (A treatment − control when B is control)`.

The unadjusted additive model uses HC2 or CR1 uncertainty, Bonferroni simultaneous intervals and Holm p-values.
Sparse/degenerate cells, joint allocation mismatch, inconsistent identities, stale plans/data, post-outcome plan
amendments or missing final evidence yield an explicit unavailable reason. Missing hypotheses stay in the family.
Results are exploratory and read-only; quote both plan/snapshot/report bindings and rerun after any data change.
They do not authorize shipping, prove no interaction when nonsignificant, or establish portfolio business impact.
