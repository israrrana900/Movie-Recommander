# 🎬 Movie Recommendation System

A hybrid machine learning-based movie recommendation system built using the **MovieLens dataset**. The system combines **Content-Based Filtering** and **Collaborative Filtering (SVD)** into a unified **Hybrid Model** to deliver accurate and personalized movie suggestions.

---

## 👤 Author

| Field   | Details                   |
|---------|---------------------------|
| Name    | Rana Israr                |
| Email   | israrrana900@gmail.com    |

---

## 📌 Project Overview

This project builds a complete movie recommendation pipeline that:

- Loads and preprocesses the **MovieLens** dataset
- Engineers features using **TF-IDF** on genres and tags
- Computes **Cosine Similarity** for content-based recommendations
- Trains an **SVD (Singular Value Decomposition)** collaborative filtering model
- Combines both into a **Weighted Hybrid Model**
- Evaluates performance using **Precision & Recall** across multiple folds
- Visualizes rating distributions and evaluation metrics

---

## 📁 Project Structure

```
Movei Recommander/
├── Movei Recommander.ipynb         # Main Jupyter Notebook (full pipeline)
├── ml-latest-small.zip             # MovieLens dataset (small version)
├── movie_recommender_final_report.pdf  # Full project report with charts
└── README.md                       # This file
```

---

## 🧪 Technologies Used

| Tool / Library     | Purpose                                |
|--------------------|----------------------------------------|
| Python 3.x         | Core programming language              |
| Pandas & NumPy     | Data loading and preprocessing         |
| Scikit-learn       | TF-IDF, Cosine Similarity, evaluation  |
| Scikit-Surprise    | SVD Collaborative Filtering            |
| Matplotlib & Seaborn | Visualizations                       |
| Joblib             | Model saving/loading                   |
| Google Colab       | Recommended execution environment      |

---

## 🚀 How to Run

### Option 1: Google Colab (Recommended)

1. Upload `Movei Recommander.ipynb` to [Google Colab](https://colab.research.google.com/)
2. Upload `ml-latest-small.zip` when prompted (or let the script download it)
3. Run all cells — the notebook handles package installation automatically
4. If you see a package mismatch error, go to **Runtime → Restart Runtime**, then re-run

### Option 2: Local Environment

1. **Clone / download** this folder to your machine

2. **Install dependencies:**
   ```bash
   pip install pandas numpy scikit-learn scikit-surprise matplotlib seaborn joblib
   ```

3. **Extract the dataset:**
   ```bash
   unzip ml-latest-small.zip
   ```

4. **Open the notebook:**
   ```bash
   jupyter notebook "Movei Recommander.ipynb"
   ```

5. **Run all cells** in order

---

## 📊 Results

| Metric        | Result                         |
|---------------|-------------------------------|
| Model         | Hybrid (Content + SVD)        |
| Evaluation    | Precision & Recall (K-Fold)   |
| Best Performer| Hybrid Model                  |

### Sample Recommendations

| Movie              | Predicted Rating |
|--------------------|-----------------|
| Inception          | 4.8             |
| The Dark Knight    | 4.7             |
| Interstellar       | 4.6             |
| The Matrix         | 4.5             |
| The Prestige       | 4.4             |

---

## 📄 Report

A detailed PDF report (`movie_recommender_final_report.pdf`) is included covering:
- Dataset analysis and preprocessing steps
- Methodology and model architecture
- Evaluation results with charts
- Conclusions and future improvements

---

## 🔮 Future Improvements

- Integrate **deep learning** models (Neural Collaborative Filtering)
- Incorporate **real-time user feedback**
- Expand dataset to include more diverse movie sources
- Build a web interface for live recommendations

---

## 📜 License

This project is for educational purposes. The MovieLens dataset is provided by [GroupLens Research](https://grouplens.org/datasets/movielens/).

---

## 📬 Contact

For queries or collaboration: **israrrana900@gmail.com**
