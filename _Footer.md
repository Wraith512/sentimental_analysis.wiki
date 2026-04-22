## Twitter Sentiment Analysis using Tweepy

Team Members

Name           |   App-id | GitHub Link

Samar Rai      | 2404486  | https://github.com/Wraith512

Atharva Phale  | 2406890  | https://github.com/Luvkick-2498

## Project Domain
Artificial Intelligence / Machine Learning / Natural Language Processing

## Short Description
This project is a real-time sentiment analysis system that fetches live tweets using the Twitter API (Tweepy) and classifies them as positive or negative using a machine learning model. The system uses TF-IDF vectorization and a LinearSVC classifier trained on the Sentiment140 dataset containing 1.6 million tweets. Results are displayed on an interactive web dashboard showing sentiment distribution and individual tweet analysis.

## Problem Statement
Social media platforms like Twitter generate millions of opinions every day on topics ranging from products and brands to politics and social issues. Manually analyzing this massive volume of text data is impossible. There is a need for an automated system that can fetch real-time tweets on any topic and instantly classify public sentiment, enabling individuals and organizations to make data-driven decisions based on social media opinion.

## Objectives

1. To build a machine learning model capable of classifying tweet sentiment as positive or negative
2. To integrate the Twitter API for real-time tweet fetching based on user-entered keywords
3. To preprocess and vectorize raw tweet text using TF-IDF
4. To develop a full-stack web application that presents sentiment results visually
5. To evaluate model performance using standard classification metrics

## Key Features

1. Real-time tweet fetching by keyword or hashtag
2. ML-powered sentiment classification (positive / negative)
3. Interactive sentiment distribution chart (Chart.js)
4. Individual tweet sentiment display with confidence scores
5. Fast predictions using pre-trained model loaded via joblib
6. Clean and responsive web interface