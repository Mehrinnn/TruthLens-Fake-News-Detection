# TruthLens-Fake-News-Detection
ML-based fake news classification using NLP, TF-IDF and machine learning algorithms.


TruthLens is a machine learning project that classifies news articles as potentially **Fake** or **Real** using Natural Language Processing (NLP) and TF-IDF feature extraction.

## Project Overview

The project explores how machine learning algorithms can identify patterns in labelled news articles and classify unseen text.

## Dataset

- **Dataset:** WELFake
- **Original size:** 72,134 articles
- **Articles after preprocessing:** 63,121
- **Features:** News title, article text and label
- **Target labels:** 0 – Fake, 1 – Real

## Technologies Used

- Python
- Pandas and NumPy
- Scikit-learn
- Matplotlib and Seaborn
- TF-IDF Vectorization
- Google Colab

## Machine Learning Models

Three classification algorithms were implemented and compared:

1. Multinomial Naive Bayes
2. Logistic Regression
3. Linear Support Vector Machine (SVM)

## Model Performance

| Model | Accuracy |
|---|---:|
| Naive Bayes | 88.19% |
| Logistic Regression | 95.28% |
| Linear SVM | **96.40%** |

Linear SVM achieved the highest accuracy in our experiment.

## Methodology

1. Dataset loading and exploration
2. Data cleaning and preprocessing
3. Combining news headlines and article text
4. Train-test splitting (80:20)
5. TF-IDF feature extraction
6. Training and comparing classification models
7. Evaluation using accuracy, precision, recall, F1-score and confusion matrix

## Limitations

TruthLens is a text-based classification system. It learns patterns from its training dataset and does not independently verify factual claims or news sources. Its predictions should not be treated as definitive fact-checks.

## Future Improvements

- Develop an interactive web application.
- Explore additional machine learning models.
- Improve generalization to newer news articles.
- Integrate reliable external fact-checking sources.

## Disclaimer

This project is developed for educational and research purposes as part of an exploration of machine learning and NLP.

## Author

Developed as an ML project for the ACM club at Amrita Vishwa Vidyapeetham.
