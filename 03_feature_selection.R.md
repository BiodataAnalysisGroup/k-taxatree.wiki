This script performs a few preprocessing steps aiming to remove the non informative features. 

It can be run directly after the `02_kmer_matrix_creation.R` script, since the input is the matrix generated in the previous step and the path to read the file is hardcoded in the script in line 10. In this application, the number of the initial features is 4095. The script performs the steps:
1. removal of features with near zero variance (uses the function `caret::nearZeroVar()` with parameters: `freqCut = 15` and `uniqueCut = 0.1`)
2. removal of highly correlated features (uses the function `caret::findCorrelation()` with `cutoff = .8`)
3. Principal Components Analysis (PCA), in order to utilize the rotation table with the contributions of the initial features to the construction of the new features that add up to a cumulative information percentage of 95%. Subsequently, removal of the initial features that contribute less than the absolute mean three standard deviations to the information percentage of all the new features individually. 

### Input
In any case the input file must be a kmer count matrix of the following structure:
| AAAGGG | AAATCC | AACTGC | AACTGT | ... | 
| ----- | ----- | ----- | ----- | ----- |
| 1 | 0 | 0 | 0 | ... | 
| 1 | 0 | 1 | 0 | ... | 
| 0 | 0 | 1 | 1 | ... | 


### Output
The script generates another kmer count matrix with 340 features, that has the same structure as the input matrix. By default, the matrix is saved in the file `kmerMatrix_fs.csv` in the folder [Output/preprocessing](https://github.com/BiodataAnalysisGroup/k-taxatree/tree/main/Output/preprocessing)
