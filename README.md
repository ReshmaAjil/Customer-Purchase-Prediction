# Customer-Purchase-Prediction
Machine Learning models comparing Logistic Regression, Decision Tree, Random Forest, SVM, KNN, Gradient Boosting, and XGBoost on Social Network Ads dataset
Social Network Ads – Machine Learning Classification Project

This project analyzes the Social Network Ads dataset to predict whether a user will purchase a product based on key demographic and behavioral features. The workflow includes data preprocessing, exploratory data analysis (EDA), model training, and multi-model comparison using several machine learning algorithms.

The project is designed as a complete end-to-end classification pipeline and is suitable for learning, portfolio building, and demonstrating practical ML skills.

📌 Objectives

Understand user purchasing behavior using demographic features

Build multiple ML models and compare performance

Visualize the dataset for insights and feature relationships

Generate synthetic data for experimentation

Present a clear and replicable workflow for beginners and practitioners

📂 Dataset

Source: Kaggle – Social Network Ads
Features include:

User ID

Gender

Age

EstimatedSalary

Purchased (Target)

A synthetic dataset of 200 rows is also programmatically generated to simulate real-world patterns.

🧹 Data Preprocessing

Dropped unnecessary features

Encoded categorical variables (Gender)

Checked for null or inconsistent values

Split into train/test sets (80/20)

Optional: Scaling for SVM & KNN (recommended)

📊 Exploratory Data Analysis

The notebook includes:

Age distribution histogram

Gender distribution count plot

Salary boxplot

Age vs Salary scatter plot (colored by purchase)

Correlation heatmap

These visualizations help identify patterns like:

Older users purchase more frequently

Higher salary increases purchase likelihood

Gender has limited influence

🤖 Machine Learning Models Used

The following models were trained and evaluated:

Logistic Regression

Decision Tree Classifier

Random Forest Classifier

Support Vector Machine (SVM)

K-Nearest Neighbors (K=5)

Gradient Boosting Classifier

XGBoost Classifier (if installed)

Each model is evaluated with:

Accuracy Score

Classification Report

Confusion Matrix

This allows a transparent comparison of model performance.

🏆 Model Comparison Framework

A clean dictionary-based loop trains all models uniformly:

for name, model in models.items():
    model.fit(X_train, y_train)
    y_pred = model.predict(X_test)
    print(name, accuracy_score(y_test, y_pred))


This ensures consistent benchmarking across algorithms.

🧪 Synthetic Dataset Generation

To simulate realistic behaviour, a synthetic dataset is generated using:

Controlled distributions

Age–salary driven purchase probabilities

Randomized demographic attributes



📈 Key Findings (Example)

Ensemble models (Random Forest, Gradient Boosting) typically outperform single algorithms.

Logistic Regression provides a strong baseline with interpretability.

Age and EstimatedSalary are the most influential features.

🛠 Technologies Used

Python

Pandas, NumPy

Scikit-learn

Seaborn, Matplotlib

XGBoost (optional)

KaggleHub (dataset download)

