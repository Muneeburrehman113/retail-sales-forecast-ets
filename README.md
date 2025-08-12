# Sentiment Analysis Model

This repository contains a sentiment analysis model trained on labeled text data using TF-IDF vectorization and Logistic Regression.

## Project Overview
The model classifies text reviews into positive, negative, or neutral sentiments.

## Files
- **sentiment_model.pkl**: Trained sentiment classification model.
- **vectorizer.pkl**: TF-IDF vectorizer used for preprocessing text.
- **README.md**: Project description and usage instructions.

## Requirements
- Python 3.x
- scikit-learn
- joblib

## Usage
```python
import joblib

# Load model and vectorizer
model = joblib.load('sentiment_model.pkl')
vectorizer = joblib.load('vectorizer.pkl')

# Example prediction
text = ["The product quality is excellent!"]
X = vectorizer.transform(text)
prediction = model.predict(X)
print(prediction)
```

## License
This project is for educational purposes.
