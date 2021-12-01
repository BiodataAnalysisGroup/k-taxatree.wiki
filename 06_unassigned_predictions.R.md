This script utilizes the model created in the `05_final_model.R` step and makes predictions for the yet unassigned sequences of the EMP dataset.

### Inputs
It requres as inputs:
1. the file with the sequences `Unassigned-sequences.csv` in the [emp-data](https://github.com/BiodataAnalysisGroup/k-taxatree/tree/main/emp-data) folder, hardcoded in line 21
2. the model generated in the previous step, hardcoded in line 24
3. the selected features, provided by the `kmerMatrix_fs.csv` file generated in step `03_feature_selection.R`
4. `predict_threshold`: the prediction threshold (default value is `0.2`) 
5. `max_prob`: boolean variable that determines whether to keep only the label with the maximum probability per taxonomic level (`TRUE`) or not (`FALSE`)

### Outputs
The script produces a table containing the true labels (pseudo labels required to run the model), probability of each label and the response (TRUE or FALSE) for each one, based on the defined prediction threshold. They are saved in the file `unassigned-predictions.csv` in the folder [Output/unassigned-predictions](https://github.com/BiodataAnalysisGroup/k-taxatree/tree/main/Output/unassigned-predictions). 

In case `max_prob` is set to `TRUE` it also produces a table with the predicted label per taxonomic level and its corresponding probability. The table has the following structure:

|    | superkingdom | phylum | class | order |
| ----- | ----- | ----- | ----- | ----- |
| ID-4215 | Archaea 0.942777777777778 | _lp_Parvarchaeota_rp_ 0.869148148148148 | _lp_Parvarchaea_rp_ 0.869148148148148 | WCHD3_30 0.838037037037037 |
| ID-53853 | Archaea 0.789861111111111 | _lp_Parvarchaeota_rp_ 0.561438405797101 | _lp_Parvarchaea_rp_ 0.552688405797101 | WCHD3_30 0.461160628019324 |