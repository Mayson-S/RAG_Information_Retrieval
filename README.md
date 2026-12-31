# RAG-Based Question Answering System

**An end-to-end Retrieval-Augmented Generation (RAG) application** developed for an Information Retrieval course. The system lets users upload documents, ask natural-language questions, and receive generated answers grounded in retrieved document passages.

It combines semantic search, vector similarity retrieval, and a lightweight language model in an interactive Streamlit interface. The current workflow runs in **Google Colab** and uses Hugging Face models and FAISS locally within the runtime, without requiring a paid LLM API.

## Project at a glance

- **Problem:** Finding relevant information and answering questions across user-provided documents.
- **Approach:** Convert document chunks and user questions into embeddings, retrieve relevant passages with FAISS, and provide the retrieved context to a language model for answer generation.
- **User interface:** Streamlit web application.
- **Execution environment:** Google Colab, with the app exposed through an ngrok tunnel.

## Demo screenshots

| Document upload | Generated answer |
|---|---|
| ![Home page and document upload](screenshots/01-home-and-upload.png) | ![Generated answer](screenshots/02-answer-view.png) |

| Retrieved sources | Question history |
|---|---|
| ![Retrieved sources](screenshots/03-sources-view.png) | ![Question history](screenshots/04-question-history.png) |

## Key capabilities

- Upload multiple PDF, DOCX, and TXT files through the Streamlit interface.
- Extract and normalize document text, then split it into overlapping chunks.
- Generate sentence embeddings using `sentence-transformers/all-MiniLM-L6-v2`.
- Index and retrieve document chunks using FAISS with L2 distance.
- Generate context-based answers using `TinyLlama/TinyLlama-1.1B-Chat-v1.0`.
- Display retrieved passages, source names, distance scores, and relevance labels alongside answers.
- Maintain question-and-answer history during the active Streamlit session.
- Avoid adding the same uploaded file more than once to the current vector store by checking its SHA-256 hash.

## System workflow

```text
PDF files in Google Drive
          |
          v
  Document loading and
    text normalization
          |
          v
    Text chunking
  (500 characters,
   100 overlap)
          |
          v
  Sentence embeddings
          |
          v
      FAISS index
          |
          |                         User question
          |                               |
          |                               v
          |                       Question embedding
          |                               |
          +----------> Similarity retrieval
                                  |
                                  v
                       Retrieved document context
                                  |
                                  v
                         TinyLlama generation
                                  |
                                  v
                    Answer + retrieved sources
                                  |
                                  v
                          Streamlit interface
```

## Technology stack

| Component | Technology |
|---|---|
| Programming language | Python |
| User interface | Streamlit |
| Embeddings | Sentence Transformers — `all-MiniLM-L6-v2` |
| Vector search | FAISS |
| Language model | TinyLlama 1.1B Chat |
| Document processing | LangChain, PyMuPDF, PyPDFLoader, `python-docx` |
| Text chunking | LangChain `RecursiveCharacterTextSplitter` |
| Notebook environment | Google Colab |
| App tunneling | pyngrok / ngrok |

## Run the project

The documented execution path is Google Colab.

1. Open [`RAG_retrieval.ipynb`](RAG_retrieval.ipynb) in Google Colab.
2. Select a runtime. A GPU is recommended for faster model inference.
3. Run the notebook's dependency-installation cell.
4. Mount Google Drive and set `root_directory` in Step 2 to the folder containing the source PDFs.
5. Run the notebook cells in order to process the PDFs and build the FAISS index.
6. Provide an ngrok authentication token when prompted, or store it in Colab Secrets as `NGROK_AUTHTOKEN`.
7. Run the Streamlit launch cell and open the generated public URL.

Install the listed dependencies with:

```bash
pip install -r requirements.txt
```

The first run downloads the Hugging Face models and may take several minutes. The ngrok URL is temporary and is available only while the Colab runtime and app process are running. Do not commit API tokens or other credentials to the repository.

## Implementation notes and limitations

- The initial index is built from PDF files in Google Drive. The Streamlit interface also supports uploading PDF, DOCX, and TXT files after launch.
- DOCX extraction currently reads paragraph text; content inside Word tables is not extracted.
- OCR is not implemented, so scanned or image-only PDF pages may not produce searchable text.
- Retrieval uses a fixed FAISS L2 distance threshold and a keyword-overlap filter. These are heuristic filters, not calibrated confidence scores, and should be evaluated on a representative question set.
- Question history is stored in Streamlit session state and is not persistent.
- The notebook generates `app.py` at runtime; the app source is not currently maintained as a separate repository file.
- The Colab workflow has not been verified as a standalone local deployment. A fresh end-to-end run in Colab should be completed before describing the project as production-ready.

## License

No license file is currently included in this repository.
