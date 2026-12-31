# RAG Information Retrieval System — User Manual

## 1. Overview

The **RAG Information Retrieval System** is a document-based question-answering application for Information Retrieval course materials. It uses Retrieval-Augmented Generation (RAG) to retrieve relevant passages from an indexed document collection and generate concise answers grounded in those passages.

The Streamlit interface allows users to:
- Ask questions about the indexed documents.
- Upload additional PDF, DOCX, and TXT files.
- Inspect source passages returned by retrieval.
- Review questions and answers from the current session.

## 2. Technology Stack

- **Python** — application and processing logic.
- **LangChain** — document loading, text splitting, and retrieval components.
- **FAISS** — vector index and similarity search.
- **Sentence Transformers** — embeddings using `sentence-transformers/all-MiniLM-L6-v2`.
- **TinyLlama** — answer generation.
- **Streamlit** — web interface.
- **Google Colab** — notebook execution environment.
- **ngrok** — public tunnel to the Streamlit application.

## 3. Requirements

Before running the project, prepare:
- A Google account with access to Google Colab.
- The project notebook, `RAG_retrieval.ipynb`.
- PDF course documents stored in Google Drive.
- An ngrok account and authentication token.

## 4. Run the Application

The documented workflow runs the project from Google Colab.

### Step 1 — Open the notebook
1. Open Google Colab.
2. Upload or open `RAG_retrieval.ipynb`.
3. Connect to a runtime.

### Step 2 — Install dependencies
Run the notebook's setup cell to install the required Python packages.

### Step 3 — Mount Google Drive and set the document directory
Run the Google Drive mounting cell. Make sure the PDF documents are in the directory configured by `root_directory`. Update that variable if your documents are stored elsewhere. The notebook searches the configured directory and its subdirectories for PDF files.

### Step 4 — Load and prepare documents
Run the document-loading and preprocessing cells. The pipeline:
- Loads PDF files from Google Drive.
- Extracts and normalizes page text.
- Skips pages containing fewer than 50 characters.
- Splits the remaining text into overlapping chunks.

**Chunking configuration**

| Setting | Value |
|---|---:|
| Chunk size | 500 characters |
| Chunk overlap | 100 characters |

### Step 5 — Build the FAISS index
Run the embedding and vector-store cells. The `sentence-transformers/all-MiniLM-L6-v2` model converts chunks into normalized vector embeddings. FAISS builds the vector index and saves it at:

```text
/content/my_faiss_index
```

Running the notebook's base-index creation cell rebuilds the index at that location.

### Step 6 — Create the Streamlit application
Run the cell that writes the Streamlit application to `app.py`. The notebook generates this file as part of its execution; do not assume that a standalone `app.py` is present in the repository unless it has been committed separately.

### Step 7 — Launch the application
Run the final notebook cell to start Streamlit on port `7860` and create a public URL through ngrok.

For ngrok authentication, the notebook first looks for the Colab Secret named:

```text
NGROK_AUTHTOKEN
```

If the secret is unavailable, the notebook prompts for the token. **Never hardcode the token in source files or commit it to GitHub.**

The first launch may take several minutes while the model and required resources are downloaded.

## 5. Use the Application

### 5.1 Ask a question
1. Open the public URL printed by ngrok.
2. Enter a question in the question field.
3. Select **Get Answer**.
4. Wait for retrieval and answer generation to finish.

The sidebar includes example questions such as:
- What is embedding?
- What is TF-IDF?
- Explain inverted index.

You can select an example or enter your own question.

### 5.2 Upload documents
Use the document uploader in the sidebar. Supported formats are:
- PDF
- DOCX
- TXT

Multiple files can be uploaded. Uploaded documents are processed and added to the active FAISS index. A SHA-256 file hash is used to avoid indexing the same uploaded file more than once. The application displays a warning if a file contains no extractable text.

**Important:** uploaded documents are added to the current knowledge base; they do not replace the existing index.

## 6. Question-Answering Pipeline

For each submitted question, the application follows this sequence:

1. **Similarity search** — retrieves the five closest chunks from the FAISS vector store.
2. **Distance filtering** — keeps passages with an L2 distance score of `1.0` or less. Lower distances indicate closer vector matches.
3. **Keyword-overlap check** — checks overlap between question terms and retrieved context. If the overlap is below `0.2`, the application returns a message indicating that the documents do not address the question.
4. **Answer generation** — sends the question and selected passages to TinyLlama.
5. **Answer processing** — removes repeated sentences and cleans the generated response.
6. **Source display** — presents the answer together with the retrieved source passages.

The model is instructed to answer using information stated in the retrieved sources and to keep responses concise. This instruction does not guarantee that every generated answer will be complete or correct.

## 7. Sources and Relevance Labels

After generating an answer, the interface displays the sources used. Expandable source panels provide:
- Source document name.
- Similarity score.
- Relevance label.
- An excerpt from the retrieved passage.

The labels are assigned using these score ranges:

| L2 distance score | Label |
|---|---|
| Below `0.5` | High |
| `0.5` to below `0.8` | Medium |
| `0.8` to `1.0` | Low |

These are heuristic labels based on the FAISS distance score. They are **not** calibrated confidence scores and should not be interpreted as proof that an answer is correct.

## 8. Question History

The application keeps a history of submitted questions and generated answers during the current Streamlit session. The most recent entries appear first. The history is session-based and is not persistent storage across separate application sessions.

## 9. Troubleshooting

- **The notebook cannot find PDF files:** check that Google Drive mounted successfully and that `root_directory` points to the correct folder. Confirm that the folder contains PDFs.
- **A document produces no text:** the file may be scanned or otherwise lack extractable text. The documented pipeline does not describe an OCR step.
- **The application cannot access ngrok:** verify that the `NGROK_AUTHTOKEN` Colab Secret is configured correctly, or provide the token when prompted. Keep the token private.
- **The first launch is slow:** allow time for the model and other required resources to download.
- **A question returns no relevant-document message:** try wording the question using terms that appear in the indexed documents, and verify that the relevant files were loaded or uploaded.

## 10. Limitations

- Answers rely on the indexed documents; the application does not use external sources to answer questions.
- Answer quality depends on document quality, retrieval results, and the language model.
- The distance threshold and keyword-overlap check may exclude passages that are relevant.
- Generated answers may be incomplete or inaccurate. Verify important information against the original documents.
- The documented upload interface supports PDF, DOCX, and TXT files.
- Uploaded documents are added to the active index. Re-running the notebook's base-index creation cell rebuilds the base index.
- Question history is limited to the current session.

## 11. Security Notes

- Keep the ngrok authentication token private. Do not commit it to the repository.
- Upload only documents you are authorized to use, and avoid exposing confidential or sensitive material through a public tunnel.
- The application loads the FAISS index with `allow_dangerous_deserialization=True`. Only load index files from sources you trust.

---

*This manual describes the Google Colab execution workflow represented by the project notebook. Exact behavior may vary if the notebook or application code is changed.*
