# 📚 Poem Genre Classification using NLP

An **NLP and Machine Learning** project that classifies poems into different genres based on their textual content. The project demonstrates an end-to-end text classification pipeline, from preprocessing raw poem text to extracting numerical features and training a machine learning classifier.

## 🎯 Project Objective

The goal is to automatically classify a given poem into one of four categories:

* 🎵 **Music**
* 💀 **Death**
* 🌍 **Environment**
* ❤️ **Affection**

The project focuses on applying fundamental **Natural Language Processing techniques from scratch** and building a practical text classification system.

## 🔄 Project Workflow

```text
Raw Poem Text
      ↓
Text Cleaning
      ↓
Lowercasing
      ↓
Tokenization
      ↓
Text Preprocessing
      ↓
TF-IDF Feature Extraction
      ↓
Logistic Regression
      ↓
Prediction
      ↓
Model Evaluation
```

## 🧹 NLP Preprocessing

The text preprocessing pipeline includes:

* Removing unnecessary spaces and text noise
* Converting text to lowercase
* Tokenizing poem text
* Preparing textual data for feature extraction
* Converting text into numerical representations using **TF-IDF**

## 🧠 Machine Learning Model

### Logistic Regression

A **Logistic Regression classifier** is used to predict the genre of each poem.

To improve classification performance on imbalanced data, the project uses:

* `class_weight='balanced'`
* Regularization
* Hyperparameter tuning of the `C` parameter

## 📊 Model Evaluation

The classifier is evaluated using several classification metrics:

* **Accuracy**
* **Precision**
* **Recall**
* **F1-Score**
* **Confusion Matrix**

These metrics provide a detailed view of how well the model performs across the different poem genres.

## 🗂️ Dataset

The dataset contains labeled poems divided into four genres:

| Genre          | Description                                       |
| -------------- | ------------------------------------------------- |
| 🎵 Music       | Poems related to music and musical themes         |
| 💀 Death       | Poems focused on death and mortality              |
| 🌍 Environment | Poems related to nature and environmental themes  |
| ❤️ Affection   | Poems involving love, emotions, and relationships |

The dataset is divided into **training and testing sets** for model development and evaluation.

## 🛠️ Technologies & Libraries

* **Python**
* **Pandas**
* **NumPy**
* **Scikit-learn**
* **Natural Language Processing**
* **TF-IDF**
* **Logistic Regression**
* **Jupyter Notebook**

## 📁 Project Structure

```text
NLP_Poem/
│
├── Poem_Classification.ipynb
├── README.md
└── ...
```

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Rj-Ahsan/NLP_Poem.git
cd NLP_Poem
```

### 2. Install Dependencies

```bash
pip install pandas numpy scikit-learn jupyter
```

### 3. Run the Notebook

```bash
jupyter notebook Poem_Classification.ipynb
```

Open the notebook and run the cells sequentially to reproduce the preprocessing, feature extraction, training, and evaluation pipeline.

## 📌 Key Learning Outcomes

This project demonstrates practical understanding of:

* Natural Language Processing fundamentals
* Text preprocessing
* Tokenization
* TF-IDF feature extraction
* Text classification
* Logistic Regression
* Handling class imbalance
* Hyperparameter tuning
* Classification evaluation metrics
* Confusion matrix analysis

## 🔮 Future Improvements

* Experiment with **Naive Bayes, SVM, and Random Forest**
* Implement **Word2Vec or FastText embeddings**
* Compare TF-IDF with modern embeddings
* Apply **LSTM/GRU-based text classification**
* Experiment with **Transformer-based models**
* Improve performance through advanced NLP preprocessing

## 👨‍💻 Author

**Ahsan Tanveer**

BS Artificial Intelligence | AI/ML Engineer

GitHub: [@Rj-Ahsan](https://github.com/Rj-Ahsan)

---

⭐ If you find this project useful, consider giving the repository a star!
