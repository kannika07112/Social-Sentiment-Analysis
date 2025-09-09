# Social Sentiment Analysis

A machine learning project that performs **sentiment analysis on tweets** (positive, negative, neutral).

---

## 📂 Project Structure
```

├── Social\_sentiment\_analysis.ipynb   # Jupyter notebook with code & analysis
├── Tweets.csv                        # Dataset containing tweets & sentiment labels
├── README.md                         # Project documentation

````

---

## Dataset
- **File:** `Tweets.csv`  
- **Source:** Twitter (pre-collected dataset)  
- **Attributes:**
  - `text` → The tweet content
  - `airline_sentiment` → Sentiment label (positive / negative / neutral)
  - Other metadata fields like airline, tweet_id, etc.

---

##  Features
- Data preprocessing (cleaning tweets, removing stopwords, tokenization).
- Text vectorization using **TF-IDF**.
- Training with **Logistic Regression** (baseline classifier).
- Evaluation with metrics:
  - Accuracy
  - Precision, Recall, F1-score
  - Confusion Matrix & heatmap

---

## Getting Started

### Clone the repo
```bash
git clone https://github.com/yourusername/social-sentiment-analysis.git
cd social-sentiment-analysis
````

###  Install dependencies

Make sure you have Python 3.8+ installed.

```bash
pip install pandas scikit-learn matplotlib seaborn
```

###  Run the notebook

```bash
jupyter notebook Social_sentiment_analysis.ipynb
```

---

##  Results

* Logistic Regression achieves strong baseline performance.
* Visualization of confusion matrix shows model strengths & weaknesses.
* Example prediction:

  * *"I love this airline!" → Positive*
  * *"Worst flight ever." → Negative*

---

##  Future Improvements

* Try advanced models like **LSTM / BERT** for higher accuracy.
* Add more preprocessing (hashtags, emojis, negation handling).
* Build a simple web app with **Flask/Streamlit** for real-time sentiment analysis.

---

## Tech Stack

* **Python 3**
* **scikit-learn**
* **pandas**
* **matplotlib, seaborn**
* **Jupyter Notebook**

---

## Acknowledgments

* Dataset inspired by airline tweet sentiment data.
* Libraries: scikit-learn, pandas, seaborn, matplotlib.

---
