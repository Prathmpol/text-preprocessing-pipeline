# Text Preprocessing Pipeline

## Overview
This project demonstrates an end-to-end Natural Language Processing (NLP) text preprocessing pipeline using Wikipedia articles from four different categories.

The pipeline transforms raw text into clean, structured, and machine-readable data using various NLP techniques.

## Categories
- Artificial Intelligence
- Climate Change
- Space Exploration
- World History

**Dataset:** 60 Wikipedia articles (15 articles per category).

## Technologies Used
- Python
- Pandas
- Requests
- BeautifulSoup
- Regular Expressions
- NLTK
- Scikit-learn
- TF-IDF Vectorization

## Workflow

1. **Data Collection:** Scraped 60 Wikipedia articles using Requests and BeautifulSoup.
2. **Text Cleaning:** Removed HTML tags, citation markers, special characters, and extra spaces; converted text to lowercase.
3. **Tokenization:** Split text into individual words using NLTK.
4. **Stopword Removal:** Removed common English stopwords.
5. **Stemming:** Applied Porter Stemmer.
6. **Lemmatization:** Applied WordNet Lemmatizer.
7. **TF-IDF Vectorization:** Converted text into numerical features and identified the top 15 important words per category.

## Output Files

| File | Description |
|---|---|
| `raw_dataset.csv` | Original scraped articles |
| `cleaned_dataset.csv` | Cleaned text and category labels |
| `final_dataset.csv` | Preprocessed text, labels, and word statistics |

## Key Learning Outcomes
- Web scraping and text extraction
- Text cleaning and normalization
- NLP preprocessing techniques
- Stemming vs. lemmatization
- TF-IDF feature extraction
- Training and testing data separation

## Author
Prathmesh Pol

GitHub: [Prathmpol](https://github.com/Prathmpol)
