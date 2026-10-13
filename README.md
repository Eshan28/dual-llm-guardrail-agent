# Dual-LLM Guardrail & Evaluation Pipeline 🛡️🤖

An agentic AI pipeline built in Jupyter Notebook that establishes an automated quality-control and evaluation loop between a local small language model (`Llama 3.2:3b` via Ollama) and a cloud-based frontier model (`Gemini Flash`).

---

## 🏗️ Architecture & Workflow

This project simulates a multi-agent evaluation framework:
1. **Question Generation (Local LLM):** The local `llama3.2:3b` model dynamically generates a challenging technical question focusing on agentic workflows and tool execution loops.
2. **Parallel Response Generation:** The exact same question is sent simultaneously to:
   - **Local LLM:** `llama3.2:3b` (via Ollama REST API)
   - **Cloud LLM:** Google Gemini API (`gemini-3.8-flash`)
3. **Guardrail Evaluation (Gemini Judge):** Gemini acts as an impartial, expert AI Judge / Guardrail. It evaluates both responses based on factual accuracy, depth, clarity, and structural quality, outputting a structured ranking and critique.

---

## 🛠️ Tech Stack & Tools

* **Environment:** Jupyter Notebook, Python 3.12, Virtual Environment (`venv`)
* **Local Inference:** Ollama (`llama3.2:3b`)
* **Cloud API & SDK:** Google GenAI SDK (`google-genai`)
* **HTTP Requests:** Python `requests` library

---

## 🚀 Getting Started

### Prerequisites
* Python 3.12+ installed on your system.
* [Ollama](https://ollama.com/) installed and running locally with the model pulled:
  ```bash
  ollama run llama3.2:3b