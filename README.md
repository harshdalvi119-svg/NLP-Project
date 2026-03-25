# 🧠 NLP Emotion Detection Project

## 📌 Project Overview

This project focuses on **Emotion Detection from Text** using Natural Language Processing (NLP) techniques and Machine Learning models.
The system analyzes text input and predicts the underlying emotion such as happiness, sadness, anger, etc.

---

## 🚀 Features

* Text preprocessing (cleaning & normalization)
* Removal of:

  * Punctuation
  * Numbers
  * URLs
  * Emojis
  * Stopwords
* Feature extraction using:

  * Bag of Words (BoW)
  * TF-IDF
* Machine Learning models:

  * Naive Bayes
  * Logistic Regression
* Model training and evaluation

---

## 🛠️ Technologies Used

* Python 🐍
* Pandas
* NumPy
* NLTK
* Scikit-learn

---

## 📂 Dataset

* The dataset contains text and corresponding emotion labels
* Example format:

| Text                  | Emotion |
| --------------------- | ------- |
| I am very happy today | joy     |
| I feel so sad         | sadness |

---

## ⚙️ Workflow

1. Load dataset
2. Data cleaning and preprocessing
3. Text normalization (lowercase, remove noise)
4. Feature extraction (BoW, TF-IDF)
5. Train-test split
6. Model training
7. Evaluation and prediction

---

## 📊 Models Used

* **Naive Bayes** (for TF-IDF features)
* **Logistic Regression** (for classification)

---

## ▶️ How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/harshdalvi119-svg/NLP-Project.git
   ```

2. Install required libraries:

   ```bash
   pip install pandas numpy nltk scikit-learn
   ```

3. Run the Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

---

## 📈 Output

* Predicts emotion from given text input
* Example:

  ```
  Input: "I am feeling very excited"
  Output: joy
  ```

---

## 🔥 Future Improvements

* Use Deep Learning (LSTM / BERT)
* Deploy using Streamlit
* Improve accuracy with larger dataset

---

## 👨‍💻 Author

**Harshad Balu Dalvi**

---

## ⭐ If you like this project

Give it a ⭐ on GitHub!
