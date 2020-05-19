# Phenotypes

- We ran PHESANT on continuous (including biomarker) and categorical phenotypes
- We did not run PHESANT but extracted ICD-10 codes and prescription data. We also constructed Phecodes from ICD-9 and ICD-10 codes.
- We required at least 50 cases in each population except EUR given the larger sample size. In EUR, we required at least 100 cases.

Pre-QC phenotype counts are:

| pop   | categorical | continuous | biomarkers | icd10 | phecode | prescriptions |
|-------|-------------|------------|------------|-------|---------|---------------|
| AFR |         972 |        725 |         30 |   197 |     337 |           223 |
| AMR |         423 |        561 |         30 |    20 |      31 |            40 |
| CSA |        1045 |        719 |         30 |   234 |     418 |           319 |
| EAS |         618 |        714 |         29 |    55 |      91 |           105 |
| EUR |        3657 |        800 |         30 |   929 |    1325 |           444 |
| MID |         509 |        591 |         30 |    52 |      83 |           107 |


# Sample QC

- Participants flagged with `putative.sex.chromosome.aneuploidy == 1`

## Ancestry definitions

## Relatedness

Within each population, we ran PC-Relate with `k=10` and `min_individual_maf=0.05`. To get the maximal set of unrelateds, we then ran `hl.maximal_independent_set` using Hail. We used these unrelated individuals to define the ancestry-specific PC space used as covariates, see below.

# Variant QC

