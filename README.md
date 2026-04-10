
This project focuses on building a **large-scale multiclass movie dataset** using the TMDB API 
and applying **Natural Language Processing (NLP)** techniques to preprocess movie descriptions for genre classification.

The dataset contains:

* Movie Name
* Movie Description (Overview)
* Movie Genres

The goal is to create a **clean, ML-ready dataset** for tasks like **genre classification, recommendation systems, and text analytics**.

---

## Features

* Fetches **9000+ movies** using TMDB API
* Maps **genre IDs to genre names**
* Builds structured **Pandas DataFrame**
* Applies **advanced text preprocessing**
* Implements **fast spell correction using SymSpell**
* Scalable pipeline suitable for large datasets

---

## Dataset Structure

| Column Name       | Description        |
| ----------------- | ------------------ |
| name              | Movie title        |
| description       | Raw movie overview |
| genre             | List of genres     |
| clean_description | Preprocessed text  |

---

## Tech Stack

* Python 
* Pandas
* NLTK
* Regex
* Emoji
* SymSpell (for spell correction)
* TMDB API

---

## Data Collection

Data is collected using TMDB API endpoints:

* Top Rated Movies API
* Genre List API

Pagination is used to fetch **9000+ movie records**.

---

## Text Preprocessing Pipeline

The following preprocessing steps are applied:

1. Lowercasing
2. Removing URLs
3. Removing HTML tags
4. Removing emojis
5. Removing punctuation
6. Tokenization
7. Stopword removal
8. Stemming
9. Spell correction (SymSpell)

---

## Why SymSpell Instead of TextBlob?

Initially, spell correction was implemented using TextBlob, but it caused **extreme performance issues**:

| Method                    | Performance         |
| ------------------------- | ------------------- |
| TextBlob (word-level)     | Very slow (hours) |
| TextBlob (sentence-level) | Still slow       |
| SymSpell                  | Fast & efficient  |

### Advantages of SymSpell:

* Much faster (dictionary-based lookup)
* Scalable for large datasets
* Industry-level performance
* Suitable for real-time applications

---

## Performance

| Task                      | Time         |
| ------------------------- | ------------ |
| Data Collection           | ~2–5 minutes |
| Preprocessing (9000 rows) | ~2–5 minutes |
| Total Pipeline            | ~10 minutes  |


## Conclusion

This project demonstrates a complete **end-to-end NLP pipeline**, from **data collection using APIs** to **large-scale text preprocessing**, 
optimized for performance using **SymSpell**.

