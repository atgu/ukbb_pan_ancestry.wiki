# Overview

Per-phenotype files are summary statistics files containing meta-analyzed and single-ancestry GWAS results. 

Phenotype-level statistics can be found in the [phenotype manifest](#phenotype-manifest-fields).

# Per-phenotype file fields

### Variant fields

`chr`: Chromosome of the variant.

`pos`: Position of the variant in GRCh37 coordinates.

`ref`: Reference allele on the forward strand.

`alt`: Alternate allele (not necessarily minor allele). Used as effect allele for GWAS.

### Meta-analysis fields

`af_meta`: Alternate allele frequency from meta-analysis across populations for which this phenotype was GWASed.

`beta_meta`: Estimated effect size of alternate allele from meta-analysis across populations for which this phenotype was GWASed.

`se_meta`: Estimated standard error of `beta_meta`.

`pval_meta`: p-value of `beta_meta` significance test.

`pval_heterogeneity`: p-value from heterogeneity test of meta-analysis.

### Population-specific fields
> Note: The variable `pop` used in this section is a placeholder for a 3-letter ancestry code. For example, `af_AFR` is the alternate allele frequency for AFR samples included in the GWAS of this phenotype. 

> Note: An ancestry-specific column is only included in the file if a GWAS was run for that ancestry. For example, a trait that was only GWASed in AMR and CSA samples will only have the fields `af_AMR`, `af_CSA`, `beta_AMR`, `beta_CSA`, etc.

`af_{pop}`: Alternate allele frequency for `pop` samples included in the GWAS of this phenotype.

`beta_{pop}`: Estimated effect size of alternate allele from GWAS of `pop` samples.

`se_{pop}`: Estimated standard error of `beta_{pop}`.

`pval_{pop}`: p-value of `beta_{pop}` significance test.

`low_confidence_{pop}`: Boolean flag indicating low confidence for `pop` based on the following heuristics:
- ...
- Alternate allele count in cases <= 3
- Alternate allele count in controls <= 3
- Minor allele count (cases and controls combined) <= 20

# Phenotype manifest fields

### Phenotype ID fields
`trait_type`: One of the following: continuous, biomarkers, prescriptions, icd10, phecode, categorical  

`phenocode`: Code for phenotype

`pheno_sex`: Indicating whether the phenotype was run for both sexes (`pheno_sex`="both_sexes") or in just females (`pheno_sex`="females") or males (`pheno_sex`="males").  

`coding`: 

`modifier`: 

`description`: 

`description_more`: 

`coding_description`: 

`category`:

`n_cases_full_cohort_both_sexes`: Number of cases across all ancestry groups, females and males combined.

`n_cases_full_cohort_females`: Number of female cases across all ancestry groups.

`n_cases_full_cohort_males`: Number of male cases across all ancestry groups.

`pops`: Comma-delimited list of ancestry codes for which this phenotypes was GWASed.

`num_pops`: Number of ancestry groups for which this phenotype was GWASed.

### Population-specific fields
> Note: The variable `pop` is a placeholder for a 3-letter ancestry code. For example, `n_cases_AFR` is the number of cases with AFR ancestry. 

> Note: If an entry is An ancestry-specific column is only included in the file if a GWAS was run for that ancestry. For example, a trait that was only GWASed in AMR and CSA samples will only have the fields `af_AMR`, `af_CSA`, `beta_AMR`, `beta_CSA`, etc.

`n_cases_{pop}`:  

`n_controls_{pop}`:  

`saige_heritability_{pop}`:  

`lambda_gc_{pop}`:  

### File location

`filename`
