Spam Message Detector

Project Overview

This project classifies SMS messages into two categories: Spam and Ham using Machine Learning and Natural Language Processing (NLP).

Technologies Used

- Python
- Google Colab
- Pandas
- Scikit-learn
- TF-IDF Vectorizer
- Machine Learning

Dataset

The project uses the "sms_messages.csv" dataset provided with the task files.

The dataset contains two columns:

- Label
- Message

Machine Learning Algorithms

1. Multinomial Naive Bayes
2. Logistic Regression

Data Preprocessing

- Convert text into lowercase.
- Remove punctuation.
- Clean SMS messages.
- Convert text into numerical features using TF-IDF.

Model Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Confusion Matrix

[[945   1]
 [ 13 145]]

The best-performing model is selected based on evaluation results.

Prediction

The project includes a "predict_message(message)" function to classify new SMS messages as Spam or Ham.

Conclusion

The Spam Message Detector successfully identifies spam and genuine SMS messages using Machine Learning techniques.
