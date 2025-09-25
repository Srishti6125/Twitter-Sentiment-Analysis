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

**Programming Language**  
- Python 3.x  

**Machine Learning / Deep Learning Frameworks**  
- TensorFlow / Keras → LSTM model, embeddings, training  
- Scikit-learn → train-test split, metrics, class weights  

**Data Handling & Processing**  
- Pandas → dataset loading & manipulation  
- NumPy → numerical operations  
- Regex (re) → text cleaning & preprocessing  

**Visualization**  
- Matplotlib → plotting performance metrics  
- Seaborn → confusion matrix visualization  

**Model Utilities**  
- Tokenizer & Pad Sequences (Keras) → text preprocessing  
- EarlyStopping (Keras) → avoid overfitting  
- to_categorical (Keras) → one-hot encoding labels  

**Environment & Tools**  
- Jupyter Notebook / Google Colab → experimentation  
- Git & GitHub → version control & project hosting  

---

## 🔮 Future Work
- Implement BiLSTM / Attention Mechanisms.
- Use pre-trained embeddings like GloVe, FastText, or BERT.
- Increase dataset size, especially neutral tweets, to reduce class imbalance.
- Experiment with hyperparameter tuning for improved accuracy.
- Deploy as an interactive Streamlit app or FastAPI service.

---
