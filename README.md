# E-commerce Revenue Prediction using Machine Learning

## Project Overview

This project uses Machine Learning to predict whether an e-commerce transaction results in revenue. A Decision Tree Classifier is used to learn patterns from the dataset and classify revenue outcomes.

The project focuses on data preprocessing, feature transformation, model training, evaluation, and hyperparameter tuning.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

## Machine Learning Workflow

1. **Data Loading:** Loaded the e-commerce dataset using Pandas.
2. **Feature Selection:** Separated the input features from the target variable (`Revenue`).
3. **Data Preprocessing:**
   - Used `StandardScaler` to scale numerical features.
   - Used `OneHotEncoder` to convert categorical features into numerical form.
   - Combined both transformations using `ColumnTransformer`.
4. **Train-Test Split:** Divided the dataset into 80% training data and 20% testing data using stratified sampling.
5. **Model Building:** Implemented a Decision Tree Classifier with:
   - `max_depth = 6`
   - `min_samples_leaf = 30`
   - `class_weight = "balanced"`
6. **Pipeline:** Combined preprocessing and model training using Scikit-learn's Pipeline.
7. **Hyperparameter Tuning:** Applied GridSearchCV with 5-fold cross-validation to find suitable values for `max_depth` and `min_samples_leaf`.

## Model Evaluation

The model was evaluated using:

- F1-Score
- Confusion Matrix
- Classification Report

**Reported F1-Score: 0.62 (62%)**

## Hyperparameter Tuning

GridSearchCV was used to test the following combinations:

| Parameter | Values |
|---|---|
| max_depth | 4, 6, 8 |
| min_samples_leaf | 20, 30, 50 |
| Cross-validation | 5-fold |
| Scoring | F1-Score |

The best hyperparameters were selected based on the cross-validation F1-score.

## Project Structure

```text
E-commerce-Revenue-Prediction/
│
├── Untitled13.ipynb
├── shop_smart_ecommerce.csv
└── README.md
```

## How to Run the Project

1. Clone this repository:

```bash
git clone <your-repository-link>
```

2. Install the required libraries:

```bash
pip install numpy pandas scikit-learn jupyter
```

3. Place the dataset `shop_smart_ecommerce.csv` in the appropriate location.

4. Open the Jupyter Notebook:

```bash
jupyter notebook
```

5. Run the notebook cells sequentially.

## Key Learnings

- Data preprocessing for numerical and categorical features.
- Building machine learning pipelines.
- Implementing Decision Tree Classification.
- Evaluating classification models using F1-score.
- Hyperparameter optimization using GridSearchCV.

## Future Improvements

- Compare Decision Tree performance with other classification algorithms.
- Experiment with additional hyperparameters.
- Improve model performance through feature engineering and model comparison.
- Evaluate the tuned model on the test dataset.
