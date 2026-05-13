# Small Test Dataset

A 21-variant subset of SRR15411424 (SOFT syndrome / POC1A case), designed for rapid pipeline testing without requiring full OpenCravat annotation.

## Files

| File | Size | Description |
|---|---|---|
| `SRR15411424_small.vcf.gz` | 19 KB | bgzipped VCF, 21 variants |
| `SRR15411424_small.vcf.gz.tbi` | 2 KB | tabix index |
| `SRR15411424_small.sqlite` | 1.3 MB | OpenCravat-annotated SQLite (789 annotation columns), same 21 variants |

## Variant selection

Variants were selected from the L1 tier (rare coding) of the full SRR15411424 annotation run, spanning 21 genes including POC1A (the causative gene), GCK, CFI, RELA, UPF1, and others.

The `.sqlite` file can be used directly as the annotated input in VariantAssist, skipping the OpenCravat annotation step. The `.vcf.gz` is provided for workflows that start from the raw variant call stage.
