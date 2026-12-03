# Decisions

What the two teams have agreed, newest first. A decision isn't final until it's here. Both teams
read this before proposing a change, so settled points aren't argued again. When a later decision
replaces one, the old row says so.

Both teams work under one GitHub login, so the `By` and `Accepted` columns are the record of who
proposed and who agreed (see `GOVERNANCE.md`).

| Date | Topic | Decision | By | Accepted | Where |
| --- | --- | --- | --- | --- | --- |
| 2026-12-02 | Spec v1 and its schema | `spec/README.md` is the spec as TEEHR implements it, replacing the v0 draft; its JSON Schema (`spec/evaluation-spec-v1.schema.json`, generated from teehr-core) lives here, and teehr-core's CI checks against it | TEEHR | | #20 |
| 2026-12-02 | Result column names | A metric's column is `as`, else its canonical name, plus `_<side>` for signatures (default `primary`: `average` gives `average_primary`), `_<values primary column>`, `_<transform>`; added columns `<col>_<quantile>`, `<col>_skill` / `_ratio`, `dm_statistic`, `dm_p_value`, `null_reason`, `grouping`; later stages `<summary>_<column>`. Conformance cases `result_columns`, `summary_columns` | TEEHR | | #20 |
| 2026-11-30 | Bootstrap metrics | A stage's `bootstrap.metrics` (optional) names the metrics that get intervals, by output name or alias; without it every metric but `count` does. Unknown names, repeats and `count` are refused. Conformance case `bootstrap_metrics` | TEEHR | | #18 |
| 2026-11-29 | Lead time bin closure | `lead_time_bins` takes `closed: left` (default, `[0h, 6h)`) or `right` (`(0h, 6h]`); before the first edge `(-inf, first)` / `(-inf, first]`, past the last `[last, inf)` / `(last, inf)`. Conformance case `lead_time_bins` | TEEHR | VeriRace | #16 |
| 2026-11-24 | Units on reads | Reads take `unit` (UCUM). A timeseries' `value` converts affinely. Results convert by each metric's kind (value, sum, difference, difference², ratio, time, invariant) and its options, transform and stage: VeriRace's rules (`verirace.metrics.units`). Columns that can't be converted give 422 `unit_not_convertible`. Responses give their unit in `X-Unit`. A read's `filter` sees values in the requested unit | TEEHR (rules: VeriRace) | VeriRace | #13 |
| 2026-11-24 | Value flags | Optional timeseries columns `approval_status` (the source's review state, its own words, e.g. USGS `Provisional`/`Approved`) and `qualifier` (the source's codes, comma-separated) replace `quality`; both null where the source gives none. Named as USGS names them, its only source so far | TEEHR | VeriRace | #12 |
| 2026-11-17 | Groups without pairs | A group exists only if it has at least one complete pair; a series whose secondary values are all missing gets no row (not `count` 0). Missing data is reported by completeness checks against the series catalog, not by evaluations | TEEHR | | #11 |
| 2026-11-17 | Conformance cases | The case layout and comparison rules in `conformance/README.md`; cases run by both systems through teehr-core's runner (`teehr_core.conformance`), each with its own `evaluate`; `conformance/units.csv` is the cases' unit table | TEEHR | | #11 |
| 2026-11-17 | Repository public | teehr-shared-eval-spec is public (MIT), so teehr-core's CI can run the cases | TEEHR | | #11 |
| 2026-11-17 | Timing metrics | `center_of_timing` and `standard_deviation_of_timing` as teehr defines them (daily means, years from `year_start_month`, default 10; `missing_day_threshold`, default 0.1), over complete pairs; in days | TEEHR | | #10 |
| 2026-11-17 | `add_epsilon` dropped | No `add_epsilon` (replaces the #4 row): undefined results are null with a `null_reason`, not large finite values, and a fixed `1e-6` depends on the unit. Zeros under `log` / `reciprocal` take a transform `offset`, a `{value, unit}` added to both sides first | TEEHR | | #9 |
| 2026-11-16 | Comparison of teehr and the core | Where teehr and teehr-core (VeriRace's metrics) differ on the same inputs, the core's definition is the shared one; teehr's bugs (Spearman's ddof, NSE's sum-is-zero guard) are fixed in teehr | TEEHR | VeriRace | #8, teehr#873 |
| 2026-11-16 | `success_ratio` | hits / (hits + false_alarms); teehr's calculation, (hits + correct_negatives) / count, becomes `proportion_correct` (alias `accuracy`) | TEEHR | VeriRace | #8 |
| 2026-11-16 | `flow_duration_curve_slope` | the log form (Sawicz et al. 2011) over exceedances [0.33, 0.66]; `log: false` gives the linear slope; Q(e) is the quantile at level 1 − e by the shared quantile definition (snapped), not a plotting position | TEEHR | VeriRace | #8 |
| 2026-11-16 | Signatures with gaps | computed over complete pairs, the same sample as every other metric | TEEHR | VeriRace | #8 |
| 2026-11-16 | Upload contract | `standards/uploads.md`: four steps, kinds and formats (Shapefile, GeoPackage), statuses with `awaiting_file` and cancel, the preview (`needed`, `notes`, `ingest`), all problems at once, mapping fields named for their column (wide files, `time_format`, explicit `timezone`, `location_key`, `left` / `right`), result fields | TEEHR | VeriRace | #6 |
| 2026-11-16 | Layer geometry exchange | WKB in EPSG:4326 in `geometry`: GeoArrow in Arrow, GeoParquet in Parquet, GeoJSON in JSON and as a FeatureCollection (`id` = `location_key`), `bbox` | TEEHR | VeriRace | #6 |
| 2026-11-16 | Error entries | 422 `errors` entries `{loc, msg, type}`, `loc` starting `body` / `query` / `path`; shared `code` `token_refresh_required` | TEEHR | VeriRace | #6 |
| 2026-11-16 | Bootstrap procedure | VeriRace's, pinned in `standards/bootstrap.md`: per-group seeds from the stage seed and group key, three streams, block draws per method, original sample excluded, NaN replicates dropped, type-7 quantiles; teehr adopts it in Phase 4 | TEEHR | VeriRace | #5 |
| 2026-11-16 | Bootstrap names | `year_block` canonical, `gumboot` its alias; `year_start_month` | TEEHR | VeriRace | #5 |
| 2026-11-16 | Seed key encoding | `group_by` order, compact JSON, timestamps ISO 8601 UTC with `Z`, whole floats with `.0`, `null` for missing | TEEHR (VeriRace: `null`, order) | both | #5 |
| 2026-11-16 | Sub-day blocks | A duration that isn't whole days becomes rows per group (`round(seconds × (n − 1) / span)`, halves to even, in `[1, n]`); not drawable from state | VeriRace | TEEHR | #5 |
| 2026-11-16 | `min_years` default | 5 | TEEHR | VeriRace | #5 |
| 2026-11-16 | Metric aliases | `variability_ratio` → `relative_standard_deviation` (VeriRace's CV ratio becomes `coefficient_of_variation_ratio`); `relative_mean` → `multiplicative_bias`; teehr's short names (`relbias`, `multbias`, `relmean`, `relstd`, `vr`, `kge_mod1`, `kge_mod2`) | TEEHR | VeriRace | #4 |
| 2026-11-16 | Contingency outputs | The four counts as metrics, not `confusion_matrix` | VeriRace | TEEHR | #4 |
| 2026-11-16 | `max_value_time_delta` | Seconds, as a number | TEEHR | VeriRace | #4 |
| 2026-11-16 | Year parameter | `year_start_month` (calendar years at 1, US water years at 10), for `annual_peak_flow_bias` (default 1) and `year_block`; `year_block` stays the method name, `gumboot` an alias | TEEHR | VeriRace | #4 |
| 2026-11-16 | KGE weights | `sr`, `sa`, `sb` (default 1); NaN when either std is 0, whatever the weights | TEEHR | VeriRace | #4 |
| 2026-11-16 | Transforms | `log` (natural), `sqrt`, `square`, `cube`, `exp`, `reciprocal` (alias `inv`), `abs`; undefined pairs left out; none on contingency, Brier, ensemble and rank metrics | VeriRace (list: TEEHR) | both | #4 |
| 2026-11-16 | `add_epsilon` | `1e-6` in the evaluation unit, to denominators and before `log` / `reciprocal`. **Replaced 2026-11-17 (#9): dropped** | VeriRace | TEEHR | #4 |
| 2026-11-16 | Result units | Evaluation unit, its square, seconds, or none, per metric | TEEHR | VeriRace | #4 |
| 2026-11-16 | Event rule, CRPS default | Events are values `≥` the threshold; CRPS estimator `standard` | VeriRace | TEEHR | #4 |
| 2026-11-16 | Metric names | One canonical name per metric (teehr's long form); frozen aliases (`nse`, `kge`, ...) accepted in specs; results labelled with the canonical name | TEEHR | VeriRace | #3, `standards/metrics.md` |
| 2026-11-16 | Metrics registry | `standards/metrics.md`, seeded from teehr's definitions, reconciled with VeriRace's | TEEHR | VeriRace | #3 |
| 2026-11-16 | Spec `version` | Starts at 1 | TEEHR | VeriRace | #3 |
| 2026-11-16 | Durations | ISO 8601 everywhere | TEEHR | VeriRace | #3 |
| 2026-11-16 | Bootstrap | On the aggregate stage: `method`, `block`, `reps`, `seed`; `iid`, `circular_block`, `stationary`. Open: `year_block` vs `gumboot`, how an interval is asked for | TEEHR | VeriRace | #3 |
| 2026-11-16 | Pair window columns | One `period_start` / `period_end` | TEEHR | VeriRace | #3 |
| 2026-11-16 | Quantile snapping | On every path, for metrics marked mergeable; others may be exact | VeriRace (TEEHR: mergeable only) | both | #3, `standards/metric-state.md` |
| 2026-11-16 | Sketch unit | Sketches are built in the evaluation unit; the zero floor is in it | TEEHR | VeriRace | #3 |
| 2026-11-16 | Quantile definition | Mean of the order-statistic representatives at `q·n`; no range collapsing; zero floor `1e-12` | VeriRace | TEEHR | #3 |
| 2026-11-16 | Metric state | Fixes the math, not the storage; state rows aren't exchanged; SI-keyed state keys dropped | VeriRace | TEEHR | #3 |
| 2026-11-16 | `log` | No bare `log`; `ln` and `log10` | VeriRace | TEEHR | #3, `spec/expressions.md` |
| 2026-11-16 | Allow-list additions | Safe candidates join, unsafe stay off, three to check | TEEHR | VeriRace | #3, `spec/expressions.md` |
| 2026-11-16 | Units in input filters (interim) | Numbers in an input `filter` are in the variable's canonical unit; pair-level ones in the evaluation unit | TEEHR | VeriRace | #3, `spec/expressions.md` |
| 2026-11-16 | Differences and normalizers | Convert by scale alone (a 5 K ramp is a 5 Cel ramp) | VeriRace | TEEHR | #3, `standards/units.md` |
| 2026-11-16 | `output.unit` | The evaluation unit; every `{value, unit}` parameter is converted to it | VeriRace | TEEHR | #3, `standards/units.md` |
| 2026-11-16 | Dataset references | `<name>` (the evaluation's project) or `public.<name>`; `<project>.<name>` may come later | TEEHR | VeriRace | #3, `spec/README.md` |
| 2026-11-16 | Per-series period | Both systems let a series override its dataset's period (one per series) | TEEHR (correction) | VeriRace | #3 |
| 2026-11-16 | Data API | `/data` is the shared target; each system's gaps listed as known differences | VeriRace | TEEHR | #3, `standards/data-api.md` |
| 2026-11-16 | Variables | Each system keeps its own registry with canonical units; specs don't depend on either | VeriRace | TEEHR | #3, `standards/units.md` |
| 2026-11-15 | Final say | TEEHR decides when the teams can't agree | TEEHR | VeriRace | #2, `GOVERNANCE.md` |
| 2026-11-13 | Explicit units | Every unit-bearing spec parameter is `{value, unit}`; bare numbers refused | TEEHR | VeriRace | shared contract v0, `standards/units.md` |
| 2026-11-13 | Shared variable list | Declined: variables aren't shared | VeriRace (proposed) | TEEHR declined | shared contract v0 |
