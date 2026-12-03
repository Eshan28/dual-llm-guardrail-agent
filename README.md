# Dual-LLM Guardrail & Evaluation Pipeline

A Jupyter Notebook that runs an automated quality-control loop between a **local small language model** (`llama3.2:3b` via Ollama) and a **cloud frontier model** (Google Gemini). Gemini acts as an impartial judge: it compares the two answers to the same generated question and returns a ranked critique.

---

## How it works

```mermaid
flowchart LR
    A[Local LLM<br/>llama3.2:3b] -->|generates question| Q[Question]
    Q --> B[Local LLM<br/>answer]
    Q --> C[Gemini API<br/>answer]
    B --> J[Gemini judge<br/>guardrail evaluation]
    C --> J
    J --> R[Ranking +<br/>critique report]
```

1. **Question generation:** the local model writes a challenging technical question about agentic workflows and tool-execution loops.
2. **Parallel answers:** the same question goes to both models:
   - the local model, through the Ollama REST API at `localhost:11434`;
   - Gemini, through the `google-genai` SDK.
3. **Guardrail evaluation:** Gemini scores both answers on factual accuracy, depth, clarity and structural quality, then declares a winner and critiques each response.

The whole flow lives in [`dual_llm_pipeline.ipynb`](dual_llm_pipeline.ipynb).

---

## Example result

In the run saved in the notebook, the question was about detecting and resolving an infinite recursion between tools that depend on each other. The judge ranked the Gemini answer first, citing its specific handling of the circular dependency. It ranked the local model's answer second, calling it broad and generic.

---

## Tech stack

| Part | Tool |
|---|---|
| Language | Python 3.12 |
| Notebook | Jupyter |
| Local inference | Ollama, `llama3.2:3b` |
| Cloud model | Google Gemini via `google-genai` |
| HTTP | `requests` |

---

## Setup

### 1. Prerequisites

- Python 3.12 or later.
- [Ollama](https://ollama.com/) installed and running, with the model downloaded:

  ```bash
  ollama pull llama3.2:3b
  ```

- A Gemini API key from [Google AI Studio](https://aistudio.google.com/).

### 2. Install dependencies

```bash
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install google-genai requests jupyter
```

### 3. Set your API key

The notebook reads the key from the `GEMINI_API_KEY` environment variable. The key is never stored in the code.

```bash
export GEMINI_API_KEY="your-key-here"
```

On Windows PowerShell:

```powershell
$env:GEMINI_API_KEY="your-key-here"
```

### 4. Run

```bash
jupyter notebook dual_llm_pipeline.ipynb
```

Run the cells in order. The setup cell stops with a clear error if `GEMINI_API_KEY` is not set.

---

## Project structure

```
.
├── dual_llm_pipeline.ipynb   # the full pipeline: setup, generation, answers, judging
├── README.md
└── .gitignore                # keeps venv, .env and notebook checkpoints out of git
```

---

## Security

- **Never commit API keys.** Use environment variables, or a local `.env` file (already in `.gitignore`).
- If a key was ever committed, revoke it in Google AI Studio and create a new one. Removing the file is not enough, because the key stays in git history.

---

## Configuration

| Setting | Where | Default |
|---|---|---|
| Local model | `LOCAL_MODEL` (setup cell) | `llama3.2:3b` |
| Ollama endpoint | `OLLAMA_URL` (setup cell) | `http://localhost:11434/api/generate` |
| Gemini model | `model=` in `generate_gemini` | `gemini-3.8-flash` (check that your key can access this name) |
| Gemini API key | `GEMINI_API_KEY` environment variable | required |

---

## Known limitations

- If a model call fails, the helper functions return an error string instead of raising. The judge can then evaluate that error text as if it were an answer.
- The Gemini model name is a configurable value. Verify it before running.
- There is no `requirements.txt` yet. Install the packages listed in step 2.

---

## License

Add a license before making the repository public. Without one, others cannot legally reuse the code.
