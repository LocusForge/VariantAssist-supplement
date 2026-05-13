# Example Master Database

**File:** `clinical_variants.sqlite` (4.9 MB)

A pre-populated Master Interpretation Database built by running VariantAssist on all five WES samples provided in [`test-data/full/`](../../test-data/full/).

## Contents

| Field | Value |
|---|---|
| Total interpretations | 11 033 |
| Variant layer | L1 (rare coding, ACMG/AMP scope) |
| Domain | Mendelian |
| LLM | Gemini (gemma-4-31b-it) |
| Inference | Adaptive 3→5 sweep |

## Source samples

The database accumulates L1 interpretations across all five input samples. Variant counts after OpenCravat annotation (GRCh38); layers assigned by the VariantAssist `prepare` step:

| Accession | Label | Annotated | L1 (rare coding) | In this DB |
|---|---|---:|---:|---:|
| [SRR15411424](https://www.ncbi.nlm.nih.gov/sra/SRR15411424) | case_POC1A | 6 336 | 890 | 1 031 |
| [SRR14970118](https://www.ncbi.nlm.nih.gov/sra/SRR14970118) | case_MYH7 | 25 825 | 3 135 | 3 816 |
| [SRR16641560](https://www.ncbi.nlm.nih.gov/sra/SRR16641560) | case_CPT2 | 26 752 | 3 405 | 3 917 |
| [SRR2962669](https://www.ncbi.nlm.nih.gov/sra/SRR2962669) | ctrl_HG002 | 42 040 | 2 679 | 3 260 |
| [SRR2962692](https://www.ncbi.nlm.nih.gov/sra/SRR2962692) | ctrl_HG003 | 41 836 | 2 632 | 3 227 |
| **Total** | | | **12 741** | **11 033** |

_"In this DB" counts unique `variant_key` values matched per sample. The 11 033 total reflects deduplication across sessions — variants shared between samples are stored once._

## Schema

Single table `interpretations`:

| Column | Description |
|---|---|
| `variant_key` | `CHROM:POS:REF:ALT` (no `chr` prefix) |
| `classification` | `Benign` / `Likely benign` / `Variant of Uncertain Significance (VUS)` / `Likely pathogenic` / `Pathogenic` |
| `confidence_level` | Variant layer (1 = rare coding) |
| `specialty_flag` | Domain (`mendelian`) |
| `runs_used` | 3 or 5 (adaptive sweep) |
| `unanimous_at_3` | 1 if first 3 calls agreed |
| `all_calls` | JSON array of per-run classifications |
| `study_id` | Source session identifier |
| `prompt_hash` | SHA-256 of the variant payload |
| `prompt_tokens` / `response_tokens` | Token usage |
| `created_at` | ISO-8601 timestamp |

## Usage

Import via VariantAssist Setup Guide, or query directly:

```sql
SELECT variant_key, classification, runs_used, unanimous_at_3
FROM interpretations
WHERE classification IN ('Likely pathogenic', 'Pathogenic')
ORDER BY created_at DESC;
```
