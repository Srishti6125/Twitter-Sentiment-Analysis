# 🐦 Twitter Sentiment Analysis with LSTM  

## 📌 Problem Statement  

Twitter produces millions of short, noisy texts daily. These tweets reflect opinions about products, events, and public figures.  
Automatically classifying these opinions helps businesses, researchers, and policymakers make better decisions.  

We aim to classify tweets into three sentiments:  
- 😊 Positive  
- 😐 Neutral  
- 😡 Negative  

---

## 📊 Project Overview  

1. **Dataset**  
   - Twitter dataset with `clean_text` and `category` labels.  
   - Labels encoded as: -1 = Negative, 0 = Neutral, 1 = Positive.  

2. **Preprocessing**  
   - Removed URLs, mentions, hashtags, and special characters.  
   - Converted text to lowercase.  
   - Tokenized & padded sequences to feed into the LSTM model.  

3. **Model**  
   - Embedding Layer → word vector representation.  
   - LSTM Layer → captures sequential patterns.  
   - Dense Softmax Layer → outputs 3 sentiment categories.  
   - Used class weights to handle imbalance.  
   - Early stopping to avoid overfitting.  

4. **Evaluation**  
   - Metrics: Accuracy, Precision, Recall, F1-score.  
   - Visualized performance using confusion matrix.  

---

## 🛠️ Tech Stack  

| Category              | Tools / Libraries Used |
|-----------------------|-------------------------|
| **Language**          | Python 3.x |
| **Deep Learning**     | TensorFlow / Keras |
| **ML Utilities**      | Scikit-learn |
| **Data Handling**     | Pandas, NumPy |
| **Preprocessing**     | Regex, Keras Tokenizer & Pad Sequences |
| **Visualization**     | Matplotlib, Seaborn |
| **Dev Environment**   | Jupyter Notebook / Google Colab |
| **Version Control**   | Git & GitHub | 

---

## 🔮 Future Work
- Implement BiLSTM / Attention Mechanisms.
- Use pre-trained embeddings like GloVe, FastText, or BERT.
- Increase dataset size, especially neutral tweets, to reduce class imbalance.
- Experiment with hyperparameter tuning for improved accuracy.
- Deploy as an interactive Streamlit app or FastAPI service.

---
