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

## How to run

1. Clone the repo and create a virtual environment:

   ```bash
   git clone https://github.com/Anyacst/Self-RAG.git
   cd Self-RAG
   python3 -m venv venv
   source venv/bin/activate
   ```

2. Install the packages:

   ```bash
   pip install langgraph langchain-core langchain-community langchain-groq langchain-huggingface langchain-text-splitters sentence-transformers faiss-cpu pypdf python-dotenv notebook
   ```

3. Create a `.env` file in the project folder with your [Groq API key](https://console.groq.com/keys):

   ```
   GROQ_API_KEY=your_key_here
   ```

4. Open the notebook and choose **Run All**:

   ```bash
   jupyter notebook main.ipynb
   ```

To ask something else, change `question` in the "Run the graph" cell and leave `retrieval_query` empty. To use your own PDFs, put them in `documents/` and update the paths in the second cell.

## Credits

- [CampusX](https://www.youtube.com/@campusx-official) YouTube channel, for the teaching this project is based on.
- [Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection](https://arxiv.org/abs/2310.11511), the paper behind the main approach.
