#  RAG Document Q&A Chatbot

A lightweight **Retrieval-Augmented Generation (RAG)** application that allows users to ask questions about their own PDF and TXT documents. It retrieves relevant information using semantic similarity search and generates context-aware answers using an LLM hosted by Groq.

The application runs its document processing and embedding generation locally on CPU, without requiring a dedicated GPU.

## 🚀 Features

- **Document Loading:** Extracts text from PDF and TXT files.
- **Text Chunking:** Splits documents into smaller overlapping chunks for better retrieval.
- **Semantic Embeddings:** Converts text chunks into vector representations using Sentence Transformers.
- **Vector Search:** Uses FAISS for efficient similarity-based retrieval.
- **LLM Integration:** Uses Groq API for generating natural-language responses.
- **Source Tracking:** Includes document filenames and page numbers in responses.
- **Interactive Chat Interface:** Provides a conversational interface using Gradio.
- **CPU-Based Processing:** Runs locally without GPU requirements.

## 🏗️ Architecture

```text
          PDF / TXT Documents
                  |
                  v
          Document Loading
                  |
                  v
            Text Extraction
                  |
                  v
             Text Chunking
          (800 Characters)
          (150 Overlap)
                  |
                  v
          Embedding Generation
          (Sentence Transformers)
                  |
                  v
             FAISS Index
                  |
                  |
User Question ----+
       |
       v
Question Embedding
       |
       v
FAISS Similarity Search
       |
       v
Top-K Relevant Chunks
       |
       v
Context + User Question
       |
       v
       Groq LLM
       |
       v
Generated Answer + Sources
```

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Embedding Model | all-MiniLM-L6-v2 |
| Vector Database | FAISS |
| PDF Processing | PyPDF |
| Numerical Processing | NumPy |
| LLM Provider | Groq API |
| LLM Model | GPT-OSS-120B |
| User Interface | Gradio |

## 📂 Project Structure

```text
RAG-Document-Chatbot/
│
├── rag_chatbot_groq.ipynb
│
├── docs/
│   ├── employee_handbook.pdf
│   ├── company_policies.pdf
│   └── leave_policy.txt
│
├── README.md
│
└── requirements.txt
```

The `docs/` directory contains the documents used as the knowledge source for the chatbot.

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git

cd YOUR_REPOSITORY
```

### 2. Install Dependencies

```bash
pip install sentence-transformers faiss-cpu pypdf groq gradio numpy
```

Alternatively, install dependencies from `requirements.txt`.

### 3. Configure Groq API Key

Create an API key from:

https://console.groq.com/keys

The notebook securely requests the API key using Python's `getpass` module.

Never commit your API key to GitHub.

### 4. Add Documents

Create a folder named `docs` alongside the notebook.

Add your PDF or TXT documents to this folder.

### 5. Run the Notebook

Open `rag_chatbot_groq.ipynb` using Google Colab or Jupyter Notebook.

Execute the notebook cells sequentially:

1. Install dependencies.
2. Import libraries and configure settings.
3. Configure the Groq API key.
4. Load documents.
5. Split documents into chunks.
6. Generate embeddings.
7. Build the FAISS vector index.
8. Implement document retrieval.
9. Generate answers using Groq.
10. Test the RAG pipeline.
11. Launch the Gradio chat interface.

## 🔍 How It Works

**1. Document Processing**

The application loads PDF and TXT files and extracts their textual content
