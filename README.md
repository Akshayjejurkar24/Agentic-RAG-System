# Agentic RAG System

A modular Retrieval-Augmented Generation (RAG) system with a Streamlit UI for document search and question answering.

## Project Structure

```
.
├── main.py
├── stramlit_app.py
├── requirements.txt
├── pyproject.toml
├── README.md
├── data/
│   └── url.txt
└── src/
	 ├── config/
	 │   └── config.py
	 ├── document_ingestions/
	 │   └── document_processor.py
	 ├── vectorstore/
	 │   └── vectorstore.py
	 ├── graph_builder/
	 │   └── graph_builder.py
	 ├── nodes/
	 │   ├── nodes.py
	 │   └── reactnode.py
	 └── state/
		  └── rag_state.py
```

## System Flow

1. **Configuration**
	- `src/config/config.py`: Handles system configuration, including LLM setup, chunk sizes, and default URLs.

2. **Document Ingestion**
	- `src/document_ingestions/document_processor.py`: Downloads and processes documents from URLs, splits them into chunks.

3. **Vector Store**
	- `src/vectorstore/vectorstore.py`: Stores document embeddings and provides retrieval capabilities.

4. **Graph Builder**
	- `src/graph_builder/graph_builder.py`: Builds a retrieval graph using the vector store and LLM.

5. **Nodes**
	- `src/nodes/`: Contains node definitions for the retrieval graph.

6. **State Management**
	- `src/state/rag_state.py`: Manages the state of the RAG system.

7. **Streamlit UI**
	- `stramlit_app.py`: Provides a user interface for asking questions and viewing answers and sources.

## How It Works

- On startup, the Streamlit app initializes the RAG system:
  - Loads configuration and LLM.
  - Processes documents from default URLs.
  - Creates a vector store from document chunks.
  - Builds a retrieval graph.
- Users can enter questions in the UI.
- The system retrieves relevant document chunks and generates an answer using the LLM.
- Answers and source documents are displayed, along with recent search history.

## Getting Started

1. **Install dependencies**
	```
	pip install -r requirements.txt
	```

2. **Run the Streamlit app**
	```
	streamlit run stramlit_app.py
	```

3. **Ask questions** in the web UI.

## Customization

- Add URLs to `data/url.txt` or modify `Config.DEFAULT_URLS` in `config.py`.
- Adjust chunk size and overlap in `config.py`.

## File Descriptions

- `main.py`: (Entry point, if used for CLI or other purposes)
- `stramlit_app.py`: Streamlit web interface.
- `requirements.txt` / `pyproject.toml`: Python dependencies.
- `data/url.txt`: List of document URLs to ingest.
- `src/`: Source code modules (see above).
