# Text Intelligence and Computing Systems (TICS) Projects

A collection of projects demonstrating text processing, natural language processing, web scraping, and statistical data analysis.

## Repository Structure

```
tics-projects/
├── nlp-sentiment-analysis/     # Natural Language Processing
│   └── sentiment_analysis_movie_reviews.ipynb
│
├── web-scraping/                # Web Data Collection
│   └── web_scraping_demo.ipynb
│
├── data-analysis/               # Statistical Analysis
│   ├── univariate_analysis.ipynb
│   └── multivariate_analysis.ipynb
│
└── datasets/                    # Sample datasets
    ├── cnn_war_deepseek_news.csv
    ├── table_data.csv
    ├── student_insomnia.csv
    └── student_performance.csv
```

## Projects Overview

### 1. NLP Sentiment Analysis

**Objective**: Classify movie reviews as positive or negative using natural language processing

**Techniques**:
- Text preprocessing and cleaning
- Tokenization and lemmatization
- Stopword removal
- TF-IDF vectorization
- Machine learning classification

**Dataset**: NLTK Movie Reviews corpus (2000 reviews)

**Workflow**:
1. Load movie reviews from NLTK corpus
2. Text preprocessing (cleaning, tokenization, lemmatization)
3. Feature extraction (TF-IDF)
4. Model training (classification algorithms)
5. Sentiment prediction

**Applications**:
- Customer review analysis
- Social media monitoring
- Product feedback analysis
- Opinion mining

---

### 2. Web Scraping

**Objective**: Extract structured data from websites using BeautifulSoup

**Techniques**:
- HTML parsing
- CSS selector navigation
- Data extraction and structuring
- Automated web data collection

**Tools**:
- BeautifulSoup4 - HTML parsing
- requests - HTTP requests
- pandas - Data structuring

**Use Cases**:
- News aggregation
- Price monitoring
- Data collection for analysis
- Competitive intelligence

**Datasets Created**:
- cnn_war_deepseek_news.csv - News headlines and links
- table_data.csv - Structured table data

---

### 3. Statistical Data Analysis

**Univariate Analysis**:
- Single variable exploration
- Distribution analysis
- Descriptive statistics
- Visualization techniques

**Multivariate Analysis**:
- Multiple variable relationships
- Correlation analysis
- Pattern identification
- Interactive visualizations

**Datasets**:
- Student performance data
- Student insomnia and educational outcomes
- Sleep quality metrics

**Statistical Methods**:
- Measures of central tendency
- Variance and standard deviation
- Correlation coefficients
- Distribution plots
- Scatter plots and heatmaps

## Technologies Used

**NLP and Text Processing**:
- NLTK - Natural Language Toolkit
- scikit-learn - TF-IDF, classifiers
- re - Regular expressions
- WordNetLemmatizer - Text normalization

**Web Scraping**:
- BeautifulSoup4 - HTML parsing
- requests - HTTP library
- pandas - Data manipulation

**Data Analysis**:
- pandas - Data processing
- matplotlib - Plotting
- seaborn - Statistical visualizations
- numpy - Numerical computing

## Installation

```bash
# Core dependencies
pip install pandas numpy matplotlib seaborn

# NLP dependencies
pip install nltk scikit-learn

# Web scraping dependencies
pip install beautifulsoup4 requests

# Download NLTK data
python -m nltk.downloader movie_reviews punkt stopwords wordnet
```

## Quick Start

### Sentiment Analysis

```bash
cd nlp-sentiment-analysis/
jupyter notebook sentiment_analysis_movie_reviews.ipynb
```

### Web Scraping

```bash
cd web-scraping/
jupyter notebook web_scraping_demo.ipynb
```

### Data Analysis

```bash
cd data-analysis/
jupyter notebook univariate_analysis.ipynb
jupyter notebook multivariate_analysis.ipynb
```

## Project Details

### NLP Sentiment Analysis Pipeline

