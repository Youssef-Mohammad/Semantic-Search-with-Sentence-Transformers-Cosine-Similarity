# Semantic Search with Sentence Transformers & Cosine Similarity

A Python project that turns text into dense vector embeddings using **Sentence Transformers**, measures semantic closeness with **cosine similarity**, and builds a **semantic search** workflow over a collection of documents or notes.

## Overview

Unlike keyword search—which relies on exact word matches—semantic search represents meaning in a continuous vector space so queries can retrieve relevant items even when phrasing or vocabulary differs:

1. **Text Embeddings (`sentence-transformers`):** Encodes passages, documents, and search queries into fixed-length numerical vectors capturing semantic meaning.
2. **Cosine Similarity:** Measures the angle between query and document embeddings (commonly `1.0` for identical direction, `0.0` for orthogonal/unrelated, and negative values for opposite meaning depending on model/normalization).
3. **Semantic Search:** Ranks candidate texts by similarity score against a user query and returns the top-$k$ most relevant matches.

## Project Structure

```text
.
├── .env.example          # Optional environment variables / model config
├── requirements.txt      # Python dependencies
├── embeddings_search.py  # Embedding generation, cosine similarity, and semantic search
└── README.md
