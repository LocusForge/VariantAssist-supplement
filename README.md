<p align="center">
  <img src="brand/variantassist-long-logo.svg" alt="VariantAssist - Clinical Variant Annotation Workspace" width="760">
</p>

<p align="center">
  <a href="https://variantassist.com/">variantassist.com</a>
  ·
  <a href="https://github.com/LocusForge/VariantAssist">Main repository</a>
  ·
  <a href="https://github.com/LocusForge/VariantAssist-supplement/releases/tag/v1.0.0">Release assets</a>
  ·
  <a href="https://huggingface.co/LocusForge/VariantAssist-Gemma4-31B-GGUF">GGUF model release</a>
  ·
  <a href="https://huggingface.co/LocusForge/VariantAssist-Gemma4-31B-LoRA">LoRA adapter</a>
</p>

# VariantAssist Supplementary Data

Supplementary databases, test inputs, and benchmark materials for
[VariantAssist](https://github.com/LocusForge/VariantAssist), a local-first
clinical variant annotation workspace.

## What Is Included

| Folder | Contents | Primary Use |
|---|---|---|
| [`examples-DB/`](examples-DB/) | Pre-built Master Annotation DB and Literature DB bundle | Import into the VariantAssist Setup Guide |
| [`test-data/`](test-data/) | Small and full VCF test datasets | End-to-end pipeline checks and reproducible demos |
| [`benchmark/`](benchmark/) | ATP7B expert-consensus benchmark and prompt archive | LLM classification benchmarking |

## Direct Downloads

The most commonly used files are also available as release assets:

| Asset | Download |
|---|---|
| Literature DB bundle | [`literature_db.zip`](https://github.com/LocusForge/VariantAssist-supplement/releases/download/v1.0.0/literature_db.zip) |
| Master Annotation DB | [`clinical_variants.sqlite`](https://github.com/LocusForge/VariantAssist-supplement/releases/download/v1.0.0/clinical_variants.sqlite) |
| Small test VCF | [`SRR15411424_small.vcf.gz`](https://github.com/LocusForge/VariantAssist-supplement/releases/download/v1.0.0/SRR15411424_small.vcf.gz) |
| Small OpenCRAVAT SQLite | [`SRR15411424_small.sqlite`](https://github.com/LocusForge/VariantAssist-supplement/releases/download/v1.0.0/SRR15411424_small.sqlite) |

## Using The Example Databases

In the VariantAssist browser UI, open the Setup Guide and import:

- `clinical_variants.sqlite` as the Master Annotation DB.
- `literature_db.zip` as the Literature DB bundle.

The Literature DB archive is imported as a ZIP bundle. It does not need to be
unpacked manually.

## Test Data

The `test-data/small` dataset is intended for quick checks:

- `SRR15411424_small.vcf.gz` - small VCF input.
- `SRR15411424_small.sqlite` - OpenCRAVAT-annotated SQLite for faster tests.

The `test-data/full` folder contains larger bgzipped and tabix-indexed WES VCF
files for broader pipeline validation.

## Benchmark

The `benchmark` folder contains a curated ATP7B classification benchmark with
100 variants and expert-consensus labels. It also includes prompt archives that
can be used with or without VariantAssist.

See [`benchmark/README.md`](benchmark/README.md) for the benchmark structure,
label distribution, and evaluation notes.

## Version

Current release: `v1.0.0`.

## Authors And Contributors

Project author: Aleksei Zarubin.

Project contributor: Elena Dementeva.

## License

This repository is licensed under Creative Commons Attribution 4.0 International
(CC BY 4.0). See [LICENSE](LICENSE).
