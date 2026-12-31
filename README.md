# RAG Question-Answering System

A Retrieval-Augmented Generation (RAG) web application for an Information Retrieval course. Users can upload PDF, Word (`.docx`), and TXT files, ask questions about their contents, and receive concise answers accompanied by source excerpts.

The supplied notebook builds the document index in Google Colab and launches a Streamlit interface. The application uses local Hugging Face models and FAISS; it does not require a paid LLM API.

## Interface Preview

### 1. Home page and document upload
![RAG QA System home page and upload panel](screenshots/01-home-and-upload.png)

### 2. Generated answer
![RAG QA System answer view](screenshots/02-answer-view.png)

### 3. Retrieved sources
![RAG QA System sources view](screenshots/03-sources-view.png)

### 4. Question history
![RAG QA System question history](screenshots/04-question-history.png)

## Features

- Upload multiple PDF, DOCX, and TXT files through the Streamlit sidebar.
- Extract text and split it into overlapping chunks.
- Generate normalized sentence embeddings with `sentence-transformers/all-MiniLM-L6-v2`.
- Store and retrieve document chunks with FAISS.
- Generate answers with `TinyLlama/TinyLlama-1.1B-Chat-v1.0`.
- Display the source document, similarity score, relevance label, and retrieved text.
- Keep a session-level question and answer history.
- Offer example questions for common Information Retrieval concepts.

## Architecture

```text
Source PDFs (Google Drive) ──> PDF loading and text normalization
                                      │
                                      v
                              Text chunking
                           (500 chars, 100 overlap)
                                      │
                                      v
                         Sentence Transformers embeddings
                                      │
                                      v
                                  FAISS
                                      │
                                      v
User question ──> Similarity retrieval ──> Context + question prompt
                                      │
                                      v
                           TinyLlama text generation
                                      │
                                      v
                   Answer + sources + question history
                                      │
                                      v
                               Streamlit UI
```

## Technology Stack

| Component | Implementation |
|---|---|
| User interface | Streamlit |
| Embedding model | `sentence-transformers/all-MiniLM-L6-v2` |
| Vector store | FAISS |
| Language model | `TinyLlama/TinyLlama-1.1B-Chat-v1.0` |
| PDF extraction | PyPDFLoader / PyMuPDF |
| DOCX extraction | `python-docx` |
| Text splitting | `RecursiveCharacterTextSplitter` |
| Notebook environment | Google Colab |
| Public tunnel | ngrok |

## Run the project

### Google Colab (workflow provided by the notebook)

1. Open the project notebook (`RAG_retrieval.ipynb`) in Google Colab.
2. Select a runtime. A GPU runtime is optional, but recommended for faster model inference.
3. Run the dependency-installation cell.
4. Mount Google Drive and update `root_directory` in Step 2 to the folder containing the course PDF files.
5. Run the notebook cells in order to load and clean PDFs, split the documents, create embeddings, and build the FAISS index.
6. Run the Streamlit launch cell.
7. Provide an ngrok authentication token when prompted, or save it in Colab Secrets under `NGROK_AUTHTOKEN`.
8. Open the public URL printed by the final cell.

The ngrok URL is temporary and remains available only while the Colab runtime and Streamlit process are running. The first launch downloads the Hugging Face models and may take several minutes.

### Dependencies

The notebook installs the main dependencies with pinned versions. The installation cell is the current source of truth:

```bash
pip install \
  "langchain==0.3.15" \
  "langchain-community==0.3.15" \
  "langchain-core<0.4" \
  "langchain-huggingface==0.3.1" \
  "langchain-text-splitters<0.4" \
  "transformers==5.0.0" \
  "sentence-transformers==5.2.2" \
  "streamlit==1.54.0" \
  "pymupdf==1.26.7" \
  "python-docx==1.2.0" \
  faiss-cpu pypdf pyngrok
```

> **Note:** The supplied workflow is Colab-oriented: it mounts Google Drive, writes `app.py` from a notebook cell, builds the FAISS index under `/content/my_faiss_index`, and launches Streamlit through ngrok. A standalone local setup has not yet been documented or verified.

## Project files

The supplied materials for this README update include the notebook and interface screenshots. Confirm the actual repository file tree before treating this section as a complete inventory of the GitHub repository.

Suggested organization:

```text
.
├── README.md
├── RAG_retrieval.ipynb
└── screenshots/
    ├── 01-home-and-upload.png
    ├── 02-answer-view.png
    ├── 03-sources-view.png
    └── 04-question-history.png
```

## Current limitations and follow-up checks

- The notebook indexes PDFs from Google Drive; the Streamlit app additionally accepts PDF, DOCX, and TXT uploads.
- DOCX extraction currently reads paragraph text only; tables are not extracted.
- Retrieval uses a hard-coded FAISS distance threshold (`1.0`). Its precision and recall should be evaluated on representative questions before changing it.
- The app requests five nearest chunks directly, while the retriever is separately configured with `k=6`. Align these settings or remove the unused retriever configuration.
- The embedding model in the app is not explicitly assigned the detected CUDA device, although the notebook's index builder detects CUDA.
- FAISS loading enables dangerous deserialization. Only load index files created by a trusted source.
- The notebook's optional chunk cache can become stale if the source PDFs or chunking settings change; caching is disabled by default.
- No automated test suite or full end-to-end runtime test was included in the supplied materials.

## License

No license information was provided with the supplied files. Add a `LICENSE` file before publishing or reusing the project under an explicit open-source license.
