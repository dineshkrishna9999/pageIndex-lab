# PageIndex Lab

Ask questions about a PDF without a vector database.

This is a small, runnable lab. It connects [PageIndex](https://github.com/VectifyAI/PageIndex) to a [Google ADK](https://github.com/google/adk-python) agent, with a demo PDF included.

<p align="center">
  <img src="assets/pageindex-lab.jpg" alt="PDF to section tree to agent. There are no vectors. The tree is the index." width="900" />
</p>

## Idea

```text
Vector RAG:  PDF → chunks → embeddings → similar chunks
PageIndex:   PDF → section tree → agent picks pages → read those pages
```

Vector search finds text that looks like your question. PageIndex gives the agent a table of contents. The agent selects the pages to read, as a person does with a book.

## Setup

You need [uv](https://docs.astral.sh/uv/) and an API key for a model. The lab uses Python 3.14, and uv can install it for you.

```bash
git clone https://github.com/dineshkrishna9999/pageIndex-lab
cd pageIndex-lab
uv sync
cp .env.example .env   # add your model details
```

The example file uses Azure OpenAI. For Azure, `api_version` must be `2025-03-01-preview` or later.

`model_name` is a [LiteLLM](https://docs.litellm.ai/docs/providers) name, so you can use a different provider.

## Try

```bash
uv run poe agent
```

Open http://127.0.0.1:8000 and select **agent**. Then send:

```text
Index sample_pdfs/pageindex_demo.pdf and summarize it.
```

Next, ask for a fact that you can check:

```text
What was the fourth-quarter revenue, and which page says so?
```

The report says $375,000. To use your own PDF, give the agent its path.

## How the agent reads

| Tool | Job |
| --- | --- |
| `index_document` | Build the section tree for a local PDF |
| `browse_documents` | Find the right document |
| `get_document` | Check that the document is ready |
| `get_document_structure` | Read the section tree |
| `get_page_content` | Read only the selected pages |

This repo adds `index_document`. The other four tools come from PageIndex.

The demo PDF is short, so the agent can read its pages directly. Use a PDF of more than 20 pages to see the agent use the section tree.

## Layout

```text
agent/           ADK agent and the index tool
settings.py      loads the model details from .env
sample_pdfs/     demo PDF and its source text
```

## License

MIT. See [LICENSE](LICENSE).
