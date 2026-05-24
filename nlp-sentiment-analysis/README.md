# NLP Sentiment Analysis

Movie review sentiment classification using natural language processing and machine learning.

## Project Overview

**Objective**: Build a sentiment classifier to determine if movie reviews are positive or negative

**Dataset**: NLTK Movie Reviews Corpus
- 2000 movie reviews
- 1000 positive reviews
- 1000 negative reviews
- Pre-labeled for supervised learning

## Notebook: sentiment_analysis_movie_reviews.ipynb

### Workflow

**1. Data Loading**
- Load movie reviews from NLTK corpus
- Separate positive and negative reviews
- Create labeled dataset (text, sentiment)
- Convert to pandas DataFrame

**2. Text Preprocessing**

**Cleaning Steps**:
```python
# Lowercase conversion
text = text.lower()

# Remove special characters and numbers
text = re.sub(r'[^a-zA-Z\s]', '', text)

# Tokenization
tokens = word_tokenize(text)

# Remove stopwords
stop_words = set(stopwords.words('english'))
tokens = [word for word in tokens if word not in stop_words]

# Lemmatization
lemmatizer = WordNetLemmatizer()
tokens = [lemmatizer.lemmatize(word) for word in tokens]

# Join back to text
cleaned_text = ' '.join(tokens)
```

**Why Each Step Matters**:
- Lowercase: Treats "Good" and "good" as same word
- Remove special chars: Focuses on meaningful text
- Tokenization: Breaks text into individual words
- Stopword removal: Removes "the", "is", "and" etc.
- Lemmatization: Converts "running" to "run"

**3. Feature Extraction**

**TF-IDF Vectorization**:
```python
from sklearn.feature_extraction.text import TfidfVectorizer

vectorizer = TfidfVectorizer(max_features=5000)
X = vectorizer.fit_transform(cleaned_texts)
```

**What is TF-IDF**:
- TF (Term Frequency): How often a word appears in a document
- IDF (Inverse Document Frequency): How rare a word is across documents
- Gives higher weight to important, distinctive words
- Converts text to numerical features for ML

**4. Train-Test Split**
```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)
```

**5. Model Training**

**Algorithms Used**:

**Naive Bayes** (Often best for text):
```python
from sklearn.naive_bayes import MultinomialNB

model = MultinomialNB()
model.fit(X_train, y_train)
```

**Logistic Regression**:
```python
from sklearn.linear_model import LogisticRegression

model = LogisticRegression(max_iter=1000)
model.fit(X_train, y_train)
```

**Random Forest**:
```python
from sklearn.ensemble import RandomForestClassifier

model = RandomForestClassifier(n_estimators=100)
model.fit(X_train, y_train)
```

**6. Evaluation**

**Metrics**:
```python
from sklearn.metrics import accuracy_score, classification_report

# Predictions
y_pred = model.predict(X_test)

# Accuracy
accuracy = accuracy_score(y_test, y_pred)

# Detailed metrics
print(classification_report(y_test, y_pred))
```

**Understanding Metrics**:
- Accuracy: Overall correctness
- Precision: Of predicted positives, how many are correct
- Recall: Of actual positives, how many did we find
- F1-Score: Harmonic mean of precision and recall

## Technical Details

### Text Preprocessing Pipeline

```python
import re
from nltk.corpus import stopwords
from nltk.tokenize import word_tokenize
from nltk.stem import WordNetLemmatizer

def preprocess_text(text):
    # Lowercase
    text = text.lower()
    
    # Remove special characters
    text = re.sub(r'[^a-zA-Z\s]', '', text)
    
    # Tokenize
    tokens = word_tokenize(text)
    
    # Remove stopwords
    stop_words = set(stopwords.words('english'))
    tokens = [word for word in tokens if word not in stop_words]
    
    # Lemmatize
    lemmatizer = WordNetLemmatizer()
    tokens = [lemmatizer.lemmatize(word) for word in tokens]
    
    return ' '.join(tokens)
```

### Model Comparison

| Algorithm | Pros | Cons | Text Performance |
|-----------|------|------|------------------|
| Naive Bayes | Fast, simple, works well for text | Independence assumption | Excellent |
| Logistic Regression | Interpretable, probabilistic | Linear decision boundary | Very good |
| Random Forest | Handles non-linearity | Slower, black box | Good |

## Expected Performance

Typical accuracy on movie reviews:
- Naive Bayes: 80-85%
- Logistic Regression: 82-87%
- Random Forest: 78-83%

## Installation

```bash
# Install dependencies
pip install nltk scikit-learn pandas

# Download NLTK data
python -c "import nltk; nltk.download('movie_reviews')"
python -c "import nltk; nltk.download('punkt')"
python -c "import nltk; nltk.download('stopwords')"
python -c "import nltk; nltk.download('wordnet')"
```

## Usage

### Training a Model

```python
# Load and preprocess data
# ... (see notebook)

# Train
from sklearn.naive_bayes import MultinomialNB
model = MultinomialNB()
model.fit(X_train, y_train)

# Evaluate
accuracy = model.score(X_test, y_test)
print(f"Accuracy: {accuracy:.2%}")
```

### Predicting New Reviews

```python
# New review
new_review = "This movie was absolutely fantastic! Great acting."

# Preprocess
cleaned = preprocess_text(new_review)

# Vectorize
X_new = vectorizer.transform([cleaned])

# Predict
prediction = model.predict(X_new)[0]
probability = model.predict_proba(X_new)[0]

print(f"Sentiment: {prediction}")
print(f"Confidence: {max(probability):.2%}")
```

## Applications

**Product Reviews**:
- Amazon, Yelp review analysis
- Customer satisfaction tracking
- Product improvement insights

**Social Media**:
- Brand sentiment monitoring
- Crisis detection
- Campaign effectiveness

**Customer Service**:
- Ticket priority classification
- Satisfaction prediction
- Automated routing

**Market Research**:
- Opinion mining
- Trend identification
- Competitive analysis

## Key Concepts

### Bag of Words
- Treats text as collection of words
- Ignores order and grammar
- Counts word occurrences
- Simple but effective

### TF-IDF
- Better than raw counts
- Weighs by importance
- Reduces impact of common words
- Highlights distinctive terms

### Lemmatization vs Stemming
- Lemmatization: "running" → "run" (proper word)
- Stemming: "running" → "runn" (may not be word)
- Lemmatization preferred for accuracy

## Limitations

- Sarcasm detection difficult
- Context loss from bag-of-words
- Domain-specific language challenges
- Emoji and slang handling
- Multilingual support needed

## Improvements

**Advanced Techniques**:
- N-grams (bigrams, trigrams)
- Word embeddings (Word2Vec, GloVe)
- Deep learning (LSTM, BERT)
- Aspect-based sentiment
- Fine-grained sentiment (1-5 stars)

**Feature Engineering**:
- Part-of-speech tags
- Named entity recognition
- Negation handling
- Sentiment lexicons

## Resources

- NLTK Book: https://www.nltk.org/book/
- Scikit-learn Text Tutorial: https://scikit-learn.org/stable/tutorial/text_analytics/
- Sentiment Analysis Guide: https://monkeylearn.com/sentiment-analysis/

## Dependencies

```
nltk>=3.6
scikit-learn>=1.0
pandas>=1.3
numpy>=1.21
```

---

This project demonstrates fundamental NLP techniques for text classification.
