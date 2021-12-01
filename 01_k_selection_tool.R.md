This script implements a  method to determine the k-value that best separates the different classes of the dataset. It calculates the average silhouette score of the classes of each taxonomic level and saves the results in the folder [k-selection](https://github.com/BiodataAnalysisGroup/k-taxatree/tree/main/Output/k-selection). 

### Inputs
The script requires the following input parameters:
- ```taxa_file``` : filepath of the input data (default is the `'emp-data/emp-taxonomy-train-test.csv'`, filepath of the training subset)
- ```kvals```: numerical vector of the k-values that will be checked (default is `c(4:9)`)

The input file must contain the taxonomies and the nucleotide reads of each sequence organized in a table, following the structure presented below:

| ID | kingdom | phylum | class | order | family | genus | species | sequence |
| --------- | --------- | --------- | --------- | --------- | --------- | --------- | --------- | --------- | 
| ID-10213 | k__Bacteria | p__Bacteroidetes | c__[Rhodothermi] | o__[Rhodothermales] | f__Rhodothermaceae | Unassigned | Unassigned | TACGGAGGGT... | 
| ID-24128 | k__Bacteria | p__Bacteroidetes | c__[Rhodothermi] | o__[Rhodothermales] | Unassigned | Unassigned | Unassigned | TACGGAGGGT... | 
| ID-89036 | k__Bacteria | p__Bacteroidetes | c__[Rhodothermi] | o__[Rhodothermales] | f__Rhodothermaceae | Unassigned | Unassigned | TACGGAGGCA... |

The input data are provided in the folder [emp-data](https://github.com/BiodataAnalysisGroup/k-taxatree/tree/main/emp-data).

### Outputs
The script creates a file named `silhouette_scores.txt`, that contains the average silhouette score of the classes of each taxonomic level, of the following structure:
| k | kingdom | phylum | class | order | 
| ----- | ----- | ----- | ----- | ----- |
| 4 | 0.1746156 | -0.01131122 | 0.05735578 | 0.1002412 | 

Considering the fact that the optimal k-value may be different for each taxonomic level, it is up to the user to select the k-value considers the most appropriate. In the case of this dataset, we select k = 6. The output file is saved in the folder [Output/k-selection](https://github.com/BiodataAnalysisGroup/k-taxatree/tree/main/Output/k-selection).


 
