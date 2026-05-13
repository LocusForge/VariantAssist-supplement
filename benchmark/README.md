# ATP7B Classification Benchmark

A curated benchmark for evaluating LLM-based ACMG/AMP variant classification on Wilson disease (*ATP7B*) variants. Contains 100 variants with consensus pathogenicity labels derived from five independent expert annotations.

## Files

| File / Folder | Description |
|---|---|
| `250617-200130.sqlite` | OpenCravat-annotated SQLite for the 100 ATP7B variants — direct input for VariantAssist `prepare` |
| `standardized_combined.xlsx` | Full annotation workbook: consensus labels + five individual expert assessments |
| `standardized_combined.tsv` | Primary ground truth only — `variant_key` + `consensus` label, tab-separated |
| [`atp7b-prompts/`](atp7b-prompts/) | Ready-to-use LLM prompt archive: system prompt, response schema, two ZIP archives with per-variant prompts |

## Ground truth (`standardized_combined.xlsx`)

The workbook contains 8 sheets:

| Sheet | Contents |
|---|---|
| `about` | Brief description of each sheet |
| `consensus` | **Primary benchmark labels** — `variant_key` + `consensus` (B/LB/VUS/LP/P) |
| `consensus_detail` | Supporting data — `consensus_num` (numeric inter-rater score) + `consensus_2` (secondary label) |
| `expert_1` … `expert_5` | Individual expert classifications — five annotators applied ACMG/AMP 2015 criteria independently |

**Consensus methodology:**
- `consensus` (primary) — **strict majority vote**: ≥ 3 of 5 experts agreed on one label. This is the label used for benchmarking.
- `consensus_num` (detail sheet) — weighted average of individual expert scores (B=1, LB=2, VUS=3, LP=4, P=5), rounded to the nearest 0.5.
- `consensus_2` (detail sheet) — secondary label in cases where no strict majority was reached.

All `variant_key` values use the standard `CHROM:POS:REF:ALT` format (GRCh38, no `chr` prefix), matching the VariantAssist pipeline output.

**Label distribution (100 variants):**

| B | LB | VUS | LP | P |
|---|---|---|---|---|
| 5 | 9 | 57 | 19 | 10 |

## Reproducing

**With VariantAssist:** run the `prepare` + `run` steps on `250617-200130.sqlite` using the `mendelian` domain, then compare the output (`variant_key`, `classification`) against `standardized_combined.tsv`.

**Without VariantAssist:** use the prompt archives in `atp7b-prompts/` to submit all 100 variant prompts directly to any LLM. Map results back to `standardized_combined.tsv` by matching the filename stem (e.g., `13_51934685_C_T` → `13:51934685:C:T`).

## Metrics

- **Correct %** — exact match with expert consensus
- **Errors** — |Δ| = 1 category off
- **Strong errors** — |Δ| ≥ 2 categories off

Category order for Δ: B(1) < LB(2) < VUS(3) < LP(4) < P(5).
