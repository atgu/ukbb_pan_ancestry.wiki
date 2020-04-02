The results of this analysis are released in two main files:

- Summary statistics MatrixTable: `gs://ukb-diverse-pops/combined_results/results_full.mt` (16.08 T)
- Meta-analysis MatrixTable: `gs://ukb-diverse-pops/combined_results/meta_analysis.mt` (20.2 T)

For convenience, all these files can be accessed by cloning this repo and accessing files programmatically:

```
from ukbb_pan_ancestry import *

mt = hl.read_matrix_table(get_variant_results_path('full'))

mt.describe()
```

The basic summary statistics have the following schema:

```
----------------------------------------
Column fields:
    'pheno': str
    'coding': str
    'trait_type': str
    'pheno_data': array<struct {
        'n_cases': int32
        'n_controls': int32
        'n_cases_both_sexes': int64
        'n_cases_females': int64
        'n_cases_males': int64
        'data_type': str
        'meaning': str
        'path': str
        'saige_heritability': float64
        'pop': str
    }>
----------------------------------------
Row fields:
    'locus': locus<grch37>
    'alleles': array<str>
    'gene': str
    'annotation': str
----------------------------------------
Entry fields:
    'summary_stats': array<struct {
        'AC_Allele2': float64
        'AF_Allele2': float64
        'imputationInfo': float64
        'N': int32
        'BETA': float64
        'SE': float64
        'Tstat': float64
        '`p.value.NA`': float64
        '`AF.Cases`': float64
        '`AF.Controls`': float64
        'Pvalue': float64
    }>
----------------------------------------
Column key: ['pheno', 'coding', 'trait_type']
Row key: [['locus', 'alleles']]
----------------------------------------
```

The rows are indexed by locus and alleles, while the columns are indexed by phenotype (using a composite key of phenotype, coding, and trait type). The column fields are packed in the `pheno_data` array which has one element per population that was run. Trait types have one of the following values:
```
phenotype_ht = mt.cols()
phenotype_ht.aggregate(hl.agg.counter(phenotype_ht.trait_type))
# {'biomarkers': 30,
#  'categorical': 3692,
#  'continuous': 827,
#  'icd_all': 934,
#  'phecode': 1328,
#  'prescriptions': 402}
```

The entry fields house the summary statistics themselves, and are packed in a similar fashion as the phenotype data (as an array of structs, corresponding to one per population, in the same order as `pheno_data`).

If your analysis does not immediately depend on simultaneously analyzing multiple populations, perhaps a more natural way to analyze the data is to split up the column data into one column per phenotype-population pair. To do so, run:
```
mt = mt.annotate_cols(pheno_data=hl.zip_with_index(mt.pheno_data)).explode_cols('pheno_data')
mt = mt.annotate_cols(pop_index=mt.pheno_data[0], pheno_data=mt.pheno_data[1])
mt = mt.annotate_entries(summary_stats=mt.summary_stats[mt.pop_index])
# you can return to the original form by running: 
# mt = mt.collect_cols_by_key()
```

Now the phenotype data is a bit more visible:

