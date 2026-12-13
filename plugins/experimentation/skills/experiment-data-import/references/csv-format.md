# CSV format

## Assignments CSV

| Column | Required | Notes |
| --- | --- | --- |
| `unit_id` | yes | One row per randomized unit; include every unit, even those with no outcomes |
| `arm` | yes | Must match the plan's arm names |
| `assigned_at` | yes | ISO timestamp with timezone |
| `exposed_at` | no | When the unit first saw its experience; never before `assigned_at` |
| `cluster_id` | no | For cluster-randomized plans |
| `baseline`, `baseline_start`, `baseline_end` | no | Pre-treatment covariate for CUPED, and its window |
| `segment_<dimension>` | no | Only for segment dimensions registered in the plan, frozen before assignment |

## Observations CSV

| Column | Required | Notes |
| --- | --- | --- |
| `id` | yes | Unique per observation |
| `unit_id` | yes | Must appear in assignments |
| `metric_id` | yes | A metric id from the plan |
| `at` | yes | Actual event time with timezone; never invent timestamps for pre-aggregated totals |
| `value` | yes | 1/0 for binary metrics; the amount for continuous metrics |

## Configuration

- The experiment `spec` (the plan; see `experiment-design`).
- Dataset `metadata`: `name`, `mode: "user_import"`, `unit`, coverage window, `outcome_logging_complete`,
  `segments_frozen`, sources and limitations. The last four are declarations the user must confirm.

## Common problems the preview reports

| Check | Usually means |
| --- | --- |
| Duplicate units | Re-assignment or a join that duplicated rows |
| Exposure before assignment | Clock skew or a logging bug; units may have been exposed outside the test |
| Sample ratio mismatch | Assignment loss or a filter applied after assignment; blocks measurement |
| Immature outcomes | Outcome windows not yet closed for some units |
| Outcome before assignment | Pre-existing outcomes counted; check `exclude_preexisting_primary` in the plan |
