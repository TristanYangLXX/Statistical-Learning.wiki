Generalization

Flexibility - wiggliness

Hyperparameter tuning - 
<img width="733" alt="Screenshot 2024-09-29 at 2 04 10 PM" src="https://github.com/user-attachments/assets/4be701a3-c9d9-4add-aec7-462ff44ed9a7">

Cross-Validation Pipeline
<img width="736" alt="Screenshot 2024-09-29 at 2 08 35 PM" src="https://github.com/user-attachments/assets/9dfb6b30-f492-4f7d-b96f-52e32331dc24">

Data Preprocessing Pipeline Using Scikit-learn

These are key tools from scikit-learn, a popular machine learning library:

SimpleImputer: This is used to fill in missing data (e.g., you can use it to replace missing values with the mean, median, or another strategy).

OneHotEncoder: This is for categorical data. It converts categorical features into a format that can be provided to machine learning algorithms (e.g., turning a "color" column with values ["red", "blue", "green"] into binary columns).

StandardScaler: This normalizes numerical data. It scales features so they have zero mean and unit variance, which is useful for algorithms that rely on distances (e.g., k-NN or SVM).

Pipeline: Pipelines allow you to chain together multiple processing steps, making it easier to apply a sequence of transformations to the data (e.g., imputing missing values, scaling, and encoding) and then train a model.

ColumnTransformer: This allows you to apply different preprocessing steps to different columns in your dataset. For example, you might want to scale numerical data and apply one-hot encoding to categorical data simultaneously.