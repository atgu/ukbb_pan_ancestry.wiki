The results of this analysis are released in two main formats:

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

The rows are indexed by locus and alleles, while the columns are indexed by phenotype (using a composite key of phenotype, coding, and trait type). The column fields are packed in the `pheno_data` array which has one element per population that was run.

```
phenotype_ht = mt.cols()
phenotype_ht.show(2, truncate=50, width=100)
+---------+--------------+------------+----------------------------------------------------+
| pheno   | coding       | trait_type | pheno_data                                         |
+---------+--------------+------------+----------------------------------------------------+
| str     | str          | str        | array<struct{n_cases: int32, n_controls: int32,... |
+---------+--------------+------------+----------------------------------------------------+
| "008"   | "both_sexes" | "phecode"  | [(215,6421,15029,7787,6059,"phecode","Intestina... |
| "008.5" | "both_sexes" | "phecode"  | [(89,6421,3887,1905,1645,"phecode","Bacterial e... |
+---------+--------------+------------+----------------------------------------------------+
```

Trait types have one of the following values:
```
phenotype_ht.aggregate(hl.agg.counter(phenotype_ht.trait_type))
# {'biomarkers': 30,
#  'categorical': 3692,
#  'continuous': 827,
#  'icd_all': 934,
#  'phecode': 1328,
#  'prescriptions': 402}
```

Note that not every population was run for every variant or phenotype, so missing data is represented in different ways.

We also provide the following derived datasets for convenience:

- Lambda GC per phenotype Table: `gs://ukb-diverse-pops/combined_results/all_lambdas.ht` (1.5 M)