
## Model Performance

| Metric | Negative | Positive | Overall |
|--------|----------|----------|---------|
| Precision | 80% | 79% | 80% |
| Recall | 78% | 81% | 80% |
| F1-Score | 79% | 80% | 80% |
| **Accuracy** |  |  | **80%** |

 
---
 
## Screenshots of Output
 
### Home Page / Search Interface
<img width="800" height="400" alt="Screenshot 2026-04-23 021124" src="https://github.com/user-attachments/assets/dba9194f-027b-489c-b781-c4a779aad775" />
 


 
---
 
## Observations
- The model performs consistently well on clearly positive or negative tweets
- Tweets with sarcasm or mixed sentiment are occasionally misclassified
- Short tweets with very few words sometimes produce lower confidence scores
- Topics with strong public opinion (e.g. product launches, political events) show clear sentiment distribution
- The TF-IDF bigram features significantly improved accuracy compared to unigrams alone
---
 

# 10. Challenges & Limitations
 
---
 
## Problems Faced During Development
 
**1. Twitter API Pricing**
The Twitter API v2 moved to a paid model, making free access unavailable. The Basic tier at $100/month was required to fetch live tweets for testing and demonstration purposes.
 
**2. Training Time on Large Dataset**
Training LinearSVC with CalibratedClassifierCV on 1.6 million tweets using 3-fold cross-validation is computationally intensive and takes significant time on standard hardware.
 
**3. Model File Naming Mismatch**
The model was saved as `sentiment_analysis_model.pkl` in pkl.py but loaded as `sentiment_model.pkl` in app.py, causing runtime errors that required debugging.
 
**4. TF-IDF Vocabulary Mismatch**
Using a different vectorizer instance during prediction (instead of the saved one) would cause dimension mismatches. Ensuring the same fitted vectorizer is used for both training and inference was critical.
 
**5. Tweepy API v2 Response Structure**
The Twitter API v2 response structure with expansions and includes is more complex than v1.1. Correctly extracting usernames from the `includes` dictionary required careful handling.
 
---
 
## Limitations of the System
 
- **Binary Classification Only** — The model only classifies positive or negative. Neutral, sarcastic, or mixed-sentiment tweets are not handled separately.
- **English Only** — The system only processes English-language tweets due to training data limitations.
- **Twitter API Rate Limits** — The Basic tier limits the number of tweets that can be fetched per month, restricting large-scale analysis.
- **No Historical Analysis** — The system only searches tweets from the last 7 days as per API restrictions.
- **Sarcasm Detection** — The model cannot detect sarcasm, which is common on Twitter and leads to misclassification.
- **Static Model** — The model does not update or retrain automatically as language evolves on social media.
# 11. Future Scope
 
---
 
## Possible Improvements & Extensions
 
**1. Multi-Class Sentiment Detection**
Extend the current binary classification (positive/negative) to support multiple emotion categories such as neutral, angry, fearful, and surprised for more detailed and granular sentiment insights.
 
**2. Deep Learning Integration**
Replace the LinearSVC model with advanced transformer-based models such as BERT or RoBERTa, which understand contextual meaning and would significantly improve prediction accuracy, especially for sarcasm and ambiguous tweets.
 
**3. Real-Time Tweet Streaming**
Implement Tweepy's live streaming API to continuously monitor and analyze tweets as they are posted, with dynamically updating charts on the dashboard without requiring the user to manually search.
 
**4. Sentiment Trend Analysis Over Time**
Track how public sentiment around a keyword shifts over days or weeks and visualize it as a time-series graph to identify patterns, events, and triggers that influence public opinion.
 
**5. Geographical Sentiment Mapping**
Integrate location data from tweets to display sentiment distribution on an interactive world map, revealing regional differences in public opinion on any given topic.
 
---
 
## Research Opportunities
- Exploring **aspect-based sentiment analysis** to identify which specific features of a product are viewed positively or negatively
- Investigating **cross-lingual sentiment analysis** using multilingual models like mBERT or XLM-RoBERTa
- Studying **sentiment drift over time** to understand how public opinion evolves around long-running events or topics
# 12. Conclusion
 
---
 
## Summary of Work
This project successfully demonstrates the end-to-end development of a real-time Twitter sentiment analysis system. Starting from raw data — the Sentiment140 dataset of 1.6 million tweets — the system applies text preprocessing, TF-IDF feature extraction, and LinearSVC classification to build a machine learning model capable of accurately predicting tweet sentiment. The trained model is deployed through a Flask REST API that integrates with the Twitter API v2 via Tweepy to fetch live tweets based on any user-entered keyword. Results are presented on an interactive web dashboard with sentiment distribution charts and individual tweet-level analysis.
 
---
 
## Key Learnings
- How to preprocess and clean large-scale social media text data for machine learning
- The importance of using the same fitted vectorizer for both training and inference to avoid dimension mismatch errors
- How to use joblib to efficiently save and load trained models and vectorizers for deployment
- How to integrate the Twitter API v2 using Tweepy, including handling expansions for user data
- How to build a full-stack web application connecting a Python ML backend to a JavaScript frontend
- The practical challenges of working with real-world APIs, including rate limits and pricing constraints
- How CalibratedClassifierCV enables probability estimation on top of LinearSVC for confidence scores
---
 
## Final Outcome
The project delivers a fully functional sentiment analysis web application that bridges the gap between machine learning research and real-world deployment. It demonstrates that sophisticated NLP models can be integrated into accessible web applications to extract meaningful insights from social media data, with practical applications in brand monitoring, market research, and public opinion tracking.
# 13. References
 
---
 
## Research Papers
1. Go, A., Bhayani, R., & Huang, L. (2009). *Twitter Sentiment Classification using Distant Supervision.* Stanford University. [Link](https://cs.stanford.edu/people/alecmgo/papers/TwitterDistantSupervision09.pdf)
2. Hutto, C.J., & Gilbert, E. (2014). *VADER: A Parsimonious Rule-Based Model for Sentiment Analysis of Social Media Text.* Georgia Institute of Technology.
3. Liu, B. (2012). *Sentiment Analysis and Opinion Mining.* Morgan & Claypool Publishers.
4. Ramos, J. (2003). *Using TF-IDF to Determine Word Relevance in Document Queries.* Rutgers University.
5. Pang, B., & Lee, L. (2008). *Opinion Mining and Sentiment Analysis.* Foundations and Trends in Information Retrieval.
---

### Demo
## Home Page 
<img width="800" height="400" alt="Screenshot 2026-04-23 021124" src="https://github.com/user-attachments/assets/1a5da390-ce44-4c98-99ed-596ce335e85b" />

## Working
### Live Twitter Search Results
<img width="800" height="400" alt="Screenshot 2026-04-23 022115" src="https://github.com/user-attachments/assets/34cc9981-a3f8-4cd6-b747-3e5203da99a5" />


The system fetched 99 tweets for **#trump** in real time, classifying 
34 as Positive (34.3%) and 65 as Negative (65.7%) with individual 
tweet-level sentiment scores and confidence percentages displayed below.