You can explore the population-level data in more detail using:
```
phenotype_ht = mt.cols()
phenotype_ht.show(truncate=50, width=95)
+----------+--------------+------------+--------------------+-----------------------+
| pheno    | coding       | trait_type | pheno_data.n_cases | pheno_data.n_controls |
+----------+--------------+------------+--------------------+-----------------------+
| str      | str          | str        |              int32 |                 int32 |
+----------+--------------+------------+--------------------+-----------------------+
| "008"    | "both_sexes" | "phecode"  |                215 |                  6421 |
| "008"    | "both_sexes" | "phecode"  |                326 |                  8550 |
| "008"    | "both_sexes" | "phecode"  |                 53 |                  2656 |
| "008"    | "both_sexes" | "phecode"  |              13044 |                407487 |
| "008"    | "both_sexes" | "phecode"  |                 67 |                  1532 |
| "008.5"  | "both_sexes" | "phecode"  |                 89 |                  6421 |
| "008.5"  | "both_sexes" | "phecode"  |                 97 |                  8550 |
| "008.5"  | "both_sexes" | "phecode"  |               3275 |                407487 |
| "008.52" | "both_sexes" | "phecode"  |                858 |                407487 |
| "008.6"  | "both_sexes" | "phecode"  |               1114 |                407487 |
+----------+--------------+------------+--------------------+-----------------------+
+-------------------------------+----------------------------+--------------------------+
| pheno_data.n_cases_both_sexes | pheno_data.n_cases_females | pheno_data.n_cases_males |
+-------------------------------+----------------------------+--------------------------+
|                         int64 |                      int64 |                    int64 |
+-------------------------------+----------------------------+--------------------------+
|                         15029 |                       7787 |                     6059 |
|                         15029 |                       7787 |                     6059 |
|                         15029 |                       7787 |                     6059 |
|                         15029 |                       7787 |                     6059 |
|                         15029 |                       7787 |                     6059 |
|                          3887 |                       1905 |                     1645 |
|                          3887 |                       1905 |                     1645 |
|                          3887 |                       1905 |                     1645 |
|                           957 |                        452 |                      443 |
|                          1260 |                        668 |                      518 |
+-------------------------------+----------------------------+--------------------------+
+----------------------+--------------------------------------------+-----------------------+
| pheno_data.data_type | pheno_data.meaning                         | pheno_data.path       |
+----------------------+--------------------------------------------+-----------------------+
| str                  | str                                        | str                   |
+----------------------+--------------------------------------------+-----------------------+
| "phecode"            | "Intestinal infection"                     | "infectious diseases" |
| "phecode"            | "Intestinal infection"                     | "infectious diseases" |
| "phecode"            | "Intestinal infection"                     | "infectious diseases" |
| "phecode"            | "Intestinal infection"                     | "infectious diseases" |
| "phecode"            | "Intestinal infection"                     | "infectious diseases" |
| "phecode"            | "Bacterial enteritis"                      | "infectious diseases" |
| "phecode"            | "Bacterial enteritis"                      | "infectious diseases" |
| "phecode"            | "Bacterial enteritis"                      | "infectious diseases" |
| "phecode"            | "Intestinal infection due to C. difficile" | "infectious diseases" |
| "phecode"            | "Viral Enteritis"                          | "infectious diseases" |
+----------------------+--------------------------------------------+-----------------------+
+-------------------------------+----------------+
| pheno_data.saige_heritability | pheno_data.pop |
+-------------------------------+----------------+
|                       float64 | str            |
+-------------------------------+----------------+
|                      3.55e-02 | "AFR"          |
|                      4.85e-02 | "CSA"          |
|                      1.45e-01 | "EAS"          |
|                      3.05e-02 | "EUR"          |
|                      1.96e-02 | "MID"          |
|                      0.00e+00 | "AFR"          |
|                      7.45e-02 | "CSA"          |
|                      5.88e-02 | "EUR"          |
|                      9.88e-02 | "EUR"          |
|                      4.60e-02 | "EUR"          |
+-------------------------------+----------------+
showing top 10 rows
```

Note that not every population was run for every variant or phenotype, so missing data is represented in different ways. Before the `explode_cols` step, the arrays may be different lengths across phenotypes. After exploding the columns, each phenotype will have a different number of columns associated with it. For variant missingness (e.g. a monomorphic variant in one population), the values themselves will be missing.

Now, the schema should look like:
```
----------------------------------------
Column fields:
    'pheno': str
    'coding': str
    'trait_type': str
    'pheno_data': struct {
        n_cases: int32, 
        n_controls: int32, 
        n_cases_both_sexes: int64, 
        n_cases_females: int64, 
        n_cases_males: int64, 
        data_type: str, 
        meaning: str, 
        path: str, 
        saige_heritability: float64, 
        pop: str
    }
    'pop_index': int32
----------------------------------------
Row fields:
    'locus': locus<GRCh37>
    'alleles': array<str>
    'gene': str
    'annotation': str
----------------------------------------
Entry fields:
    'summary_stats': struct {
        AC_Allele2: float64, 
        AF_Allele2: float64, 
        imputationInfo: float64, 
        N: int32, 
        BETA: float64, 
        SE: float64, 
        Tstat: float64, 
        `p.value.NA`: float64, 
        `AF.Cases`: float64, 
        `AF.Controls`: float64, 
        Pvalue: float64
    }
----------------------------------------
Column key: ['pheno', 'coding', 'trait_type']
Row key: ['locus', 'alleles']
----------------------------------------
```
Now, the can be filtered and annotated as a more standard Hail MatrixTable:
```
mt = mt.annotate_cols(lambda_gc=hl.methods.statgen._lambda_gc_agg(mt.Pvalue),
                      n_vars=hl.agg.count_where(hl.is_defined(mt.Pvalue)))
mt = mt.filter_cols((mt.trait_type == 'phecode') & (mt.lambda_gc > 0.9) & (mt.lambda_gc < 1.1))
```

We also provide the following derived datasets for convenience:

- Lambda GC per phenotype Table: `gs://ukb-diverse-pops/combined_results/all_lambdas.ht` (1.5 M)