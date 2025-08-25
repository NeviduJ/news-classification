# News Classification Project

## Overview
This repository contains a comprehensive set of Natural Language Processing (NLP) tasks focused on news article classification. It includes dataset analysis, tokenization, feature extraction, model training, and contextual embeddings. All steps and results are documented in the notebook `Solution_Group8.ipynb`.

## Datasets
- **WikiText-2:** Located in the `wikitext-2` folder. Contains English Wikipedia articles for language modeling and tokenization experiments.
- **Reuters:** Located in the `reuters` folder. Contains news articles and category files for text classification tasks.

## Task 1: Dataset Analysis & Tokenization
- **Dataset:** WikiText-2
- **Analysis:** Explores article count, word count, unique tokens, and article length distribution.
- **Tokenization Schemes:**
  - Whitespace Tokenization
  - Stemming
  - Lemmatization
  - Regex Tokenization
  - Byte Pair Encoding (BPE)
  - WordPiece Tokenization
- **Comparison:** Evaluates effectiveness, vocabulary reduction, and semantic preservation for each scheme.

## Task 2: News Classification Dataset & Preprocessing
- **Dataset:** Reuters
- **Analysis:** Examines category distribution, word counts, and data splits.
- **Preprocessing:**
  - HTML tag removal
  - Punctuation removal
  - Lowercasing
  - Stopword removal
  - Stemming & Lemmatization
- **Feature Extraction:**
  - TF-IDF Vectorization
  - Count Vectorization
  - Word2Vec
  - Doc2Vec
- **Dataset Shapes:** Summarizes feature matrix dimensions for each extraction method.

## Task 3: Classification Algorithms & Results
- **Algorithms Used:**
  - Logistic Regression
  - XGBoost
  - Easy Ensemble
- **Evaluation:**
  - Accuracy and classification reports for each algorithm-feature combination
  - Comparison of TF-IDF, Count Vectorization, Word2Vec, and Doc2Vec
- **Findings:**
  - TF-IDF and Count Vectorization with Logistic Regression/XGBoost yield highest accuracy
  - Word2Vec and Doc2Vec perform less effectively for this task

## Task 4: Contextual Embeddings
- **Embedding Model:** DistilBERT (contextual transformer-based embeddings)
- **Process:**
  - Texts embedded using DistilBERT
  - Embeddings used for downstream classification
- **Effect:**
  - Contextual embeddings improve semantic representation
  - Deep learning models trained on these embeddings

## Additional Files
- `Written_Reflection_Group_8.pdf`: Contains a written reflection on the project and results.

## How to Use
1. Open `Solution_Group8.ipynb` in VS Code or Jupyter.
2. Ensure the `wikitext-2` and `reuters` dataset folders are present in the workspace.
3. Follow the notebook cells for step-by-step solutions and explanations for each task.
4. Refer to the PDF for a summary and reflection.

## Authors
- Nevidu Jayatilleke
- Naween Fernando
- Amalsha Ranawaka

---
*Last updated: August 25, 2025*
