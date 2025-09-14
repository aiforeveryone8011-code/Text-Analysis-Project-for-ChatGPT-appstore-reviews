# Play Store Reviews – Sentiment Analysis & Topic Modeling

This project analyzes Google Play Store app reviews using **NLP techniques**, **Sentiment Analysis**, and **Topic Modeling (NMF)**.  
It demonstrates a full workflow starting from raw text preprocessing to visualization with charts and word clouds.

---

## 📌 Features
- **Data Cleaning & Preprocessing**
  - Handles missing values
  - Converts text to lowercase
  - Removes special characters
  - Removes stopwords
  - Tokenizes words

- **Sentiment Analysis**
  - Uses **TextBlob** to calculate sentiment polarity
  - Categorizes reviews into **Positive, Negative, Neutral**
  - Saves results into an Excel file

- **Topic Modeling**
  - Uses **TF-IDF vectorization**
  - Applies **Non-Negative Matrix Factorization (NMF)** for topic extraction
  - Displays top 10 words per topic
  - Assigns dominant topic to each review

- **Visualizations**
  - **Pie chart** for sentiment distribution
  - **Bar charts** of top words per topic
  - **Word clouds** for all topics

---

## 🛠️ Tech Stack
- **Python**
- **Pandas** – Data handling  
- **NLTK** – Tokenization, Stopword removal  
- **TextBlob** – Sentiment analysis  
- **Scikit-learn** – TF-IDF & NMF topic modeling  
- **Matplotlib / Seaborn** – Visualization  
- **WordCloud** – Word cloud generation  

---

## 📂 Project Workflow
1. **Load Data**
   - Reads Excel file (`Play_Store.xlsx`)
2. **Preprocess Text**
   - Lowercasing, cleaning, removing stopwords
3. **Sentiment Analysis**
   - Adds sentiment score and sentiment category
   - Saves results into `sentiment_analysis_results.xlsx`
4. **Topic Modeling (NMF)**
   - Extracts topics and top 10 words
   - Assigns topics to each review
5. **Visualization**
   - Pie chart of sentiment categories
   - Bar charts for top words in each topic
   - Word clouds for all topics
