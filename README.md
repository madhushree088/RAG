# 🎓 Student Examination Search System

## 📌 Project Overview

The **Student Examination Search System** is a Python-based information retrieval project designed to help students find relevant examination-related information using natural language queries.

The project explores different search techniques, including Semantic Search, Keyword Search (BM25), and Hybrid Search, to retrieve relevant information from examination datasets.

It uses vector embeddings and keyword matching to improve the relevance of search results.

## 🎯 Objectives

- Retrieve relevant examination information from student datasets.
- Understand the difference between semantic and keyword-based search.
- Combine multiple retrieval techniques using Hybrid Search.
- Explore vector databases and text embeddings.
- Experiment with Multi-Query Retrieval.

## 🛠️ Technologies Used

- **Python** – Programming language
- **LangChain** – Document processing and retrieval
- **ChromaDB** – Vector database
- **BM25** – Keyword-based retrieval
- **Ollama** – Local embedding and language models
- **Nomic Embed Text** – Text embedding model
- **Pandas** – Dataset handling
- **Google Colab** – Development environment

## 🔍 Search Techniques

### 1. Semantic Search
Uses text embeddings to identify relevant documents based on the meaning and context of a query.

### 2. Keyword Search (BM25)
Uses keyword matching and ranking to retrieve documents containing relevant terms.

### 3. Hybrid Search
Combines Semantic Search and BM25 results using **Reciprocal Rank Fusion (RRF)** to improve document ranking.

### 4. Multi-Query Retrieval
Explores generating multiple variations of a user query using an LLM to retrieve relevant documents from a vector database.

## ⚙️ How It Works

1. Upload an examination dataset in CSV format.
2. Load and process the dataset using Pandas.
3. Convert dataset records into LangChain documents.
4. Generate text embeddings using Ollama.
5. Store document embeddings in ChromaDB.
6. Create semantic and BM25 retrievers.
7. Enter a student examination-related query.
8. Retrieve and display relevant search results with rankings.

## 📂 Dataset Format

The CSV dataset can contain the following columns:

| Column | Description |
|---|---|
| id | Unique document ID |
| title | Examination topic |
| category | Information category |
| content | Examination-related information |

Example categories:
- Internal Assessment
- Attendance
- Assignments
- Semester Examination
- Revaluation
- Practical Examination

## 🚀 How to Run

1. Open the notebook using Google Colab.
2. Install the required Python libraries.
3. Install and start Ollama.
4. Download the required embedding model:

   `ollama pull nomic-embed-text`

5. Upload your examination CSV dataset.
6. Run the notebook cells.
7. Enter your examination-related query.
8. View the retrieved results.

## 📓 Google Colab Notebook

[Open Student Examination Search Notebook](https://colab.research.google.com/github/madhushree088/RAG/blob/main/Student_exam_search.ipynb)

## 💡 Key Learnings

- Understanding Semantic Search and Keyword Search.
- Working with vector databases and embeddings.
- Implementing BM25 retrieval.
- Understanding Hybrid Search and Reciprocal Rank Fusion.
- Exploring Multi-Query Retrieval using LangChain.
- Processing datasets and retrieving relevant information.

## 🔮 Future Improvements

- Integrate an LLM to generate answers from retrieved documents.
- Build an interactive student search interface.
- Improve retrieval accuracy and ranking.
- Expand the dataset with more academic information.

---

**Developed as a hands-on project to explore Retrieval-Augmented Generation (RAG) and information retrieval techniques.**
