This script creates the kmer matrix given the input dataset and the selected k-value.

### Inputs
- ```taxa_file```: filepath of the input data (default is the `'emp-data/emp-taxonomy-train-test.csv'`, filepath of the training subset)
- ```k```: k-mer length chosen from the results of the previous step `01_k_selection_tool.R` (default value is `6`)

The input file must contain the taxonomies and the nucleotide reads of each sequence organized in a table, following the structure presented below:

| ID | kingdom | phylum | class | order | family | genus | species | sequence |
| --------- | --------- | --------- | --------- | --------- | --------- | --------- | --------- | --------- | 
| ID-10213 | k__Bacteria | p__Bacteroidetes | c__[Rhodothermi] | o__[Rhodothermales] | f__Rhodothermaceae | Unassigned | Unassigned | TACGGAGGGT... | 
| ID-24128 | k__Bacteria | p__Bacteroidetes | c__[Rhodothermi] | o__[Rhodothermales] | Unassigned | Unassigned | Unassigned | TACGGAGGGT... | 
| ID-89036 | k__Bacteria | p__Bacteroidetes | c__[Rhodothermi] | o__[Rhodothermales] | f__Rhodothermaceae | Unassigned | Unassigned | TACGGAGGCA... |

### Outputs
For `k`=6 the script creates a csv file named `kmerMatrix_k_6.csv`, that contains a 6-mer count matrix of the following structure:
| AAAGGG | AAATCC | AACTGC | AACTGT | ... | 
| ----- | ----- | ----- | ----- | ----- |
| 1 | 0 | 0 | 0 | ... | 
| 1 | 0 | 1 | 0 | ... | 
| 0 | 0 | 1 | 1 | ... | 

By default, the file is saved in the folder [Output/kmer-matrix-creation](https://github.com/BiodataAnalysisGroup/k-taxatree/tree/main/Output/kmer-matrix-creation).