# IMDB Movie Reviews Sentiment Analysis (NLP & Machine Learning)

An end-to-end Natural Language Processing (NLP) project that classifies IMDb movie reviews as either **Positive** or **Negative** using Python, NLTK, and Machine Learning.

##  Project Overview
This project processes a dataset of 50,000 movie reviews, performs text cleaning and exploratory data analysis (EDA) using WordClouds, converts text into numerical features using **TF-IDF**, and trains a **Logistic Regression** classifier to predict sentiment with high accuracy.

##  Tech Stack & Libraries
* **Python**
* **Pandas & NumPy** (Data Manipulation)
* **Matplotlib & WordCloud** (Data Visualization)
* **NLTK** (Natural Language Processing & Stop Words Removal)
* **Scikit-Learn** (Machine Learning, TF-IDF Vectorizer, Logistic Regression, Evaluation Metrics)

##  Project Workflow
1. **Data Inspection:** Loaded and checked the dataset shape (50,000 rows) and handled missing values.
2. **Text Preprocessing:** 
   * Removed HTML tags using Regular Expressions (`re`).
   * Converted all text to lowercase.
   * Removed punctuation, special characters, and numbers.
3. **Exploratory Data Analysis (EDA):**
   * Generated general WordClouds to inspect frequent terms.
   * Downloaded NLTK English stop words and filtered out common noise words.
   * Created separate, color-coded **Positive (Green)** and **Negative (Red)** WordClouds to highlight emotional keywords.
4. **Model Training & Evaluation:**
   * Converted text into numerical vectors using **TF-IDF Vectorizer** (`max_features=5000`).
   * Split data into 80% training and 20% testing sets.
   * Trained a **Logistic Regression** model achieving an accuracy of **~88.76%**.
5. **Prediction:** Tested the trained model on custom movie reviews with successful real-time predictions.

##  Results & Visualizations
* **Model Accuracy:** 88.76%
* **WordClouds:** Clear visual separation of recurring terms in positive vs. negative reviews.

---
*Created with passion by Esraa Ayman*