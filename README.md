# Self RAG Notebook Project

This repository contains a notebook-based exploration of a Self-RAG workflow built with LangChain and LangGraph. The project starts from PDF document ingestion and retrieval, then evolves into a graph-driven chatbot that can decide when to retrieve, filter documents for relevance, verify answer support, and revise weak answers. A separate notebook adds web search fallback for questions that are not covered by the internal documents.

## What’s Included

- `self_rag_step1.ipynb` through `self_rag_step7.ipynb` show the progression from basic PDF retrieval to a stricter self-checking RAG pipeline.
- `self_rag_web.ipynb` adds Tavily-powered web search as a fallback when internal documents do not contain relevant information.
- `documents/` is the working data folder for source files such as company PDFs and related project notes.

## Core Workflow

The main notebook pipeline does the following:

1. Load PDFs from `documents/`.
2. Split the content into chunks.
3. Create OpenAI embeddings and store them in a FAISS index.
4. Use LangGraph to route each question through retrieval or direct answering.
5. Filter retrieved chunks for relevance.
6. Build an answer from the selected context.
7. Verify whether the answer is supported by the context and revise when needed.

The web notebook extends this by rewriting the question into a search query and calling Tavily search when internal retrieval does not produce useful documents.

## Requirements

- Python 3.10 or newer
- OpenAI API access
- Tavily API access for the web-enabled notebook

## Suggested Environment Setup

Install the packages used by the notebooks:

```bash
pip install langchain langchain-community langchain-openai langchain-text-splitters langgraph pydantic python-dotenv faiss-cpu tavily-python pypdf
```

Set the required environment variables before running the notebooks:

```bash
OPENAI_API_KEY=your_key_here
TAVILY_API_KEY=your_key_here
```

## Data Files

The notebooks expect source PDFs in `documents/` with these names:

- `Company_Policies.pdf`
- `Company_Profile.pdf`
- `Product_and_Pricing.pdf`

If you want to use different documents, update the paths in the notebooks accordingly.

## How To Run

1. Open the notebook you want to explore, starting with `self_rag_step1.ipynb`.
2. Run the cells top to bottom.
3. For the later notebooks, make sure the PDF files and environment variables are in place first.
4. Use `self_rag_step7.ipynb` for the strict self-checking version.
5. Use `self_rag_web.ipynb` if you want the web fallback path.

## Notes

- The project is notebook-first, so the notebooks are the source of truth for the implementation.
- The support-checking logic in the later notebooks is intentionally strict to reduce unsupported or overconfident answers.
- The web fallback is useful when the internal document set does not contain relevant information.
