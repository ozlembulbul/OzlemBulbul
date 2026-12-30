# Microhaplotypes and ancestry inference across 96 population samples

**Ozlem Bulbul et al.** · *International Journal of Legal Medicine* (2018)  
[Article](https://doi.org/10.1007/s00414-017-1748-6) · [Full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC5920014/) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/29248957/)

## What can nearby SNPs tell us when we study them together?

A microhaplotype is a combination of alleles at closely spaced SNPs on the same chromosome. Two populations can have identical frequencies at each SNP and still differ in how those alleles occur together.

## The study

We extended an earlier reference collection of 83 population samples by examining 13 additional populations. The analysis focused on 65 microhaplotype loci selected for variation among populations, including eight previously unpublished loci.

The panel distinguished six broad biogeographic regions. Finer comparisons suggested up to ten population clusters, with less separation at that level. The clusters describe patterns in the sampled reference populations. They cannot establish an individual's nationality.

## A two-SNP example in R

Consider two hypothetical populations. Each has a frequency of 0.5 for allele A at the first SNP and allele C at the second. How often do A and C occur together?

```r
h <- rbind(
  X = c(AC = 0.40, AT = 0.10, GC = 0.10, GT = 0.40),
  Y = c(AC = 0.10, AT = 0.40, GC = 0.40, GT = 0.10)
)
stopifnot(all(abs(rowSums(h) - 1) < 1e-10))
cbind(A = h[, "AC"] + h[, "AT"],
      C = h[, "AC"] + h[, "GC"],
      AC = h[, "AC"])
```

| Synthetic population | A | C | AC haplotype |
|---|---:|---:|---:|
| X | 0.50 | 0.50 | 0.40 |
| Y | 0.50 | 0.50 | 0.10 |

The AC haplotype is four times as frequent in X as in Y. Looking at either SNP alone would miss this difference. This teaching example uses invented frequencies and does not reproduce the study's clustering analysis.

**Citation**  
Bulbul O et al. Ancestry inference of 96 population samples using microhaplotypes. *International Journal of Legal Medicine*. 2018, 132, 703–711. [DOI](https://doi.org/10.1007/s00414-017-1748-6)

[Research portfolio](https://github.com/ozlembulbul) · [Related SNP panel](../MPS-Ancestry-Phenotype-SNP-Panel/)
