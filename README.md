<div align="center">

# 📚 TRAD_RAG

### Traditional Retrieval-Augmented Generation, built from scratch, one step at a time

[Pipeline](#-pipeline) • [Features](#-features) • [Getting started](#-getting-started) • [Roadmap](#%EF%B8%8F-roadmap)

</div>

---

> 🚧 **Work in progress:** ingestion, chunking and the embedding manager are in place. Vector storage, retrieval and answer generation are next.

## 🔄 Pipeline

```mermaid
flowchart LR
    A[PDF / Text files] --> B[Load] --> C[Chunk] --> D[Embed]
    D -.-> E[(Vector DB)] -.-> F[Retrieve] -.-> G[LLM answer]
```

Dotted arrows mark stages that are not implemented yet.

## ✨ Features

| Stage | What it does | Status |
|---|---|:---:|
| 📄 Load | Text files and PDFs, with file metadata added to PDF pages | ✅ |
| ✂️ Chunk | `RecursiveCharacterTextSplitter`, 1000 characters with 200 overlap | ✅ |
| 🧠 Embed | `all-MiniLM-L6-v2`, 384 dimensions | ✅ |
| 🗄️ Store | Vector database | ⏳ |
| 🔍 Retrieve | Similarity search over chunks | ⏳ |
| 💬 Generate | LLM answers from retrieved context | ⏳ |

## 🛠️ Tech stack

| Purpose | Tools |
|---|---|
| Framework | LangChain |
| Embeddings | Sentence Transformers |
| PDF parsing | PyPDF, PyMuPDF |
| Environment | [uv](https://docs.astral.sh/uv/), Python 3.14 |

## 🚀 Getting started

```bash
git clone https://github.com/aditya-srivastava010/TRAD_RAG.git
cd TRAD_RAG
uv sync
uv add chromadb scikit-learn langchain-text-splitters
```

Then open the notebooks in VS Code or Jupyter, select the `.venv` kernel and run the cells in order. The embedding model downloads on first run.

## 📁 Project structure

```
TRAD_RAG/
├── data/text_files/       # Sample text files and a PDF
├── notebook/
│   ├── doc.ipynb          # LangChain Document and loader basics
│   ├── pdf_loader.ipynb   # Main pipeline: load, chunk, embed
│   └── pdf_loader_ref.ipynb  # Reference notebook
├── src/trad_rag/          # Package entry point (placeholder)
├── pyproject.toml
└── uv.lock
```

## 🗺️ Roadmap

- [ ] Vector store
- [ ] Retriever
- [ ] LLM answer generation
- [ ] Move notebook code into `src/trad_rag`

## 👨‍💻 Author

[aditya-srivastava010](https://github.com/aditya-srivastava010)

<div align="center">

⭐ Star the repo if you find it useful!

</div>
