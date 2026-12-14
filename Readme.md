# Enterprise Document Q&A Assistant (RAG)

A multi-document Retrieval-Augmented Generation (RAG) system that allows users to ask natural-language questions across PDF and Excel documents.

## Overview

This project combines semantic search, keyword-based retrieval, and Large Language Models to generate evidence-grounded answers from uploaded documents.

## Architecture

Document Upload → Text Extraction → Text Reconstruction → Chunking → Embeddings → FAISS + BM25 → Reciprocal Rank Fusion → Gemini → Cited Answer

## Key Features

- Multi-document ingestion supporting PDF and Excel files.
- Text extraction and reconstruction.
- Recursive text chunking with overlap.
- Semantic retrieval using Sentence Transformers and FAISS.
- Keyword retrieval using BM25.
- Hybrid retrieval using Reciprocal Rank Fusion (RRF).
- Context-grounded answer generation using Google Gemini.
- Source citations with document, sheet/page, and chunk references.
- Insufficient-evidence fallback for unsupported questions.

## Technology Stack

Python · LangChain · Pandas · Sentence Transformers · FAISS · BM25 · Google Gemini API

## How to Run

1. Open the notebook in Google Colab.
2. Install the required dependencies.
3. Add your `GEMINI_API_KEY` to Colab Secrets.
4. Upload PDF and Excel documents.
5. Execute the notebook cells sequentially.
6. Ask questions about the uploaded documents.

## Security

- Never commit API keys or credentials.
- Do not upload confidential documents or personal records.
- Use synthetic or authorized sample documents for public demonstrations.

## Project Status

Working prototype demonstrating multi-format document ingestion, hybrid retrieval, and grounded answer generation.

## Future Improvements

- FastAPI backend and web interface.
- Document-level access control.
- Retrieval evaluation and relevance thresholds.
- Production deployment and monitoring.
