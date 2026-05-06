# Learn LangGraph 🦜🕸️

A comprehensive repository dedicated to mastering **LangGraph**, the powerful library for building stateful, multi-agent applications with LLMs. This project follows a step-by-step learning path from basic graph concepts to complex architectural patterns.

## 📂 Project Structure

### 📓 Notebooks
The core of the repository, containing documented tutorials on LangGraph features:
1.  **Basics**: `1_First_Graph_basics.ipynb`
2.  **Data Validation**: `2_Pydantic.ipynb`
3.  **State & History**: `3_messages.ipynb`
4.  **Prompting**: `4_Prompts&Chains.ipynb`
5.  **Agency**: `5_Tools&Binding.ipynb`, `6_ReAct.ipynb`
6.  **Flow Control**: `7_Parralelization.ipynb`, `8_Router.ipynb`
7.  **Multi-Agent Patterns**: `9_Orchestrator_Worker.ipynb`, `10_Generator_Evaluator.ipynb`
8.  **Persistence & Human-in-the-Loop**: `11_Memory.ipynb`, `12_HumanInLoop.ipynb`

### 📝 Notes
Curated guides for debugging and optimization:
*   `langchain_best_practices.md`: Solving template injection, AIMessage handling, and structured output issues.
*   `beginner_pitfalls.md`: Avoiding infinite loops, state mutation traps, and recursion limits.

### 🛠️ Utilities
*   **`model/`**: Centralized logic for initializing LLMs (OpenRouter, OpenAI, etc.) to keep notebooks clean.
*   **`AsyncIO VS Threading...`**: Comparative research on Python concurrency models relevant to LangGraph.

---

## 🚀 Getting Started with `uv`

This project uses [uv](https://github.com/astral-sh/uv) for extremely fast and reliable Python package management.

### 1. Install uv
If you haven't installed `uv` yet:
```bash
curl -LsSf https://astral-sh.uv/install.sh | sh
```

### 2. Environment Setup
Clone the repository and sync the dependencies. `uv` will automatically create a virtual environment and install all required packages from `pyproject.toml`.
```bash
cd Learn-LangGraph
uv sync
```

### 3. Configure Environment Variables
Create a `.env` file in the root directory and add your API keys:
```env
OPENROUTER_API_KEY=your_key_here
OPENAI_API_KEY=your_key_here
```

### 4. Running Notebooks
Launch the Jupyter environment using `uv run` to ensure you are using the correct virtual environment:
```bash
uv run jupyter notebook
```

---

## 🛠️ Tech Stack
*   **Framework**: LangGraph, LangChain
*   **Schema/Validation**: Pydantic v2
*   **Models**: Managed via OpenRouter (GPT-4o, Gemini 1.5, etc.)
*   **Package Manager**: `uv`

---

## 💡 Why LangGraph?
While standard chains are linear, LangGraph allows for **cyclic** graphs, making it the ideal choice for building autonomous agents that need to iterate, critique their own work (Generator-Evaluator), or coordinate multiple workers (Orchestrator-Worker).
