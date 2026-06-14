# LangGraph Tutorials & Workflows

This repository contains a collection of Python Jupyter notebooks demonstrating various workflows built using **LangGraph**. 

The repository covers two main categories of workflows:
* 🤖 **LLM-Based Workflows:** Workflows that utilize Large Language Models (LLMs) to perform structured output generation, sentiment classification, diagnostics, and context-aware responses (e.g., prompt chaining and LLM routers).
* ⚙️ **Non-LLM-Based Workflows:** Deterministic/logical state graphs that manage state transitions and conditional routing without calling language models (e.g., calculation workflows).

---

## 📂 Repository Contents

Here is a summary of the notebooks included in this repository:

* **`LLMBasedwf.ipynb`**: An LLM-based customer support diagnosis workflow that classifies review sentiment, runs a Pydantic-structured diagnosis (urgency, tone, and issue type), and generates empathetic responses.
* **`1_bmi_workflow.ipynb`**: A deterministic state graph workflow for processing inputs/calculations.
* **`promptchain.ipynb`**: Notebook showcasing prompt chaining patterns for sequential LLM tasks.
* **`cricket_mworkflow.ipynb` & `LLM_Workflow.ipynb`**: Implementations of multi-step/multi-agent workflows.
* **`00_testinstallation.ipynb`**: A check script to verify the local installation of LangGraph and its dependencies.

---

## 🛠️ Setup & Installation

1. Clone the repository:
   ```bash
   git clone <your-repository-url>
   cd LangGraph-Tutorial
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv myenv
   # On Windows:
   myenv\Scripts\activate
   # On macOS/Linux:
   source myenv/bin/activate
   ```

3. Install required packages:
   ```bash
   pip install langgraph langchain langchain-groq langchain-openai pydantic python-dotenv
   ```

4. Create a `.env` file in the root directory and add your API keys:
   ```env
   GROQ_API_KEY=your_groq_api_key_here
   OPENAI_API_KEY=your_openai_api_key_here
   ```
