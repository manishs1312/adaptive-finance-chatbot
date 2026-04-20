# Adaptive Finance Information Chatbot

## Overview
This project implements an **AI-based adaptive finance information system** that allows users to ask financial questions and receive relevant responses. The system uses **retrieval-based AI (FAISS + embeddings)** combined with a **language model (FLAN-T5)** to generate answers.

The chatbot adapts its behavior based on user interactions, improving relevance and user experience over time.

---

## Features

- Natural language question answering
- Semantic search using embeddings (MiniLM)
- Fast retrieval using FAISS
- Adaptive behavior based on user interaction
- Fraud detection and safety response
- Source-based responses for transparency
- Simple Gradio chat interface

---

## System Architecture

User → Gradio Interface → Embedding Model → FAISS Retriever → Adaptive Layer → Language Model → Response + Sources

---

## Adaptive Behavior

The system adapts in two ways:

### 1. Topic-Based Adaptation
- Tracks user interaction history
- Identifies frequently requested topics
- Prioritizes those topics in future responses

### 2. Fraud Detection Adaptation
- Detects keywords such as fraud, stolen, unauthorized
- Overrides normal response
- Provides safety-focused guidance

---

## Technologies Used

- Python
- FAISS (vector similarity search)
- SentenceTransformers (MiniLM embeddings)
- Hugging Face Transformers (FLAN-T5)
- Gradio (UI)

---

## Installation

Install required packages:

```bash
pip install faiss-cpu sentence-transformers transformers accelerate sentencepiece gradio pandas