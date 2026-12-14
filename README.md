# PolityLens AI — Agentic RAG Reference Assistant

An Agentic Retrieval-Augmented Generation (RAG) web application built with **LangGraph**, **ChromaDB**, **HuggingFace Embeddings**, **Gemini 3.5 Flash-Lite**, and **Gradio** to query large reference PDFs (1,186+ pages) with strict zero-hallucination guardrails and exact page citations.

## Tech Stack
- **Orchestration:** LangGraph (ReAct Agent)
- **LLM:** Google Gemini 3.5 Flash-Lite
- **Embeddings:** HuggingFace (`all-MiniLM-L6-v2`)
- **Vector Store:** ChromaDB (Persistent storage)
- **Interface:** Gradio
