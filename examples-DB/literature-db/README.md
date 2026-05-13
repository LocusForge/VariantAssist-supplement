# Example Literature Database

**File:** `literature_db.zip` (277 KB)

A pre-built Literature Evidence Database covering PubMed abstracts retrieved for variants across the five WES samples in [`test-data/full/`](../../test-data/full/). The bundle is export-ready and can be imported directly into VariantAssist.

## Contents

| Metric | Value |
|---|---|
| Sources (papers) | 213 |
| Text sources (abstracts) | 211 |
| Canonical variants | 126 |
| Variant–text links (validated) | 304 |
| Evidence consensus records | 11 |
| LLM model | Gemini (gemma-4-31b-it) |

**Variant coverage:** all 100 variants from the ATP7B benchmark ([`benchmark/`](../../benchmark/)) and all 21 variants from the small test dataset ([`test-data/small/`](../../test-data/small/)) are included in this database, plus 5 additional variants.

> **Note:** Only PubMed abstracts are included. Full-text articles are not provided — they require individual journal access and cannot be redistributed.

The database has been cleaned for publication: operational tables (`llm_tasks`, `llm_task_runs`, `llm_task_consensus`, `processing_runs`, `source_ingest_events`) have been removed. Scientific results — sources, abstracts, variant links, and evidence records — are fully intact.

## Bundle format

```
literature_db.zip
├── main.sqlite            # Primary literature DB (sources, abstracts, variant links, evidence)
├── unresolved.sqlite      # Variants for which no evidence was found
├── manifest.json          # Bundle metadata and statistics
└── run_config_local.json  # LLM provider configuration used during processing
```

## Importing

Drop the `.zip` file onto the **Literature DB** card in VariantAssist → Setup Guide → Databases. The archive is extracted and registered automatically — no manual unpacking needed.

## Pipeline

Literature evidence is built by the `literature_module` pipeline:

1. Fetch PMIDs linked to each variant from the OpenCravat annotation
2. Retrieve PubMed abstracts
3. LLM search — identify variant mentions in text (`validate_variant_in_text`)
4. LLM extraction — pull structured evidence from confirmed abstracts (`mendelian_abstract_evidence`)
5. Level-2 aggregation — per-variant consensus across all processed abstracts
