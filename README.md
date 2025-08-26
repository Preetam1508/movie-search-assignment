# 🎯 Movie Search Engine

This project implements a **semantic search engine** for movies using the `all-MiniLM-L6-v2` model from **SentenceTransformers**. Instead of keyword matching, it understands the meaning of your query and finds the most relevant movie plots.

---

## 🌟 Features
- Semantic search with transformer embeddings  
- Cosine similarity scoring for accurate ranking  
- Easy-to-use Python API and command-line interface  
- Expandable dataset support  

---

## 📂 Repository Structure
```
movie-search-assignment/
│
├── movie_search.py             # Search logic implementation
├── movies.csv                  # Demo dataset with movie titles + plots
├── requirements.txt            # Dependencies list
├── tests/test_movie_search.py  # Unit tests
├── README.md                   # Documentation
└── venv/                       # Virtual environment
```

---

## 🛠️ Installation Guide

### Prerequisites
- Python >= 3.9  
- pip  

### Steps
```bash
# go to project directory
cd movie-search-assignment

# create virtual environment
python3 -m venv venv
source venv/bin/activate    # macOS/Linux
venv\Scripts\activate     # Windows

# install dependencies
pip install -r requirements.txt
```

---

## 🚀 How to Use

### Python API
```python
from movie_search import search_movies

results = search_movies("spy thriller in Paris", top_n=3)
print(results)
```

### CLI
```bash
python movie_search.py
```
This runs a demo query and prints the results.

---

## 📖 Function Usage

**`search_movies(query, top_n=5)`**  

- **query**: natural language description  
- **top_n**: number of results (default 5)  

**Returns:** DataFrame with columns:  
- `title`  
- `plot`  
- `similarity`  

---

## ✅ Testing
Run all tests:
```bash
python -m unittest tests/test_movie_search.py -v
```

Verifies:  
- Correct DataFrame output  
- Result count  
- Scores in 0–1 range  
- Relevance  

---

## 📊 Example Output
```
Search: 'spy thriller in Paris'

              title                                               plot  similarity
0         Spy Movie  A spy navigates intrigue in Paris to stop a t...    0.769684
1  Romance in Paris  A couple falls in love in Paris under romant...    0.388030
2      Action Flick  A high-octane chase through New York with exp...    0.256777
```

---

## ⚙️ Behind the Scenes
1. Load movie dataset  
2. Generate embeddings for plots  
3. Convert query into embedding  
4. Calculate cosine similarity  
5. Sort and return results  

---

## 📦 Dependencies
- sentence-transformers  
- pandas  
- scikit-learn  
- numpy  

---

## 🎬 Dataset
Sample dataset contains:  
- Spy Movie – Thriller set in Paris  
- Romance in Paris – Love story in Paris  
- Action Flick – Explosive chase in New York  

Easily extend by editing `movies.csv`.

---

## ⚡ Performance
- Lightweight model with fast inference  
- Balanced speed and accuracy  
- Runs smoothly on local machines  

---

## 🤝 Contributions
Feel free to:  
- Add more movies  
- Try alternative transformer models  
- Explore new similarity measures  

---

## 📜 License
Created as part of an **AI Systems Development assignment**, intended for **educational purposes only**.
