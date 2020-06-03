## Pan-ancestry GWAS of UK Biobank

[FAQ's](https://github.com/atgu/ukbb_pan_ancestry/wiki/FAQ's-for-diverse-ancestry-GWAS) are currently being written describing the overarching study motivation and background. 

Participants have been divided into ancestry groups to account for population stratification in GWAS analyses. Throughout these docs, these ancestry groupings are referred to by 3-letter ancestry codes derived from or closely related to those used in the 1000 Genomes Project and Human Genome Diversity Panel, as follows:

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

- Details about the QC process can be found [here](https://github.com/atgu/ukbb_pan_ancestry/wiki/QC) including [determination of ancestry groups](https://github.com/atgu/ukbb_pan_ancestry/wiki/QC#ancestry-definitions).
- Description of GWAS pipeline and implementation is [here](https://github.com/atgu/ukbb_pan_ancestry/wiki/Batch-pipeline).

The sample size for each population and the number of phenotypes run is as follows:

| Population | Num. Individuals | Num. Phenotypes |
|-----|-----------|----------|
| AFR |      6636 |     2484 |
| AMR |       980 |     1105 |
| CSA |      8876 |     2765 |
| EAS |      2709 |     1612 |
| EUR |    420531 |     7185 |
| MID |      1599 |     1372 |

Each phenotype may have fewer samples run, depending on data missingness, which can be found in the [phenotype manifest](), or `n_cases` and `n_controls` in the Hail MatrixTable.