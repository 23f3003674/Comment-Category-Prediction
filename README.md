Title: Comment Category Prediction
Project Overview
The objective of this project was to develop a robust machine learning model capable of predicting comment categories using multi-modal data. The challenge involved classifying over 1 lakh entries by integrating text with numerical and categorical features. To ensure scalability and reproducibility, I engineered a comprehensive data pipeline to handle large-scale training and preprocessing.

Problem Statement
This project aims to accurately predict the category of user-generated comments by using metadata and textual content.

Technical Methodology
Exploratory Data Analysis (EDA): I performed an initial analysis to understand feature distributions and relationships. The EDA revealed that the numerical data was significantly right-skewed and contained outliers.

Data Transformation: To normalize the numerical features and mitigate the impact of outliers, I applied Log Transformation.

Handling Class Imbalance: The dataset exhibited a clear class imbalance. I utilized SMOTE (Synthetic Minority Over-sampling Technique) to generate synthetic data points for minority classes, ensuring the model did not become biased toward the majority labels.

Natural Language Processing (NLP): For the textual data, I implemented TF-IDF Vectorization. This approach was chosen to down-weight common stop words and highlight unique, meaningful terms by calculating their frequency across both individual documents and the entire corpus.

Feature Engineering:

Categorical Data: Processed using One-Hot Encoding.

Numerical Data: Standardized using StandardScaler to ensure all features contributed equally to the model’s performance.

Modeling and Performance
I evaluated several classification algorithms to find the most effective solution:

Logistic Regression: Emerging as the top-performing model, achieving a Validation F1-score of 0.81 and a Test F1-score of 0.808.

Ridge Classifier: Demonstrated strong performance as the second-best model.

Linear SVC: Provided competitive results for high-dimensional text classification.

Conclusion
The final pipeline successfully integrates text and metadata to provide high-accuracy predictions. The use of SMOTE and Log Transformation proved critical in handling the inherent noise and imbalance of real-world comment data.
