# Company Documents Q&A — Retrieval-Augmented Generation (RAG)

A Python project that answers questions about internal company documents using a Retrieval-Augmented Generation (RAG) pipeline.

The notebook loads HR policy and engineering standards text files, splits them into paragraph-based chunks, stores the chunks in ChromaDB, retrieves relevant passages for a question, and sends the retrieved context to a Qwen model through the Groq API to generate an answer.

## Project workflow

1. **Load documents** — read `company_hr_policy.txt` and `engineering_standards.txt`.
2. **Chunk documents** — split each document at paragraph boundaries; skip short paragraphs and separator lines.
3. **Attach metadata** — preserve the source label (`HR Policy` or `Engineering`) for each chunk.
4. **Index in ChromaDB** — store chunk text, IDs, and metadata. ChromaDB uses its default embedding function because no custom embedding function is supplied.
5. **Retrieve context** — search ChromaDB for the top matching chunks for a user question.
6. **Generate an answer** — pass the retrieved context and question to the Groq-hosted Qwen model with instructions to answer only from the supplied context.

## Tech stack

- Python
- ChromaDB — vector storage and similarity search
- Groq API — LLM inference
- Qwen model (`qwen/qwen3.8-27b`) — answer generation
- python-dotenv — local environment-variable loading
- Google Colab — notebook execution (as configured in the original project)

## Repository structure

```text
company-docs-rag-github/
├── notebooks/
│   └── company_docs_rag.ipynb
├── data/
│   └── README.md
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

## Run the notebook in Google Colab

1. Open `notebooks/company_docs_rag.ipynb` in Google Colab.
2. Add your Groq API key to **Colab Secrets** using the exact name `GROQ_API_KEY`, and allow notebook access.
3. Upload the two source text files into the Colab `/content` directory:
   - `company_hr_policy.txt`
   - `engineering_standards.txt`
4. Run the notebook cells from top to bottom.
5. Ask questions using the `ask_rag("your question", 3)` function.

> The source text files are not included in this repository package. Add only documents you own or are authorized to share. Do not upload confidential company policies, internal engineering standards, or personal data to a public repository.

## Run locally (setup guidance)

Create and activate a virtual environment, install dependencies, and set `GROQ_API_KEY` in a local `.env` file. The notebook currently uses Google Colab's file paths (`/content/...`) and Colab Secrets for its default workflow, so adapt those two parts before running it locally.

```bash
python -m venv .venv
```

Windows:
```bash
.venv\Scripts\activate
```

macOS/Linux:
```bash
source .venv/bin/activate
```

Install:
```bash
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and add your own key. Never commit `.env`.

## Important implementation notes

- Chunking is paragraph-based, not fixed-token or fixed-character chunking. A very long paragraph can remain a single chunk.
- The minimum paragraph length check is 50 characters.
- Each chunk stores its text and source label.
- Retrieval returns the top `n_results` passages (3 by default).
- The prompt instructs the model not to invent answers when the retrieved context is insufficient. This is a prompt-level constraint, not a guarantee that hallucinations are impossible.
- The notebook uses ChromaDB's default embedding function; it does not explicitly configure a separate embedding model.

## Before publishing

- Confirm you have permission to publish all source documents and outputs.
- Keep API keys in environment variables / Colab Secrets. Never paste a real key into code or commit `.env`.
- Run the notebook from a clean runtime and verify that every cell works.
- Add a screenshot or short GIF of a successful question-and-answer run if you have one.
