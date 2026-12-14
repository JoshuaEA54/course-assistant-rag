# Course Assistant (RAG)

An AI study assistant that answers questions about course PDFs and cites the page it used. Built with Python, FastAPI and Claude.

> 🚧 Work in progress.

## What it will do

- Upload a course PDF and extract its text page by page
- Answer questions about the PDF using retrieval-augmented generation (RAG), citing the source page
- Create quizzes from a chapter using tool use (agents)
- Measure answer quality with an evaluation set

## Tech stack

- Python, FastAPI
- pypdf
- pytest
- Claude API (planned)
- PostgreSQL + pgvector (planned)
- AWS (planned)

## Getting started

```bash
git clone https://github.com/JoshuaEA54/course-assistant-rag.git
cd course-assistant-rag
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## Running tests

```bash
pytest
```

## License

MIT
