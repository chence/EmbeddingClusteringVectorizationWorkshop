# 📘 Embedding, Clustering, and Vectorization Workshop

## Team
- Group 1
- Team Members:
    - Ce Chen, 9007166
    - Zhuoran Zhang, 9048508

## GitHub Link
https://github.com/chence/EmbeddingClusteringVectorizationWorkshop.git

## 📌 Overview

This notebook explores how machines understand text using vector representations.  
It compares two embedding methods (**Word2Vec** and **GloVe**) and applies them to a small question-answer system.

It also includes clustering and visualization to analyze how text data is grouped.

---

## 🎯 Objectives

- Convert text into vectors (embeddings)
- Compare Word2Vec and GloVe
- Perform semantic search using cosine similarity
- Evaluate results using query testing
- Apply clustering (KMeans)
- Visualize embeddings using PCA

---

## 📂 Data

A small knowledge base is created manually, including:

- Bus schedules  
- Library information  
- Study rooms  
- Parking rules  

---

## ⚙️ Methods

### 🔹 Preprocessing
- Clean and tokenize text

### 🔹 Word2Vec
- Train embeddings on local data

### 🔹 GloVe
- Use pre-trained embeddings (`glove.6B.50d`)

### 🔹 Semantic Search
- Convert queries into vectors  
- Use cosine similarity to find best match  

### 🔹 Evaluation
- Compare predicted vs expected answers  
- Record similarity scores  

### 🔹 Clustering
- Use KMeans to group similar responses  

### 🔹 Visualization
- Use PCA to reduce vectors to 2D  
- Plot embeddings  

---

## 📊 Results

- GloVe performs better than Word2Vec  
- Word2Vec makes more errors due to small data  
- GloVe has higher similarity scores  
- Some confusion happens when meanings are close  

---

## 🧠 Conclusion

- Both methods can represent text meaning  
- Word2Vec is simple but limited with small data  
- GloVe has stronger general knowledge  
- PCA helps visualize high-dimensional embeddings  

---

## 🚀 Key Takeaway

This notebook demonstrates how embeddings, similarity, clustering, and visualization work together to process and understand text.