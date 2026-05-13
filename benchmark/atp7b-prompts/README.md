# ATP7B — LLM Prompt Archive

Ready-to-use LLM inputs for all 100 ATP7B benchmark variants. Allows independent reproduction of the classification task on any LLM without running VariantAssist.

## Files

| File | Description |
|---|---|
| `system_instruction.txt` | System prompt — full ACMG/AMP interpretation instructions given to the model |
| `response_schema.json` | JSON Schema for the structured output the model is expected to return |
| `annotation_rules.json` | Rules applied to raw OpenCravat annotation values before they enter the prompt (rounding, interpretation labels, field whitelist) |
| `user_prompts.zip` | 100 user-turn prompt files — one per variant, annotation JSON embedded |
| `combined_prompts.zip` | 100 combined prompt files — system instruction + user prompt merged for models that do not support separate system/user roles |

## Annotation pre-processing

Raw numeric values from the OpenCravat SQLite are **not** sent to the LLM directly. Before embedding in the prompt, each field is transformed according to `annotation_rules.json`:

- **Rounding** — allele frequencies are rounded to 2 significant figures; pathogenicity scores to 3 decimal places; CADD Phred to 1 decimal place, etc.
- **Interpretation labels** — numeric scores are annotated with semantic labels based on established thresholds, e.g.:  
  `gnomAD4 AF 3.12e-06` → `{"value": 3.1e-06, "label": "ultra_rare"}`  
  `REVEL 0.084` → `{"value": 0.084, "label": "benign_supporting"}`  
  `CADD Phred 10.1` → `{"value": 10.1, "label": "low"}`
- **Gene-level annotations** — ClinGen disease validity, gnomAD constraint scores (oe_lof, pLI), CGD inheritance mode, and NCBI gene summaries are joined from the gene table and included.
- **Field whitelist** — only annotators and fields listed in `annotation_rules.json` are included; all bookkeeping/meta fields are excluded.

The prompts in the ZIP archives were generated using the exact production functions (`_precompute_whitelist`, `_build_payload_fast`) from the VariantAssist annotation pipeline.

## Archive contents

Each archive contains 100 `.txt` files named `CHROM_POS_REF_ALT.txt` (GRCh38, no `chr` prefix).

**`user_prompts.zip`** — use with APIs that accept a separate system message:
```
system:  <contents of system_instruction.txt>
user:    <contents of CHROM_POS_REF_ALT.txt>
```

**`combined_prompts.zip`** — use with APIs that accept a single prompt string (Ollama, completion endpoints, etc.):
```
<contents of CHROM_POS_REF_ALT.txt>
```
The combined files already contain the system instruction followed by the user turn, separated by a line of `=` characters.

## Expected output format

The model should return a JSON object matching `response_schema.json`. Key fields:

```json
{
  "classification": "Likely pathogenic",
  "criteria_met": ["PM1", "PM2", "PP3"],
  "criteria_not_met": [...],
  "reasoning": "..."
}
```

## Matching results to ground truth

File stem `CHROM_POS_REF_ALT` maps directly to `variant_key` in `../standardized_combined.tsv` by replacing `_` with `:`:

```
13_51934685_C_T  →  13:51934685:C:T
```
