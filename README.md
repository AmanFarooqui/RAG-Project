# 📚 RAG Book Assistant

A Retrieval-Augmented Generation (RAG) application built with **Streamlit**, **LangChain**, **ChromaDB**, **Hugging Face Embeddings**, and **Mistral AI**.

Upload any PDF document, ask questions about its content, and receive AI-generated answers based only on the uploaded document.

---

## 🚀 Features

- 📄 Upload PDF documents
- ✂️ Automatically split documents into text chunks
- 🧠 Generate embeddings using Hugging Face
- 💾 Store embeddings in Chroma Vector Database
- 🔍 Retrieve the most relevant document chunks
- 🤖 Generate context-aware answers using Mistral AI
- 🎨 Simple and interactive Streamlit interface

---

## 🛠️ Tech Stack

- Python
- Streamlit
- LangChain
- Hugging Face Embeddings
- ChromaDB
- Mistral AI
- PyPDFLoader

---

## 📂 Project Structure

```
RAG-Book-Assistant/
│
├── app.py                 # Streamlit application
├── create_database.py     # Creates vector database
├── requirements.txt
├── .env
├── chroma_db/             # Vector database
├── README.md
└── sample.pdf
```



### Install dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Environment Variables

Create a `.env` file and add your Mistral API key.

```env
MISTRAL_API_KEY=your_api_key_here
```

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

---

## 📖 How It Works

1. Upload a PDF document.
2. The PDF is loaded using PyPDFLoader.
3. The document is split into smaller chunks.
4. Hugging Face creates embeddings for each chunk.
5. Embeddings are stored in ChromaDB.
6. User asks a question.
7. Relevant chunks are retrieved from ChromaDB.
8. Mistral AI generates an answer using only the retrieved context.

---

## 🧠 RAG Pipeline

```
PDF
 │
 ▼
PyPDFLoader
 │
 ▼
Text Splitter
 │
 ▼
Hugging Face Embeddings
 │
 ▼
Chroma Vector Database
 │
 ▼
Retriever
 │
 ▼
Mistral AI
 │
 ▼
Answer
```

---

## 📷 Demo
<img width="902" height="953" alt="Screenshot 2026-07-20 121546" src="https://github.com/user-attachments/assets/b102c1ff-1286-4069-8f1c-e92df3412268" />

Example:

```
Home Screen

Upload PDF

Ask Questions

AI Generated Answer
``
