This script generates the final model given the hyperparameters chosen by the user during the previous steps. 

### Inputs
The script requires as input the taxonomy table of the training subset, located in the `emp-taxonomy-train-test.csv` file in the [emp-data](https://github.com/BiodataAnalysisGroup/k-taxatree/tree/main/emp-data) folder and the kmer count matrix produced by the previous steps `kmerMatrix_fs.csv` in the folder [Output/preprocessing](https://github.com/BiodataAnalysisGroup/k-taxatree/tree/main/Output/preprocessing). Both of the paths are hardcoded in the script in lines 32 and 36 respectively. 

It creates a multi-label Random forest model with the following parameters:
- `ntree`: 300
- `mtry`: 17

defined in lines 25-26.

### Outputs
The final model is saved in the file `model.rds` in the folder [Output/final-model](https://github.com/BiodataAnalysisGroup/k-taxatree/tree/main/Output/final-model). 