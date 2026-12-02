# Employee Attrition Prediction Using Machine Learning

## Project overview
This project explores employee attrition and builds machine learning classification models to predict whether an employee is likely to leave (`Yes`) or stay (`No`). It follows the 12 stages listed in the Practical Machine Learning (PML) project guidelines.

## Dataset
- **File:** `HR_Attrition_Dirty.xlsx`
- **Observed original size:** 410 rows × 15 columns
- **Target:** `Attrition`
- **Target classes in the original file:** 348 `No`, 62 `Yes`
- **Duplicate rows found in the original file:** 10
- **Notable data-quality issues:** missing values, inconsistent text casing/spacing, and numeric-looking values stored as text.
- **Optional columns:** `OptionalExitInterviewStatus` and `OptionalWellnessFeedback` contain very high missingness and are excluded from prediction in the suggested workflow.

> Note: This is the uploaded 410 × 15 project file. Do not describe it as the full 1,470 × 35 IBM HR Analytics dataset. Record the dataset source exactly as provided by your coordinator or original download page. Do not invent a source URL.

## Project objectives
1. Explore employee data and patterns associated with attrition.
2. Clean and preprocess the dataset.
3. Select relevant input features.
4. Train multiple classification models.
5. Compare model performance using suitable metrics.
6. Tune selected models and interpret the final results.

## Machine learning problem
- **Type:** Supervised binary classification.
- **Target:** `Attrition`
- **Labels:** `No` = stayed; `Yes` = left.
- The suggested code maps `No` to 0 and `Yes` to 1.

## Algorithms
- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting

## Evaluation
The project uses:
- Accuracy
- Precision for the `Yes` class
- Recall for the `Yes` class
- F1-score for the `Yes` class
- Confusion Matrix
- ROC-AUC (when predicted probabilities are available)

Because the target classes are imbalanced, do not rely on accuracy alone. Discuss recall and F1 for employees who left.

## Workflow
1. Problem identification and objectives
2. Dataset collection and description
3. Data understanding and exploration
4. Exploratory Data Analysis (EDA)
5. Data cleaning and preprocessing
6. Feature selection and engineering
7. Train-test split
8. Model selection
9. Model training
10. Model evaluation and comparison
11. Hyperparameter tuning
12. Final result, interpretation, limitations and conclusion

## Requirements
Install the required Python packages:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter
```

## Run the project

### Option A — Google Colab
1. Open Google Colab and create a new notebook.
2. Upload `HR_Attrition_Dirty.xlsx` using:

```python
from google.colab import files
uploaded = files.upload()
```

3. Run the notebook cells in order.

### Option B — Local Jupyter Notebook
1. Put the notebook and `HR_Attrition_Dirty.xlsx` in the same folder.
2. Install requirements:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter
```

3. Start Jupyter:

```bash
jupyter notebook
```

4. Open the notebook and run cells from top to bottom.

## Important methodology notes
- Duplicate rows are removed before modelling.
- Text categories are standardized by trimming spaces and normalizing case.
- `DistanceFromHome` and `MonthlyIncome` are converted to numeric values; invalid text entries become missing values.
- The two optional feedback columns are excluded due to very high missingness and possible lack of availability at prediction time.
- Numerical missing values are imputed with the median; categorical missing values are imputed with the most frequent category, inside the modelling pipeline.
- Categorical features are one-hot encoded.
- Numerical features are scaled in the shared preprocessing pipeline. Scaling is particularly useful for Logistic Regression; tree-based models generally do not require it.
- A stratified 80:20 train-test split is used to preserve the target-class proportions.
- Cross-validation and GridSearchCV are performed on the training set. The test set is reserved for final evaluation.
- Outliers are inspected and are not automatically removed unless there is evidence of an invalid value.
- Feature importance indicates model usefulness/association, not causation.

## Suggested notebook/report sections
1. Introduction
2. Problem statement and objectives
3. Dataset description
4. Data loading and understanding
5. Data quality checks
6. Exploratory data analysis
7. Data cleaning and preprocessing
8. Feature selection
9. Train-test split
10. Model selection and training
11. Model evaluation and comparison
12. Hyperparameter tuning
13. Final test results
14. Feature importance
15. Conclusion and limitations


