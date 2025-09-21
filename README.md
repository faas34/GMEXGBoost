# GMEXGBoost
 the **GMEXGBoost** algorithm for hierarchical data

 # GMEXGBoost

This repository contains the R implementation of the **GMEXGBoost** algorithm as described in the paper:


---

## Overview
GMEXGBoost is a hybrid algorithm that combines **Generalized Linear Mixed Models (GLMMs)** with **XGBoost** to account for correlation structures in hierarchical and longitudinal data while maintaining high predictive performance.

---

## Requirements
- R (>= 4.2)  
- R packages:
  - `xgboost`
  - `lme4`
  - `randomForest`
  -  `rpart`
  -  `glmer`
  - `caret` (for cross-validation)  

Install packages with:  
```R
install.packages(c("xgboost", "lme4", "caret"))

install.packages("glmmTMB")

