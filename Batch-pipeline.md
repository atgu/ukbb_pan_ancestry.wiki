## Batch pipeline

### Initial run

- Phenotypes are loaded into a MatrixTable using [load_phenotype_data.py](https://github.com/atgu/ukbb_pan_ancestry/blob/master/load_phenotype_data.py)

- The pipeline is run using Hail Batch in the script [saige_pan_ancestry.py](https://github.com/atgu/ukbb_pan_ancestry/blob/master/saige_pan_ancestry.py)

- Results are loaded into a MatrixTable using [load_all_results.py](https://github.com/atgu/ukbb_pan_ancestry/blob/master/load_all_results.py)

For the initial run, it is recommended to run the Batch submission script ([saige_pan_ancestry.py](https://github.com/atgu/ukbb_pan_ancestry/blob/master/saige_pan_ancestry.py)) on a VM the cloud as it requires lots of memory and fast access to `gs://` files. The initial pipeline spanned approximately 4 million CPU-hours.

### How to run additional phenotypes

(Internal only)