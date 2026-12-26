# RAG Learning Notebooks

An ongoing set of Jupyter notebooks exploring the building blocks of retrieval-augmented generation (RAG) while following a course. This is a learning repository, not a packaged application.

The contents below reflect the notebooks added so far, not the full course. More topics and notebooks will be added as I progress.

## Contents

### Data ingestion and parsing

In [0-data-ingestion-parsing](0-data-ingestion-parsing/):

- `1-dataingestion.ipynb` — ingestion concepts and LangChain documents
- `2-dataparsingpdf.ipynb` — PDF loading and extraction
- `3-dataparsingdoc.ipynb` — Word document loading
- `4-csvexcelparsing.ipynb` — CSV and Excel parsing
- `5-jsonparsing.ipynb` — JSON and JSON Lines parsing
- `6-databaseparsing.ipynb` — SQLite database loading

### Embeddings and vector databases

In [1-vector-embedding-databases](1-vector-embedding-databases/):

- `embedding.ipynb` — embedding concepts and similarity
- `geminiaiembeddings.ipynb` — text embeddings with Google Gemini

## Requirements and setup

- Python 3.13 or newer
- [uv](https://docs.astral.sh/uv/getting-started/installation/)
- VS Code with the Python and Jupyter extensions, or another Jupyter notebook environment

From the repository root, install the project dependencies:

```powershell
uv sync
```

Open a notebook in VS Code and select the project's `.venv` Python interpreter as its kernel. Run notebooks with the repository root as the working directory so relative data paths resolve as expected.

## Gemini API key

The Gemini embeddings notebook requires a Google API key. Copy `.env.example` to `.env`, set `GOOGLE_API_KEY` in `.env`, and restart the notebook kernel before running the notebook. Keep `.env` private; it is excluded from Git.

## Example data

The `data` directories are excluded from Git. Some notebooks create sample files as they run; others expect local input files, such as a PDF under `0-data-ingestion-parsing/data/pdf/`. Add any required inputs locally before running those notebook cells. Do not put credentials or private data in the repository.
