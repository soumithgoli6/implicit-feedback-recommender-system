# ALS vs BPR: Implicit Feedback Recommendation System

This project implements and compares two classic recommendation algorithms — **Alternating Least Squares (ALS)** and **Bayesian Personalized Ranking (BPR)** — on an implicit-feedback setting using the MovieLens dataset.

The goal is to evaluate how a rating-based factorization model (ALS) performs against a ranking-based model (BPR) under **realistic temporal splitting** and **top-K recommendation metrics**.

---

## 📌 Project Motivation

Most recommender system tutorials use random train–test splits and report inflated results.  
In this project, I intentionally use:

- **Implicit feedback** (binary interactions)
- **Temporal split** (last interaction per user as validation)
- **Top-K ranking metrics**

This setup better reflects how recommender systems behave in real-world production environments.

---

## 📊 Dataset

This project uses the MovieLens ratings dataset as the underlying data source.

- **Source: MovieLens** (ratings.csv)

- **Feedback type: Implicit**

- Explicit ratings are converted into a binary interaction signal (interaction = 1)

- Users and items are label-encoded to construct the user–item interaction matrix used by the models

- Due to GitHub’s file size limitations, the raw ratings file (~500MB) is not included in this repository.

Download Instructions

You can download the dataset directly from the official MovieLens website:
**https://grouplens.org/datasets/movielens/**

- After downloading, place the ratings.csv file inside:

data/raw/

The rest of the pipeline (preprocessing, training, and evaluation) will work automatically once the dataset is placed in this location.

--

## 🔄 Data Split Strategy

- Ratings are **sorted by timestamp**
- For each user:
  - The **last interaction** is used for validation
  - All previous interactions are used for training

This avoids future information leakage and enforces a strict chronological evaluation.

---

## 🧠 Models Implemented

### 1️⃣ Alternating Least Squares (ALS)
- Confidence-weighted implicit matrix factorization
- Uses interaction confidence: `1 + α × interaction`
- Strong baseline for sparse implicit datasets

**Hyperparameters**
- Factors: 256
- Regularization: 0.005
- Iterations: 40

---

### 2️⃣ Bayesian Personalized Ranking (BPR)
- Pairwise ranking-based matrix factorization
- Optimizes relative item preferences
- Trained using stochastic negative sampling

**Hyperparameters**
- Factors: 256
- Learning rate: 0.05
- Regularization: 0.002
- Iterations: 300

---

## 📐 Evaluation Metrics

Both models are evaluated using **Top-10 ranking metrics**:

- **Hit@10** — checks if the held-out item appears in the top-10 recommendations
- **NDCG@10** — rewards higher-ranked correct recommendations

Metrics are averaged across users.

---

## 📈 Results

| Model | Hit@10 | NDCG@10 |
|------|-------|--------|
| ALS  | 0.1045 | 0.0516 |
| BPR  | 0.0805 | 0.0397 |

---

## 🔍 Key Observations

- ALS consistently outperformed BPR on both Hit@10 and NDCG@10
- The dataset is **extremely sparse**, which negatively affects BPR
- ALS benefits from **confidence-weighted implicit feedback**
- Temporal splitting makes the task harder but more realistic
- Simpler factorization models can outperform ranking-based methods under certain data regimes

---

## 📊 Visual Comparison

Bar plots are included in the notebook to visually compare ALS and BPR performance across metrics.

---

## 🧪 Additional Experiments

- Hyperparameter sweep on ALS latent dimensions (64, 128, 256)
- Performance improves with higher factor capacity
- Evaluation functions implemented manually for full transparency

---

## 🚀 Future Improvements

- Implement popularity-aware or adaptive negative sampling for BPR
- Try graph-based models such as **LightGCN**
- Incorporate user/item side features
- Evaluate on additional datasets
- Compare with neural recommenders

---

## 📁 Project Structure

- `notebooks/` — Full experiment and evaluation notebook
- `data/` — MovieLens ratings file
- `README.md` — Project overview (this file)

---

## ✅ Final Takeaway

This project demonstrates that **evaluation strategy matters more than model complexity**.  
Under realistic temporal splits and sparse implicit feedback, **ALS remains a strong and reliable baseline**, often outperforming more complex ranking-based approaches like BPR.

---

*Author: Soumith Goli*

