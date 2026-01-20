Twitter Sentiment Analysis Chatbot Project Report
1. Problem Statement
Social media platforms like Twitter generate a massive volume of textual data every day. Understanding public opinion and sentiment from this data is valuable for businesses, governments, and researchers. However, manually analyzing thousands of tweets is impractical.
The objective of this project is to build an NLP-based sentiment analysis system that can automatically classify tweets into sentiment categories (Positive, Negative, Neutral, and Irrelevant) and deploy it as a simple chatbot that predicts sentiment for user-entered text.

2. Dataset Description
Dataset Source:
Twitter Sentiment Analysis Dataset 
link: https://www.kaggle.com/datasets/jp797498e/twitter-entity-sentiment-analysis
Dataset Size:
Approximately 74,000+ tweets after cleaning
Features (Columns):
tweet_id – Unique identifier for each tweet
entity – Topic or brand associated with the tweet
sentiment – Actual sentiment label (Positive, Negative, Neutral, Irrelevant)
text – Raw tweet text
Preprocessing Performed:
Removed missing values
Converted text to lowercase
Removed URLs, mentions, hashtags, special characters
Combined entity and cleaned tweet text for better context
Encoded sentiment labels using Label Encoding

3. Methods Used
3.1 Text Preprocessing
Regular expressions for text cleaning
Stop-word removal
N-grams (unigrams and bigrams)
3.2 Feature Extraction
TF-IDF Vectorization
oMaximum features: 10,000
oN-gram range: (1, 2)
3.3 Machine Learning Model
Logistic Regression
omax_iter = 2000
oclass_weight = 'balanced' to handle class imbalance
3.4 Model Evaluation Metrics
Accuracy Score
Precision, Recall, F1-score (Classification Report)
Confusion Matrix
3.5 Deployment
Model, vectorizer, and label encoder saved using joblib
Deployed using Streamlit as a sentiment-detection chatbot

4. Results & Insights
Model Accuracy: ~74%
The model performed well in identifying Positive and Negative sentiments.
Neutral and Irrelevant classes were moderately challenging due to overlapping language patterns.
Key Insights:
Including the entity column improved sentiment prediction accuracy.
TF-IDF with bigrams captured meaningful word relationships.
Class imbalance handling improved minority class performance.

5. Limitations
Logistic Regression may not capture deep contextual meaning.
Sarcasm and irony are difficult to detect.
Model performance depends heavily on dataset quality.
Real-time slang or new terms may reduce accuracy.

6. Future Improvements
Use advanced deep learning models like LSTM, GRU, or BERT
Improve sarcasm and context detection
Deploy on cloud platforms (AWS / Heroku)
Add multilingual sentiment support
Integrate real-time Twitter API for live sentiment analysis

7. Conclusion
This project successfully demonstrates the use of Natural Language Processing and Machine Learning to analyze Twitter sentiments and deploy a functional chatbot. The system efficiently predicts sentiment for user input and provides a foundation for more advanced sentiment analysis applications.


