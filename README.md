# Product Review Sentiment Analysis

This project analyzes product reviews to classify their sentiment as positive, neutral, or negative using machine learning techniques. The workflow includes data preprocessing, visualization, feature extraction, and model training/evaluation.

## Features
- Data cleaning and balancing
- Word cloud visualization for sentiment classes
- Text preprocessing (tokenization, lemmatization, stopword removal)
- Feature extraction using TF-IDF
- Sentiment classification using Logistic Regression and SVM
- Performance evaluation (accuracy, classification report, confusion matrix)

## Files
- `1429_1.csv`: Raw product review dataset
- `Products_sentiment.ipynb`: Main Jupyter notebook with all code and analysis
- `README.md`: Project overview and instructions

## Setup Instructions
1. Install required Python packages:
   ```bash
   pip install pandas scikit-learn wordcloud seaborn matplotlib nltk
   ```
2. Download NLTK data in the notebook:
   ```python
   import nltk
   nltk.download('punkt')
   nltk.download('wordnet')
   nltk.download('stopwords')
   ```
3. Open `Products_sentiment.ipynb` and run all cells sequentially.

## Usage
- The notebook guides you through each step: loading data, preprocessing, visualization, feature extraction, and model training/testing.
- Results include accuracy scores, classification reports, and confusion matrices for both Logistic Regression and SVM models.

## Project Structure
- Data loading and cleaning
- Sentiment labeling and balancing
- Visualization (word clouds)
- Text preprocessing
- Feature extraction (TF-IDF)
- Model training and evaluation

## License
This project is for educational purposes.
