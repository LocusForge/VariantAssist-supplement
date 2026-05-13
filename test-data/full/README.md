# Full WES Datasets

Five whole-exome sequencing datasets: two Genome in a Bottle reference samples and three published clinical case studies.

## Samples

| Accession | Label | Study | Source |
|---|---|---|---|
| [SRR15411424](https://www.ncbi.nlm.nih.gov/sra/SRR15411424) | case_POC1A | "Identification of SOFT syndrome caused by a pathogenic homozygous splicing variant of POC1A" — Shanghai Children's Medical Center | Blood WES, Illumina HiSeq 2500, Agilent SureSelect V6 |
| [SRR14970118](https://www.ncbi.nlm.nih.gov/sra/SRR14970118) | case_MYH7 | "Variation p.R1045H in MYH7 correlated with hypertrophic cardiomyopathy in a Chinese pedigree" — Kunming University of Science and Technology | Blood WES, proband female |
| [SRR16641560](https://www.ncbi.nlm.nih.gov/sra/SRR16641560) | case_CPT2 | "Whole-exome sequencing identifies a novel CPT2 mutation in a pedigree with gout" — First Affiliated Hospital of Wenzhou Medical University | Blood WES, multi-generation gout pedigree |
| [SRR2962669](https://www.ncbi.nlm.nih.gov/sra/SRR2962669) | ctrl_HG002 | Genome in a Bottle (GIAB / NIST) — Ashkenazim trio son (HG002 / NA24385) | WXS, Agilent SureSelect Human All Exon V5, Illumina HiSeq 2500 |
| [SRR2962692](https://www.ncbi.nlm.nih.gov/sra/SRR2962692) | ctrl_HG003 | Genome in a Bottle (GIAB / NIST) — Ashkenazim trio father (HG003 / NA24149) | WXS, Agilent SureSelect Human All Exon V5, Illumina HiSeq 2500 |

## Variant counts

Counts after OpenCravat annotation (GRCh38). Layers are assigned by the VariantAssist `prepare` step:  
**L1** rare coding (coding SO + gnomAD AF < 0.3) · **L2** all genic (non-intergenic, has gene name) · **L3** interpretable (has gene or functional score) · **L4** uninformative (no gene, no functional score).

| Accession | VCF variants | Annotated | L1 | L2 | L3 | L4 | In Master DB |
|---|---:|---:|---:|---:|---:|---:|---:|
| SRR15411424 | 7 538 | 6 336 | 890 | 5 124 | 308 | 14 | 1 031 |
| SRR14970118 | 31 812 | 25 825 | 3 135 | 20 279 | 2 236 | 173 | 3 816 |
| SRR16641560 | 34 255 | 26 752 | 3 405 | 20 688 | 2 468 | 189 | 3 917 |
| SRR2962669 | 56 197 | 42 040 | 2 679 | 36 439 | 2 743 | 177 | 3 260 |
| SRR2962692 | 56 618 | 41 836 | 2 632 | 36 283 | 2 730 | 189 | 3 227 |

_"Annotated" reflects the variant count in the OpenCravat SQLite after multi-allelic splitting and quality filtering. "In Master DB" counts variants matched in `examples-DB/master-db/clinical_variants.sqlite`._

## Files

Each sample is provided as a bgzipped VCF with a tabix index:

```
SRR15411424.vcf.gz  +  .tbi
SRR14970118.vcf.gz  +  .tbi
SRR16641560.vcf.gz  +  .tbi
SRR2962669.vcf.gz   +  .tbi
SRR2962692.vcf.gz   +  .tbi
```

Annotated OpenCravat SQLite files are **not** included due to size (100–500 MB each). Annotation is fully automated — see the main VariantAssist README for instructions.
