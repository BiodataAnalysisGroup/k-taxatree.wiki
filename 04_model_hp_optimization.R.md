This script performs the following steps: 
- input data preparation
    - removal of singletons
    - binary encoding of the labels 
    - smote oversampling
- hyperparameter optimization to achieve highest macro-fmeasure 
    - stratified 10 times repeated holdout grid search for mtry:[16, 20], ntree:[50, 500] with a step of 50
    - given the optimal mtry= 17 and ntree = 300, stratified 10 times repeated holdout search for predict_threshold = [0.1, 0.9] with a step of 0.1


### Inputs
The script requires as input the taxonomy table of the training subset, located in the `emp-taxonomy-train-test.csv` file in the [emp-data](https://github.com/BiodataAnalysisGroup/k-taxatree/tree/main/emp-data) folder and the kmer count matrix produced by the previous steps `kmerMatrix_fs.csv` in the folder [Output/preprocessing](https://github.com/BiodataAnalysisGroup/k-taxatree/tree/main/Output/preprocessing). Both of the paths are hardcoded in the script in lines 44 and 49 respectively. 

To perform the hyperparameter optimization the following parameters (Lines: 22-26) were used for:
- stratified 10 times repeated holdout grid search for mtry and ntree:
    - `mtry_list`: `c(16, 17, 18, 19, 20)`
    - `ntrees_list`: `seq(50, 500, 50)`
    - `num_of_experiments`: `10`
    - `predict_theshold`: `0.5`
    - `output_folder`: `'Output/hp optimization'`
- stratified 10 times repeated holdout search for predict_threshold:
    - `mtry_list`: `17`
    - `ntrees_list`: `300`
    - `num_of_experiments`: `10`
    - `predict_theshold`: `seq(0.1, 0.9, 0.1)`
    - `output_folder`: `'Output/predict threshold'`

### Outputs
The entire process was performed in an Ubuntu server with 141GB RAM and 32 cores and required a total of 14 days. It calculates the following metrics: 
- `accuracy`,
- `micro-precision`
- `macro-precision` 
- `micro-recall` 
- `macro-recall` 
- `micro-fmeasure` 
- `macro-fmeasure` 
- `hamming-loss`
- `subset-accuracy`
- `average_precision` 
- `one_error` 
- `coverage` 
- `ranking_loss`

for the different hyperparameter combinations mentioned above. The results are stored in matrices of the following format:

| hyperparameters(e.g. predict_threshold) | accuracy | micro-precision | macro-precision | micro-recall | macro-recall | micro-fmeasure | macro-fmeasure | ... |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| 0.5 | 0.929860984364543 | 0.990425449772218 | 0.986266763116727 | 0.939982412428551 | 0.7265836797449 | 0.964544873481972 | 0.776589850688802 | ... |

The files are stored by default in the folders [Output/hp optimization](https://github.com/BiodataAnalysisGroup/k-taxatree/tree/main/Output/hp%20optimization) and [Output/predict threshold](https://github.com/BiodataAnalysisGroup/k-taxatree/tree/main/Output/predict%20threshold).


