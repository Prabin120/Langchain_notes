# LangChain Notes — 12-Module Hands-On Guide

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](requirements.txt)
[![LangChain](https://img.shields.io/badge/LangChain-Hands--On-1C3C3C?style=flat-square)](https://www.langchain.com/)
[![Topmate](https://img.shields.io/badge/Book%201%3A1-Topmate-FF5E5B?style=flat-square)](https://topmate.io/prabin_sharma10)

A structured, runnable **12-module learning repository** covering core LangChain building blocks — from LLM calls and prompt engineering to structured outputs, chains, Runnables, document loaders, splitters, Chroma vector stores, and retrievers.

## Curriculum & Table of Contents

| # | Module | Key Examples |
| --- | --- | --- |
| 1 | [`1.LLMs/`](1.LLMs) | `test.py` — basic LLM invocation |
| 2 | [`2.Chat Models/`](2.Chat%20Models) | OpenAI, Anthropic, Gemini, Hugging Face API & local HF models |
| 3 | [`3.Embedded Models/`](3.Embedded%20Models) | OpenAI query embeddings & document similarity search |
| 4 | [`4.langchain-prompts/`](4.langchain-prompts) & [`4.prompts/`](4.prompts) | Prompt templates, chat history, placeholders, chatbot & UI |
| 5 | [`5.structure_output/`](5.structure_output) | TypedDict, Pydantic, JSON Schema with `with_structured_output` |
| 6 | [`6.output_parser/`](6.output_parser) | String, JSON, Structured & Pydantic output parsers |
| 7 | [`7.chains/`](7.chains) | Simple, sequential, parallel & conditional chains |
| 8 | [`8.Runnables/`](8.Runnables) | `RunnableSequence`, `Parallel`, `Passthrough`, `Lambda`, `Branch` |
| 9 | [`9.loaders/`](9.loaders) | Text, PDF, Directory, WebBase & CSV loaders |
| 10 | [`10.text_splitter/`](10.text_splitter) | Length-based, recursive text structure, document & semantic splitting |
| 11 | [`11.vector_store/`](11.vector_store) | `langchain_chroma.ipynb` — indexing & similarity search in Chroma |
| 12 | [`12.retrievers/`](12.retrievers) | `langchain_retrievers.ipynb` — retriever strategies & RAG wiring |

## Quickstart

```bash
git clone https://github.com/Prabin120/Langchain_notes.git
cd Langchain_notes
pip install -r requirements.txt
```

Create a local `.env` file with the provider API keys you want to test (e.g., `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GOOGLE_API_KEY`, `HUGGINGFACEHUB_API_TOKEN`) — never commit `.env`.

Run any module script directly, e.g.:
```bash
python "7.chains/3.parallel_chain.py"
```

## Want help mastering GenAI, RAG, or Claude Certified Architect?

- **Claude Certified Architect Exam Prep (1:1 & Notes):** [Book on Topmate](https://topmate.io/prabin_sharma10/2481091)
- **Architecture Reviews & 1:1 Mentoring:** [Book on Topmate](https://topmate.io/prabin_sharma10)
- **Portfolio & Case Studies:** [prabin-sharma-portfolio.vercel.app](https://prabin-sharma-portfolio.vercel.app/)

## License

[MIT](LICENSE) © 2026 Prabin Sharma