**Text Preprocessing**:
```python
# Convert to lowercase
text = text.lower()

# Remove special characters
text = re.sub(r'[^a-zA-Z\s]', '', text)

# Tokenize
tokens = word_tokenize(text)

# Remove stopwords
tokens = [word for word in tokens if word not in stopwords]

# Lemmatize
tokens = [lemmatizer.lemmatize(word) for word in tokens]
```

**Feature Extraction**:
- TF-IDF (Term Frequency-Inverse Document Frequency)
- Converts text to numerical features
- Weighs words by importance

**Classification**:
- Train-test split
- Model training (Naive Bayes, Logistic Regression, etc.)
- Performance evaluation
- Accuracy, precision, recall metrics

---

### Web Scraping Workflow

**Basic Scraping Pattern**:
```python
import requests
from bs4 import BeautifulSoup

# Fetch webpage
response = requests.get(url)
soup = BeautifulSoup(response.content, 'html.parser')

# Extract data
data = soup.find_all('tag', class_='classname')

# Structure into DataFrame
df = pd.DataFrame(data)
```

**Ethical Considerations**:
- Respect robots.txt
- Rate limiting
- User agent headers
- Terms of service compliance

---

### Statistical Analysis Methods

**Univariate Analysis**:
- Mean, median, mode
- Standard deviation, variance
- Quartiles and percentiles
- Histograms, box plots
- Distribution shape

**Multivariate Analysis**:
- Correlation matrices
- Scatter plots
- Heatmaps
- Pair plots
- Multiple variable relationships

## Datasets Description

### cnn_war_deepseek_news.csv
- News headlines and URLs
- War-related news aggregation
- Web scraping output example

### table_data.csv
- Sample structured data
- Web scraping demonstration
- Company contact information

### student_insomnia.csv
- 1000+ student records
- Sleep patterns and academic performance
- Educational outcome correlations

### student_performance.csv
- Academic performance metrics
- Multiple performance indicators
- Statistical analysis ready

## Key Learnings

**NLP**:
- Text preprocessing is critical for accuracy
- Feature engineering improves model performance
- Different algorithms suit different text tasks
- Evaluation metrics beyond accuracy matter

**Web Scraping**:
- HTML structure understanding is essential
- Robust error handling prevents failures
- Data cleaning post-scraping is important
- Respect website policies and limits

**Statistical Analysis**:
- Visualization reveals patterns
- Multiple perspectives enhance understanding
- Correlation does not imply causation
- Data quality affects analysis quality

## Use Cases

**Sentiment Analysis**:
- Brand monitoring
- Customer feedback analysis
- Market research
- Social media analytics

**Web Scraping**:
- Data journalism
- Market intelligence
- Research data collection
- Price comparison

**Statistical Analysis**:
- Educational research
- Performance evaluation
- Pattern discovery
- Hypothesis testing

## Best Practices Demonstrated

1. Clean, documented code
2. Reproducible workflows
3. Proper data preprocessing
4. Visualization for insights
5. Error handling
6. Modular organization

## Future Enhancements

**NLP**:
- Deep learning models (LSTM, BERT)
- Multi-class sentiment (positive, neutral, negative)
- Aspect-based sentiment analysis
- Real-time sentiment tracking

**Web Scraping**:
- Selenium for dynamic content
- API integration
- Scheduled scraping jobs
- Data validation pipelines

**Analysis**:
- Interactive dashboards
- Advanced statistical tests
- Time series analysis
- Predictive modeling

## References

- NLTK Documentation: https://www.nltk.org/
- BeautifulSoup Documentation: https://www.crummy.com/software/BeautifulSoup/
- Pandas Documentation: https://pandas.pydata.org/
- Scikit-learn: https://scikit-learn.org/

## Ethical Considerations

**Web Scraping**:
- Always check robots.txt
- Respect rate limits
- Don't overload servers
- Follow terms of service

**NLP**:
- Be aware of bias in training data
- Consider privacy implications
- Transparent about limitations
- Responsible deployment

## License

This project is available for educational purposes.

## Author

TICS Portfolio Collection

---

Last updated: 2024
