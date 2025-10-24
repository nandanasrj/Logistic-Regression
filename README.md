Logistic-Regression 
Objective:
To build a binary classifier using Logistic Regression that predicts whether a breast tumor is malignant or benign.

Dataset Used:
Breast Cancer Wisconsin Dataset (data.csv)
Target variable: diagnosis
M → Malignant (1)
B → Benign (0)
Dropped unnecessary columns: id, Unnamed: 32
Tools and Libraries: Google Colab, Python, Scikit-learn, Pandas, Matplotlib, Seaborn

Procedure Followed:
Data Loading and Cleaning
Loaded data.csv using Pandas.
Dropped irrelevant columns (id, Unnamed: 32).
Checked for missing values and verified data integrity.

Feature Preparation
Separated independent features (X) and dependent variable (y).
Converted the categorical target column diagnosis into binary form using:
M → 1 (Malignant), B → 0 (Benign).

Train-Test Split
Split the dataset into 80% training and 20% testing using train_test_split().

Feature Standardization
Applied StandardScaler() to standardize the features for better convergence.

Model Training
Trained a Logistic Regression model with max_iter=1000 on the scaled data.

Model Evaluation
Evaluated the model using:
Confusion Matrix
Precision, Recall, and F1-Score
ROC Curve and AUC score
Threshold Tuning
Adjusted the decision threshold (default = 0.5) to test how model sensitivity and specificity change.

Sigmoid Function Explanation
Explained the role of the sigmoid function used in Logistic Regression for probability estimation.

Outputs Obtained:
Confusion Matrix heatmap
ROC Curve visualization
Precision, Recall, and AUC values

Result:
Successfully implemented and evaluated a Logistic Regression model capable of accurately classifying breast tumors as malignant or benign.
