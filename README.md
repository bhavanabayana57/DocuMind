# 🧠 DocuMind

### Your Documents. Your Knowledge. One AI.

**DocuMind** is an intelligent AI-powered PDF question-answering application built using **Retrieval-Augmented Generation (RAG)**. It enables users to upload PDF documents and interact with their content through natural language conversations.

By combining document processing, semantic search, vector-based retrieval, and Large Language Models (LLMs), DocuMind retrieves relevant information from uploaded documents and generates context-aware answers to user queries.

## ✨ Key Features

- **PDF Upload & Processing:** Upload and process PDF documents efficiently.
- **OCR Support:** Extract text from scanned documents and image-based PDFs.
- **Semantic Search:** Understand the meaning and context of user queries using embeddings.
- **Vector Search:** Retrieve relevant document chunks using FAISS.
- **Intelligent Reranking:** Improve retrieval relevance using CrossEncoder.
- **AI-Powered Responses:** Generate contextual answers using the Groq API.
- **Chat History:** Maintain conversations across multiple sessions.
- **Interactive Interface:** User-friendly interface built with Streamlit.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend | Streamlit |
| LLM Integration | Groq API |
| Embeddings | Sentence Transformers |
| Vector Database | FAISS |
| Reranking | CrossEncoder |
| OCR | EasyOCR |
| PDF Processing | PyMuPDF |
| Retrieval | BM25, Semantic Search |

## ⚙️ How It Works

1. Upload a PDF document.
2. Extract text using PDF processing and OCR.
3. Split the extracted content into smaller chunks.
4. Generate vector embeddings.
5. Store embeddings in FAISS for efficient retrieval.
6. Retrieve and rerank relevant chunks based on the user's query.
7. Generate context-aware answers using the Groq LLM.

## 🚀 Run Locally

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd documind

pip install -r requirements.txt

streamlit run app.py
```

## 🔐 Environment Configuration

Create a `.env` file in the project directory:

```env
GROQ_API_KEY=your_groq_api_key
```

Keep your API key private. Never commit `.env` to GitHub.

## 🎯 Project Objective

The goal of DocuMind is to make information retrieval from large PDF documents faster, easier, and more interactive through the power of Generative AI and Retrieval-Augmented Generation.

---

**Built with Python, RAG, and Generative AI.**