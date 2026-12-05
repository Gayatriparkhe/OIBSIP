# Task 4: Multi-Class Sentiment Analysis Using NLP & Machine Learning

**Internship Track:** Data Analytics — Level 1 (OIBSIP)  
**Folder:** `DataAnalytics-L1-SentimentAnalysis`

---

## Project Objective
Build and benchmark multi-class NLP sentiment classifiers (**Positive**, **Negative**, **Neutral**) on the **Twitter US Airline Sentiment** dataset (`14,640` raw tweets / `14,427` deduplicated tweets) using NLTK text preprocessing, TF-IDF vectorisation, WordCloud visualisations, and qualitative error analysis.

---

## Tech Stack
- **Python 3.13**
- **NLTK** — tokenisation (`punkt`), stopword removal, WordNet lemmatisation
- **scikit-learn** — `TfidfVectorizer` (unigrams + bigrams), `train_test_split` (80/20 stratified), `MultinomialNB`, `LogisticRegression`, `LinearSVC`, classification metrics
- **WordCloud**, **Matplotlib**, **Seaborn** — sentiment distribution, class WordClouds, confusion matrices, and model comparison plots
- **Jupyter Notebook** — complete NLP pipeline and error analysis

---

## Model Performance Summary (80/20 Split — 2,880 Test Tweets)
| Model | Accuracy | Precision (Weighted) | Recall (Weighted) | F1-Score (Weighted) | F1-Score (Macro) |
|---|---|---|---|---|---|
| **Logistic Regression** | **78.23%** | **0.7717** | **0.7823** | **0.7720** | **0.7071** |
| **Linear SVM (`LinearSVC`)** | 77.47% | 0.7660 | 0.7747 | 0.7683 | 0.7040 |
| **Multinomial Naive Bayes** | 75.00% | 0.7553 | 0.7500 | 0.7159 | 0.6219 |

---

## Project Structure
```text
DataAnalytics-L1-SentimentAnalysis/
├── Sentiment_Analysis_NLP.ipynb     # Executed Jupyter Notebook with full outputs & charts
├── README.md                        # Project documentation
├── requirements.txt                 # Python dependencies
├── data/
│   └── Tweets.csv                   # Twitter US Airline Sentiment dataset
└── outputs/
    ├── 01_sentiment_distribution.png   # Overall & per-airline sentiment bar charts
    ├── 02_wordclouds_by_sentiment.png  # WordClouds for Positive, Neutral & Negative tweets
    ├── 03_confusion_matrices.png       # Confusion matrices for all 3 models
    └── 04_model_comparison.png         # Metric comparison bar chart
```

---

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook Sentiment_Analysis_NLP.ipynb
```
