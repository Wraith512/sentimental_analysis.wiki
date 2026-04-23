#  Twitter Sentiment Analysis using Tweepy
 
---
 
## Team Members
 
| Name | Roll No | GitHub |
|------|---------|--------|
| [Samar Rai] | [2404886] | [@Wraith512](https://github.com/Wraith512) |
| [Atharva Phale] | [2406890] | [@Luvkick-2498](https://github.com/Luvkick-2498) |
 
---
 
## Project Domain
**Artificial Intelligence / Machine Learning / Natural Language Processing**
 
---
 
## Short Description
This project is a real-time sentiment analysis system that fetches live tweets using the Twitter API (Tweepy) and classifies them as positive or negative using a machine learning model. The system uses TF-IDF vectorization and a LinearSVC classifier trained on the Sentiment140 dataset containing 1.6 million tweets. Results are displayed on an interactive web dashboard showing sentiment distribution and individual tweet analysis.
 
---
 
## Problem Statement
Social media platforms like Twitter generate millions of opinions every day on topics ranging from products and brands to politics and social issues. Manually analyzing this massive volume of text data is impossible. There is a need for an automated system that can fetch real-time tweets on any topic and instantly classify public sentiment, enabling individuals and organizations to make data-driven decisions based on social media opinion.
 
---
 
## Objectives
- To build a machine learning model capable of classifying tweet sentiment as positive or negative
- To integrate the Twitter API for real-time tweet fetching based on user-entered keywords
- To preprocess and vectorize raw tweet text using TF-IDF
- To develop a full-stack web application that presents sentiment results visually
- To evaluate model performance using standard classification metrics
---
 
## Key Features
-  Real-time tweet fetching by keyword or hashtag
-  ML-powered sentiment classification (positive / negative)
-  Interactive sentiment distribution chart (Chart.js)
-  Individual tweet sentiment display with confidence scores
-  Fast predictions using pre-trained model loaded via joblib
-  Clean and responsive web interface