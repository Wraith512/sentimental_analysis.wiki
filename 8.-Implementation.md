## Project Setup Steps
 
### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/twitter-sentiment-analysis.git
cd twitter-sentiment-analysis
```
 
### 2. Install Dependencies
```bash
pip install -r requirements.txt
```
 
**requirements.txt:**
```
flask
flask-cors
tweepy
joblib
scikit-learn
pandas
numpy
matplotlib
seaborn
```
 
### 3. Download the Dataset
- Go to [Kaggle Sentiment140](https://www.kaggle.com/datasets/kazanova/sentiment140)
- Download `training.1600000.processed.noemoticon.csv`
- Place it in a `data/` folder in the project root
### 4. Train the Model
```bash
python pkl.py
```
This will generate:
- `sentiment_analysis_model.pkl`
- `tfidf_vectorizer.pkl`
### 5. Add Twitter API Credentials
Create a `.env` file in the root directory:
```
TWITTER_BEARER_TOKEN=your_bearer_token_here
TWITTER_API_KEY=your_api_key_here
TWITTER_API_SECRET=your_api_secret_here
TWITTER_ACCESS_TOKEN=your_access_token_here
TWITTER_ACCESS_SECRET=your_access_secret_here
```
 
### 6. Run the Flask App
```bash
python app.py
```
Open your browser and go to: `http://localhost:5000`
 
---
 
## Code Structure
 
```
twitter-sentiment-analysis/
│
├── app.py                          # Flask backend & REST API
├── pkl.py                          # Model training script
├── sentiment_analysis_model.pkl    # Trained LinearSVC model
├── tfidf_vectorizer.pkl            # Fitted TF-IDF vectorizer
│
├── templates/
│   └── index.html                  # Frontend web dashboard
│
├── data/
│   └── training.1600000.processed.noemoticon.csv
│
├── screenshots/                    # App screenshots for README
├── requirements.txt                # Python dependencies
├── .env                            # API credentials (not committed)
├── .gitignore                      # Ignores .env and .pkl files
└── README.md                       # Project documentation
```
 
---
 
## Key Code Snippets
 
### Text Cleaning Function
```python
def clean_text(text):
    text = text.lower()
    text = re.sub(r"http\S+", "", text)       # remove URLs
    text = re.sub(r"@\w+", "", text)           # remove @mentions
    text = re.sub(r"[^a-zA-Z\s]", "", text)   # keep only letters
    text = re.sub(r"\s+", " ", text).strip()  # clean whitespace
    return text
```
This function ensures tweet text is normalized the same way during both training and real-time prediction.
 
### Sentiment Prediction Function
```python
def analyze_sentiment(text):
    cleaned_text = clean_text(text)
    text_vector = vectorizer.transform([cleaned_text])
    prediction = model.predict(text_vector)[0]
    confidence = max(model.predict_proba(text_vector)[0])
    return {
        "sentiment": prediction,
        "confidence": round(confidence * 100, 2)
    }
```
 
### Twitter API Tweet Fetching
```python
tweets = client.search_recent_tweets(
    query=f"{query} -is:retweet -is:reply lang:en",
    max_results=count,
    tweet_fields=["created_at", "author_id", "public_metrics"],
    user_fields=["username", "name"],
    expansions=["author_id"]
)
```
 
### Model Training (LinearSVC)
```python
base_svm = LinearSVC(C=0.5, max_iter=2000, dual=True, loss='squared_hinge')
model = CalibratedClassifierCV(base_svm, cv=3)
model.fit(X_train_tfidf, y_train)
```
 
---
 
## Integration Details
- The Flask backend and HTML frontend communicate via **HTTP POST requests** using the browser's built-in **Fetch API**
- The frontend sends JSON `{ "query": "keyword", "count": 50 }` to `/search_tweets`
- Flask returns JSON with a `tweets` array and a `summary` object
- Chart.js on the frontend reads the summary to render the sentiment pie/bar chart
- Individual tweet cards are dynamically generated from the `tweets` array using JavaScript DOM manipulation

Repository Link: 