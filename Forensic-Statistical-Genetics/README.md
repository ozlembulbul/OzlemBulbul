# Forensic statistical genetics

**Adli Genetik İstatistiği** · Teaching companion in English

## How common is a particular genotype?

Suppose a single-source DNA profile has genotype A/B at one autosomal locus. In a hypothetical reference sample of 100 people, 36 have A/A, 48 have A/B and 16 have B/B.

Each person carries two alleles. Counting copies gives 120 A alleles and 80 B alleles out of 200. Under Hardy–Weinberg equilibrium, the expected frequency of A/B is twice the product of the two allele frequencies.

| Quantity | Calculation | Result |
|---|---|---:|
| Frequency of A | (2 × 36 + 48) / 200 | 0.60 |
| Frequency of B | (2 × 16 + 48) / 200 | 0.40 |
| Expected A/B frequency | 2 × 0.60 × 0.40 | 0.48 |
| Chance that two independently sampled individuals share any genotype at this locus | 0.36² + 0.48² + 0.16² | 0.3856 |

The last two rows answer different questions. For a fixed A/B profile, a random unrelated person has a 48% chance of matching under this model. If both genotypes are unknown before sampling, the match probability averages across all possible genotypes.

## Reproduce the example in base R

```r
counts <- c(AA = 36, AB = 48, BB = 16)
n <- sum(counts)
p <- (2 * counts[["AA"]] + counts[["AB"]]) / (2 * n)
q <- 1 - p
freq <- c(AA = p^2, AB = 2*p*q, BB = q^2)
stopifnot(abs(sum(freq) - 1) < 1e-10)
print(freq)
print(c(fixed_AB = freq[["AB"]], random_pair = sum(freq^2)))
```

## Interpretation

This exercise assumes unrelated individuals sampled independently from the same population. It omits population structure, uncertainty in estimated frequencies and laboratory error. Neither probability gives the probability of guilt. The example is for teaching and uses synthetic counts.

## Related chapter

Sevay H, Bülbül Ö, Gürkan C. **Adli Genetik İstatistiği** [Statistics in Forensic Genetics]. In Filoğlu G and Bülbül Ö, editors. *Adli Biyoloji: Doğanın İzleriyle Adaletin Peşinde II*. İstanbul University-Cerrahpaşa Press, 2024, pp. 83–94. In Turkish.

The exercise and R code were written for this portfolio. The original chapter is not reproduced here.

[Research portfolio](https://github.com/ozlembulbul) · [STR kinship study](../Sequence-Based-STR-Kinship/)
