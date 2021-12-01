This script performs the following tasks: 
- input data preparation
    - removal of singletons
    - binary encoding of the labels 
    - smote oversampling
- hyperparameter optimization to achieve highest macro-fmeasure 
    - stratified 10 times repeated holdout grid search for `mtry`:[16, 20], `ntree`:[50, 500] with a step of 50
    - given the optimal `mtry`= 17 and `ntree` = 300, stratified 10 times repeated holdout search for predict_threshold = [0.1, 0.9] with a step of 0.1





