## Pan-ancestry GWAS of UK Biobank

[FAQ's](https://github.com/atgu/ukbb_pan_ancestry/wiki/FAQ's-for-diverse-ancestry-GWAS) are currently being written describing the overarching study motivation and background. 

Participants have been divided into ancestry groups to account for population stratification in GWAS analyses. Throughout these docs, these ancestry groupings are referred to in their 3-letter ancestry codes derived from or closely related to those used in the 1000 Genomes Project and Human Genome Diversity Panel, as follows:

- `EUR` = European ancestry
- `CSA` = Central/South Asian ancestry
- `AFR` = African ancestry
- `EAS` = East Asian ancestry
- `MID` = Middle Eastern ancestry
- `AMR` = Admixed American ancestry
 
These codes refer only to ancestry groupings used in GWAS, not necessarily other demographic or self-reported data.

### Release data

We are planning to release the summary statistics in two formats:

- For one or a few phenotypes, we recommend using the phenotype-specific flat files: see further description [here](https://github.com/atgu/ukbb_pan_ancestry/wiki/Per-phenotype-files).

- For analysis the full dataset (all phenotypes, all populations), the summary statistics are available in Hail formats: see further description [here](https://github.com/atgu/ukbb_pan_ancestry/wiki/Hail-format).

### Approach

Analysis was done using [SAIGE](https://github.com/weizhouUMICH/SAIGE/wiki/Genetic-association-tests-using-SAIGE) implemented in [Hail batch](https://hail.is/docs/batch/index.html) to parallelize across populations, phenotypes, and regions of the genome. More details can be found below:

- Details about how we determined ancestry groups is [here](https://github.com/atgu/ukbb_pan_ancestry/wiki/Ancestry-groups).
- Description of GWAS pipeline and implementation is [here](https://github.com/atgu/ukbb_pan_ancestry/wiki/Batch-pipeline).

The sample size for each population and the number of phenotypes run is as follows:

| Population | Num. Individuals | Num. Phenotypes |
|-----|-----------|----------|
| AFR |      6700 |     2474 |
| AMR |       991 |     1113 |
| CSA |      8998 |     2753 |
| EAS |      2752 |     1620 |
| EUR |    423837 |     7142 |
| MID |      1614 |     1372 |

Each phenotype may have fewer samples run, depending on data missingness, which can be found in the [phenotype manifest](), or `n_cases` and `n_controls` in the Hail MatrixTable.