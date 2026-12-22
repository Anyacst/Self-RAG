# Self-RAG

A question-answering pipeline over company PDFs that checks its own work. It decides whether retrieval is needed, filters the retrieved chunks, verifies that the answer is supported by the documents, and searches again when the answer falls short.

Built with LangGraph, Groq (`openai/gpt-oss-20b`), FAISS and `all-MiniLM-L6-v2` embeddings.

## Graph

![Self-RAG graph](assets/graph.png)

## How it works

| Step | What it does |
|---|---|
| `decide_retrieval` | Decides whether the question needs the documents |
| `generate_direct` | Answers greetings and general definitions without retrieval |
| `retrieve` | Fetches the 4 most similar chunks from FAISS |
| `is_relevant` | Drops chunks that are not relevant to the question |
| `generate_from_context` | Writes an answer from the remaining chunks |
| `is_sup` | Checks whether the answer is supported by the chunks |
| `revise_answer` | Fixes the unsupported parts, then falls back to direct quotes (up to 2 revisions per search) |
| `is_use` | Checks whether the answer addresses the question |
| `rewrite_question` | Rewrites the search query using the failure reason (up to 3 times) |
| `no_answer_found` | Returns "No answer found." instead of an unsupported answer |

This project implements the Self-RAG idea with prompts and a graph. It does not train a model with reflection tokens as the original paper does.

## Credits

- [CampusX](https://www.youtube.com/@campusx-official) YouTube channel, for the teaching this project is based on.
- [Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection](https://arxiv.org/abs/2310.11511), the paper behind the main approach.
- [Corrective Retrieval Augmented Generation](https://arxiv.org/abs/2401.15884), a related paper on checking retrieved documents and correcting poor retrieval.
