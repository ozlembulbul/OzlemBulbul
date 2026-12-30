# Forensic DNA phenotyping with Oxford Nanopore sequencing

[Article](https://doi.org/10.1002/elps.202300252) · [Open full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC11865696/) · [Sequence data](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA858477) · [Quality analysis notebook](https://github.com/veyselsapan/nanoqual/blob/13d64605187923fdc0452cbe32ea233d2d99e526/sequence%20quality%20information.ipynb)

## Research question

How closely do Oxford Nanopore Technologies (ONT) genotype calls agree with capillary electrophoresis (CE) results for the 41 SNPs in the HIrisPlex-S panel? We compared ligated and unligated amplicons from 18 samples and examined how genotype differences affected predictions of eye, hair and skin color.

## Genotyping results

The study used SNaPshot followed by CE as the reference. The percentages below summarize SNP genotyping outcomes reported in the [published abstract](https://pubmed.ncbi.nlm.nih.gov/38794987/).

| Outcome | ONT without ligation | ONT with ligation |
|---|---:|---:|
| Correct genotype | 62% | 85% |
| Allele dropout | 36% | 10% |
| Incorrect genotype | 2% | 5% |

With ligation, the proportion of correct genotypes increased by 23 percentage points and allele dropout fell by 26 points. Incorrect calls also increased, from 2% to 5%. These results describe genotype agreement with CE under the study conditions. They do not measure the accuracy of eye, hair or skin color predictions.

## How the study analyzed the data

| Stage | Approach |
|---|---|
| Reference genotyping | SNaPshot and CE provided a reference genotype for comparison. |
| Nanopore sequencing | The study compared ligated and unligated amplicons on the MinION platform. |
| Read processing | Guppy v6.1 handled basecalling, demultiplexing and adapter trimming. Galaxy supported read filtering. |
| Quality assessment | Python summarized Phred quality scores across bases and calculated mean quality per read. |
| Genotype comparison | The analysis used BWA, SAMtools, BCFtools and Python to generate profiles for comparison with CE. |
| Phenotype prediction | The team compared HIrisPlex-S predictions based on the three sets of genotypes. |

## Data and code

- **[NCBI BioProject PRJNA858477](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA858477)** holds the original sequencing data. The 36 SRA experiment records correspond to a study of 18 samples.
- **[Veysel Sapan’s nanoqual repository](https://github.com/veyselsapan/nanoqual)** contains the [Python notebook for read quality analysis](https://github.com/veyselsapan/nanoqual/blob/main/sequence%20quality%20information.ipynb). The notebook uses local file paths that need to be adapted before reuse. It covers the quality assessment step only.
- **[Full article and supporting information](https://pmc.ncbi.nlm.nih.gov/articles/PMC11865696/)** document the methods, locus-level results and prediction comparisons.

This page summarizes the published research. It contains no participant-level data or new analysis results.

## Citation

Sapan V, Simsek SZ, Filoğlu G, Bulbul O. Forensic DNA phenotyping using Oxford Nanopore Sequencing system. *Electrophoresis*. 2025, 46(3–4), 198–211. Published online 25 May 2024. [doi:10.1002/elps.202300252](https://doi.org/10.1002/elps.202300252)
