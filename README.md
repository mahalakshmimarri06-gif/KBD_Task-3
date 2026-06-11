# KBD_Task-3

Sentiment Analysis Engine
Overview
Developed a supervised machine learning pipeline to classify movie reviews as Positive or Negative. This project utilized NLP techniques to transform raw, unstructured text into actionable insights.

Technical Implementation
Data Preprocessing: Cleaned a dataset of 50,000 IMDB movie reviews by removing HTML tags, punctuation, and stopwords, and performing lemmatization using the NLTK library.

Feature Engineering: Utilized TfidfVectorizer (with max_features=5000) to convert text into numerical vectors, identifying key linguistic patterns.

Model Training: Implemented a MultinomialNB (Naive Bayes) classifier, which is highly efficient for text-based word frequency data.

Evaluation: Achieved an 83% accuracy score, demonstrating strong model performance on balanced datasets.

Critical Analysis & Model Limitations
Contextual Nuance: While the model performed well on general reviews, it was stress-tested against sarcastic and complex linguistic structures to understand its limitations.

Error Analysis: The model may struggle with negation (e.g., "not good") and domain-specific vocabulary due to its reliance on individual word frequencies rather than phrase-level context.

Optimization: This project highlighted the trade-off between the efficiency of statistical models and the advanced contextual understanding provided by Transformer-based architectures.
