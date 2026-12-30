# Sequence-based STR genotyping in kinship analysis

**Huseyin Sevay, Naciye Durmus, Gonul Filoglu, Cemal Gurkan and Ozlem Bulbul**  
*International Journal of Legal Medicine* · Online October 2025 · January 2026 issue

[Article and supplementary materials](https://link.springer.com/article/10.1007/s00414-025-03605-z) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/41044439/)

## What does sequencing add when the STR loci stay the same?

Two short tandem repeat (STR) alleles can have the same length but differ in their DNA sequence. We examined how distinguishing these alleles affected the weight of evidence for kinship across **137 pairwise comparisons involving 49 individuals from four families in Türkiye**.

## Study design

We compared the same set of STR loci across four relationship categories using two approaches.

| Method | Information used in the comparison |
| --- | --- |
| Capillary electrophoresis (CE) with GlobalFiler | Allele length |
| Massively parallel sequencing (MPS) with Precision ID GlobalFiler NGS STR | Allele length, variation within the STR and SNPs in flanking regions |

CE identified 150 distinct length-based alleles. Sequencing revealed 37 STR sequence variations and 26 flanking-region SNPs. We used alphanumeric allele labels to retain sequence distinctions in the kinship calculations.

## How did the weight of evidence change?

The combined likelihood ratio (cLR) compares how well the genetic evidence supports one relationship hypothesis relative to an alternative across the loci tested.

**MPS yielded a higher cLR in 134 of 137 comparisons (97.8%).** The study highlighted the value of sequence information for second- and third-degree relationships.

| Third-degree relationships | Mean cLR |
| --- | ---: |
| CE | 47.61 |
| MPS | 3,717.31 |

The mean cLR for third-degree relationships was approximately **78 times higher** with MPS. This ratio compares group means. Individual pairs can show different changes, and a higher cLR does not directly give the probability that two people are related.

## Check the summary calculations in R

This example uses published aggregate values. It reproduces two descriptive comparisons without requiring family genotypes. It does not recalculate individual likelihood ratios or test statistical significance.

```r
higher_mps <- 134
comparisons <- 137
mean_ce_third <- 47.61
mean_mps_third <- 3717.31

round(100 * higher_mps / comparisons, 1)    # 97.8 percent
round(mean_mps_third / mean_ce_third, 2)   # 78.08-fold
```

## Source and materials

Sevay H, Durmus N, Filoglu G, Gurkan C, Bulbul O. Evaluation of gain in statistical power for kinship analysis using sequence-based versus length-based STR genotyping. *International Journal of Legal Medicine*. 2026, 140(1), 89–105. [doi:10.1007/s00414-025-03605-z](https://doi.org/10.1007/s00414-025-03605-z)

The [publisher’s article page](https://link.springer.com/article/10.1007/s00414-025-03605-z) lists the supplementary files. The R example was written for this portfolio. No participant-level data or original study scripts are hosted here.

[Back to research portfolio](https://github.com/ozlembulbul)
