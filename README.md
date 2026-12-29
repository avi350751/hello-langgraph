# LangGraph practice

Personal notebooks for learning [LangGraph](https://docs.langchain.com/oss/python/langgraph/overview): state, nodes, edges, and compiled graphs.

Each notebook is numbered and stands on its own. Start with `01_introduction_to_langgraph.ipynb`.

## Setup

Requires [uv](https://docs.astral.sh/uv/) and an OpenAI API key for later notebooks that call a model. The first notebook does not.

```powershell
uv venv --python 3.12
.venv\Scripts\Activate.ps1
uv pip install -r requirements.txt
```

When a notebook calls a model, put `OPENAI_API_KEY` in a `.env` file in this folder. `python-dotenv` is already in `requirements.txt`.

Select the `.venv` kernel in Jupyter or VS Code before running cells.

## Notebooks

| Notebook | What it covers |
| --- | --- |
| [01_introduction_to_langgraph.ipynb](01_introduction_to_langgraph.ipynb) | A linear graph: `TypedDict` state, two nodes, `START`/`END` edges, compile, Mermaid diagram, `invoke` |

### 01 — Introduction

Builds the smallest useful graph.

- **State** is a `TypedDict` with one field, `text`.
- **Nodes** are plain functions. `node_a` appends `"a"`, `node_b` appends `"b"`. Each returns a partial state update.
- **Edges** run `START → node_a → node_b → END`.
- **Compile** turns the `StateGraph` into a runnable app. The notebook draws it with Mermaid (mermaid.ink, with a local PNG fallback).
- **Invoke** starts from `{"text": "Avishek_"}` and prints `{"text": "Avishek_ab"}`.

No model calls. The point is how state moves through nodes.

## Layout

```
practice-langgraph/
├── 01_introduction_to_langgraph.ipynb
├── requirements.txt
└── README.md
```

Add the next exercise as `02_<topic>.ipynb` and a row in the table above.
