GenAI RAG Chatbot – Recipe Assistant
🚀 Project Overview

This project is a Generative AI-powered chatbot built using a Retrieval-Augmented Generation (RAG) architecture.
It answers user queries related to recipes by retrieving relevant information from a dataset and generating context-aware responses using an LLM.

Problem Statement

Traditional chatbots provide generic responses and lack domain-specific knowledge.

👉 This project solves that by:

Retrieving relevant recipe data
Generating accurate, context-based answers.

recipes.txt → Chunking → Embeddings → FAISS Vector DB
                         ↓
User Query → Embedding → Similarity Search (Top-K)
                         ↓
Retrieved Context + Query → Gemini LLM → Final Answer.
