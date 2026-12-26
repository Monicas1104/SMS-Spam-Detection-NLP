SMS Spam Detection Using NLP and Machine Learning

Project Overview:

This project focuses on classifying SMS messages as Spam or Ham (Legitimate) using Natural Language Processing (NLP) and Machine Learning techniques.

The system processes text messages, converts them into numerical features using TF-IDF vectorization, and applies machine learning classification algorithms to identify unwanted spam messages.

Objectives:

1. Understand and preprocess text data using NLP techniques.

2. Convert text messages into numerical features using TF-IDF.

3. Build machine learning models for spam classification.

4. Compare the performance of different classification algorithms.

5. Evaluate model performance using standard classification metrics.

Technologies Used:

Programming Language: Python

Libraries: Pandas, NumPy, Scikit-learn, NLTK, Matplotlib, Seaborn

NLP Technique: Text Preprocessing, TF-IDF Vectorization

Machine Learning Algorithms: Multinomial Naive Bayes, Logistic Regression

Development Environment: VS Code, Jupyter Notebook

Model Serialization: Joblib

Dataset: 

The project uses the SMS Spam Collection dataset, which contains text messages categorized into two classes:

Ham: Legitimate messages.

Spam: Unwanted or promotional messages.

Project Workflow

Data Loading: Loaded the SMS dataset using Pandas.

Data Cleaning: Handled missing values and removed duplicate records.

Label Encoding: Converted message labels into numerical values (Ham = 0, Spam = 1).

Text Preprocessing: Cleaned and prepared text messages for analysis.

Feature Extraction: Applied TF-IDF vectorization to transform text into numerical features.

Model Training: Implemented Multinomial Naive Bayes and Logistic Regression.

Model Evaluation: Evaluated the models using accuracy, precision, recall, F1-score and confusion matrix.

Model Saving: Saved the trained model and TF-IDF vectorizer using Joblib.

Machine Learning Models: 

Two classification algorithms were implemented and compared:

Multinomial Naive Bayes

Logistic Regression

Evaluation Metrics

The models were evaluated using:

Accuracy

Precision

Recall

F1-score

Confusion Matrix

Project Structure:

Email_Spam_Detection/
│
├── dataset/
│   └── SMSSpamCollection
│
├── spam_detection.ipynb
├── requirements.txt
├── spam_model.pkl
├── tfidf_vectorizer.pkl
├── .gitignore
└── README.md

Installation and Setup

1. Clone the repository

git clone https://github.com/Monicas1104/SMS-Spam-Detection-NLP.git

2. Navigate to the project directory

cd SMS-Spam-Detection-NLP

3. Create a virtual environment

python -m venv .venv

4. Activate the virtual environment (Windows)

.venv\Scripts\activate

5. Install the required libraries

pip install -r requirements.txt

6. Open the Jupyter Notebook

jupyter notebook spam_detection.ipynb

Run the notebook cells to explore the dataset, preprocess messages, train the models and evaluate their performance.

Future Improvements

Develop a web interface using Flask or Streamlit.

Test the model with additional real-world SMS messages.

Improve model performance through hyperparameter tuning.

Deploy the application for interactive spam detection.

Author

Monica S.

B.Tech – Computer Science and Business Systems

GitHub: Monicas1104

Repository

SMS Spam Detection Using NLP and Machine Learning
