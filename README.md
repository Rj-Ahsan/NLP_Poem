📚 Poem Classification using NLP
Firstly use nlp from scratch, Then
📌 Project Overview

This project focuses on classifying poems into different genres using Natural Language Processing (NLP) techniques and Machine Learning. The goal is to analyze poem text data, preprocess it, and build a model that can automatically predict the genre of a poem.

🎯 Problem Statement

Given a poem's text, classify it into one of the following genres:

Music
Death
Environment
Affection
🧠 Approach
1. Data Preprocessing
Text cleaning (removal of extra space etc.)
Lowercasing text
Tokenization
Feature extraction using TF-IDF 
2. Model Building
Logistic Regression classifier
Balanced class handling using class_weight='balanced'
Hyperparameter tuning (e.g., regularization C value)
3. Evaluation
Accuracy score
Precision, Recall, F1-score
Confusion matrix
📊 Dataset

The dataset consists of labeled poems categorized into different genres. It is split into training and testing sets.

⚙️ Tech Stack
Python 🐍
Pandas
NumPy
Scikit-learn
NLP techniques (TF-IDF, text preprocessing)
