# Contract Analysis using IBM Granite

A compact notebook-based project that demonstrates using IBM Granite (RAG) to analyze contracts and extract insights.

**Overview**
- Uses the Jupyter notebook `Contract Analysis using IBM Granite.ipynb` to ingest contract documents, run retrieval-augmented generation (RAG) queries, and produce human-readable summaries and clause extraction.

**Prerequisites**
- Python 3.8+ and Jupyter (or VS Code with Jupyter extension).
- An IBM Granite (or IBM RAG) account / API credentials when required by your environment.

**Setup**
1. Open the workspace in VS Code or Jupyter.
2. Open the notebook `Contract Analysis using IBM Granite (1).ipynb` and inspect the first cells for dependency installation commands.

**Usage**
- Run the notebook cells sequentially to:
  - Load contract files (PDF, DOCX, or text)
  - Index or embed the text for retrieval
  - Run RAG queries against the indexed content
  - Generate summaries, extract clauses, and visualize results