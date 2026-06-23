This project builds an end-to-end NLP pipeline that:

Scrapes news articles from URLs
Cleans and processes text data
Engineers interpretable linguistic features
Transforms text into TF-IDF vectors
Identifies optimal cluster count
Groups similar articles with KMeans
Extracts keywords for each topic cluster
Outputs structured reports and datasets

Python
Data Processing: pandas, numpy
Web Scraping: newspaper3k, requests, beautifulsoup4, lxml
Machine Learning: scikit-learn
Text Processing: re, string


1.  Article Scraping
Primary method: newspaper3k
Fallback: BeautifulSoup
Filters low-content articles (<200 characters)

2. Text Cleaning
Lowercasing
Removes:
URLs
punctuation
numbers
stopwords
Token filtering (length > 2)

3. TF-IDF Vectorization
Converts text into numerical feature vectors
Includes:

unigrams + bigrams
max 5000 features
frequency filtering (min_df=2, max_df=0.9)

4. Optimal Cluster Selection
Uses Silhouette Score
Automatically finds best number of clusters k

5. KMeans Clustering
Groups articles by similarity
Outputs:
cluster labels
distance to cluster centroid

6.  Keyword Extraction
Extracts top TF-IDF terms per cluster
Uses NumPy sorting (argsort)

7. Similarity Analysis
Computes cosine similarity matrix
Enables:
nearest article recommendations


