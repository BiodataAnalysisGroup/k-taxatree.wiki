This script utilizes the model created in the `05_final_model.R` step and makes predictions for the validation subset.

### Inputs
It requres as inputs:
1. the file with the validation subset `emp-taxonomy-validation.csv` in the [emp-data](https://github.com/BiodataAnalysisGroup/k-taxatree/tree/main/emp-data) folder, hardcoded in line 44
2. the model generated in the previous step, hardcoded in line 33
3. the selected features, provided by the `kmerMatrix_fs.csv` file generated in step `03_feature_selection.R`
4. `predict_threshold`: the prediction threshold (default value is `0.2`) 
5. `max_prob`: boolean variable that determines whether to keep only the label with the maximum probability per taxonomic level (`TRUE`) or not (`FALSE`)

### Outputs
It calculates the following metrics: 
- `accuracy`,
- `micro-precision`
- `macro-precision` 
- `micro-recall` 
- `macro-recall` 
- `micro-fmeasure` 
- `macro-fmeasure` 

The results are stored in the file `final-metrics.csv` in the following format:

| accuracy | micro-precision | macro-precision | micro-recall | macro-recall | micro-fmeasure | macro-fmeasure |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| 0.929860984364543 | 0.990425449772218 | 0.986266763116727 | 0.939982412428551 | 0.7265836797449 | 0.964544873481972 | 0.776589850688802 |

The file is stored by default in the folder [Output/validation-predictions](https://github.com/BiodataAnalysisGroup/k-taxatree/tree/main/Output/validation-predictions).
