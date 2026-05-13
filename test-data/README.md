# Test Data

WES datasets for validating the VariantAssist annotation and interpretation pipeline.

| Folder | Description |
|---|---|
| [`small/`](small/) | 21-variant subset of SRR15411424 — minimal file for quick pipeline checks |
| [`full/`](full/) | Five complete WES datasets (two GIAB reference samples + three clinical cases) |

All VCF files are bgzipped and tabix-indexed (`.vcf.gz` + `.vcf.gz.tbi`).  
The `small/` folder additionally provides the OpenCravat-annotated SQLite (`.sqlite`) ready for direct import.
