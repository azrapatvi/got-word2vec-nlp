# 🐉 Game of Thrones — Word2Vec NLP

> Word embeddings trained on the full *A Song of Ice and Fire* book corpus, with 3D PCA visualisation of the semantic vector space.

---

## 📖 Overview

This project applies **Word2Vec** (via Gensim) to the text of all five *Game of Thrones / A Song of Ice and Fire* novels. It demonstrates how contextual word embeddings capture semantic relationships between characters, places, and concepts directly from raw narrative text — with no hand-crafted labels.

---

## ✨ Features

- **Full corpus ingestion** — reads and tokenises all 5 book text files from a `data/` folder
- **Text preprocessing** — sentence tokenisation (NLTK), stopword removal, and `simple_preprocess` for lowercasing, punctuation stripping, and tokenisation
- **Word2Vec training** — 150-dimensional embeddings, window size 10, `min_count=2`, 5 epochs
- **Semantic similarity queries** — `model.wv.most_similar()` to find nearest neighbours (e.g. *daenerys → stormborn, unburnt, targaryen*)
- **Word vector inspection** — retrieve and inspect 150-d vectors for any word in the vocabulary (17 310 unique words)
- **Dimensionality reduction** — PCA to compress 150 features down to 3 principal components
- **Interactive 3D visualisation** — Plotly `scatter_3d` plot colour-coded by word label

---

## 🗂️ Project Structure

```
got-word2vec-nlp/
│
├── data/
│   ├── 001ssb.txt          # Book 1 text
│   ├── 002ssb.txt          # Book 2 text
│   ├── 003ssb.txt          # Book 3 text
│   ├── 004ssb.txt          # Book 4 text
│   └── 005ssb.txt          # Book 5 text
│
├── game_of_thrones_word2vec.ipynb   # Main notebook
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install gensim nltk scikit-learn plotly pandas numpy
```

You will also need the NLTK punkt tokeniser and stopwords:

```python
import nltk
nltk.download('punkt')
nltk.download('stopwords')
```

### Running the Notebook

1. Clone the repository and place the five book `.txt` files inside a `data/` folder.
2. Open `game_of_thrones_word2vec.ipynb` in Jupyter.
3. Run all cells top to bottom.

---

## 🔑 Key Results

| Query word | Top similar words |
|---|---|
| `daenerys` | stormborn, unburnt, targaryen, viserys, westeros, dorne |
| `jon` | 150-d vector extracted; clustered near stark/night-watch vocabulary |

The Word2Vec model learned **17 310** unique word vectors from **145 020** tokenised sentences and **~4.4 million** training words.

---

## 🛠️ Model Configuration

| Parameter | Value |
|---|---|
| `vector_size` | 150 |
| `window` | 10 |
| `min_count` | 2 |
| `epochs` | 5 (default) |
| Vocabulary size | 17 310 words |

---

## 📊 Visualisation

After training, 150-dimensional word vectors are reduced to 3 components using **PCA** and plotted interactively with **Plotly**. Each point represents a word; colours identify individual words for the top-100 most frequent tokens.

---

## 📚 Libraries Used

- [Gensim](https://radimrehurek.com/gensim/) — Word2Vec implementation
- [NLTK](https://www.nltk.org/) — Sentence tokenisation & stopwords
- [scikit-learn](https://scikit-learn.org/) — PCA
- [Plotly Express](https://plotly.com/python/plotly-express/) — 3D interactive scatter plot
- [NumPy](https://numpy.org/) / [Pandas](https://pandas.pydata.org/) — Data handling

---

## 📝 Notes

- The book text files are **not included** in this repository due to copyright. You will need to source them independently and place them in the `data/` folder.
- The word `page` appears frequently in the vocabulary as an artefact of how the source text files were formatted (page-break markers).

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first.

---

## ⚖️ License

This project is for educational and research purposes only.  
*A Song of Ice and Fire* is the intellectual property of George R.R. Martin.
