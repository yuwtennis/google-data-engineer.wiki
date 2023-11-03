## Overview

This page is a note from the book which is about Logistic Regression.

## Tutorials

### General model construction

1. Data Preparation using dataset in BigQuery

* Training dataset
* Evaluation dataset

2. Modeling using LogistRegressionModel class in pyspark
  2.1 Labeling using LabeledPoint class  
  2.2 Training

3. Evaluation using evaluation dataset  
  3.1 How many flights are canceled and non-canceled  
  3.2 Accuracy for canceled flights  
  3.3 Accuracy for non-cancelled flights

### Feature selection

1. Data Preparation using dataset in BigQuery
  * Training dataset  
  * Evaluation dataset  
  * Based on random seed mark 20 % of training datasets as *held out* dataset

2. Modeling and Evaluation 
  * Calculate _Root Mean Square Error_ using the features in the initially created models  
  * For Nth feature  (iteration)
      * Labeling for correct dataset  
      * Training  
      * Evaluate using held out dataset

3. Final evaluation