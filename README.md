# 🌐 April – Autonomous Browser Automation Agent

> An autonomous browser automation agent that combines LLM reasoning with real browser control using LangGraph, LangChain, and Playwright MCP.

![Python](https://img.shields.io/badge/Python-3.11+-blue)
![LangGraph](https://img.shields.io/badge/LangGraph-Agent-green)
![LangChain](https://img.shields.io/badge/LangChain-Framework-success)
![Playwright MCP](https://img.shields.io/badge/Playwright-MCP-orange)
![uv](https://img.shields.io/badge/Package_Manager-uv-purple)
![Status](https://img.shields.io/badge/Status-In_Progress-yellow)

---

# 🚀 Overview

**April** is an AI-powered browser automation agent that transforms natural language instructions into intelligent browser actions.

Instead of relying on hardcoded automation scripts, April reasons about a user's goal, plans the required steps, selects the appropriate tools, and executes them inside a live browser. By combining LLM reasoning with deterministic browser automation, April adapts to dynamic websites while maintaining transparent and inspectable execution.

---

# ✨ Features

* 🧠 Natural language browser automation
* 🌍 Real browser interaction
* 🔄 Multi-step reasoning loop
* 🛠 Dynamic tool selection
* 📄 Web scraping and data extraction
* 🖱 Click, type, scroll, and form filling
* 📸 Screenshot support
* 📊 Stateful execution with LangGraph
* 🤖 Compatible with local and cloud LLMs
* 🔍 Inspectable browser actions

---

# 🏗 Architecture

```text
               User Prompt
                    │
                    ▼
            ┌────────────────┐
            │      LLM       │
            │   Reasoning    │
            └────────────────┘
                    │
                    ▼
          LangGraph Agent Loop
     (Planning + Memory + State)
                    │
                    ▼
        LangChain Tool Binding
                    │
                    ▼
         Playwright MCP Server
                    │
                    ▼
           Live Browser Session
                    │
                    ▼
      Observe → Reason → Act → Repeat
```

---

# 🛠 Tech Stack

| Component          | Technology       |
| ------------------ | ---------------- |
| Language           | Python           |
| Agent Framework    | LangGraph        |
| LLM Integration    | LangChain        |
| Browser Automation | Playwright MCP   |
| Local Inference    | Ollama           |
| Cloud Models       | Gemini Flash     |
| Package Manager    | uv               |
| Development        | Jupyter Notebook |

---

# 📂 Project Structure

```text
April/
│
├── notebooks/
│   ├── development.ipynb
│   └── experiments.ipynb
│
├── src/
│   ├── agent.py
│   ├── graph.py
│   ├── browser.py
│   ├── tools.py
│   ├── prompts.py
│   ├── state.py
│   └── utils.py
│
├── assets/
├── screenshots/
├── pyproject.toml
├── uv.lock
└── README.md
```

---

# ⚙️ How It Works

1. The user provides a natural language instruction.
2. The LLM understands the task.
3. LangGraph creates an execution plan.
4. LangChain binds the available browser tools.
5. Playwright MCP performs browser actions.
6. Browser observations are returned to the agent.
7. The agent reasons about the next step.
8. The process repeats until the task is completed.

---

# 💬 Example

### User Prompt

```text
Find the cheapest flight from Chennai to Bangalore for tomorrow and tell me the price.
```

### Agent Execution

```text
Open Browser
      ↓
Navigate to Flight Website
      ↓
Fill Departure City
      ↓
Fill Destination
      ↓
Choose Date
      ↓
Search Flights
      ↓
Extract Results
      ↓
Return Cheapest Option
```

---

# 🧩 Supported Browser Actions

* Navigate to websites
* Click elements
* Fill forms
* Type text
* Scroll pages
* Upload files
* Download files
* Capture screenshots
* Extract page content
* Execute JavaScript
* Handle dialogs
* Monitor network requests

---

# 🤖 Supported Models

## Local Models

* Qwen2.5
* Hermes-3-Llama-3.1
* Llama 3
* Gemma
* DeepSeek

## Cloud Models

* Gemini Flash
* OpenAI GPT *(planned)*
* Claude *(planned)*

---

# 🚧 Current Progress

The project is currently focused on improving reliable autonomous browser interaction.

Current areas of research include:

* Reducing tool-call hallucinations
* Improving reasoning accuracy
* Managing Playwright MCP session lifecycle
* Persistent vs subprocess MCP sessions
* Browser state awareness
* Efficient context management
* Local model evaluation
* Comparing Qwen2.5, Hermes-3-Llama-3.1, and Gemini Flash for tool usage reliability

---

# 📈 Roadmap

## Phase 1

* ✅ LangGraph integration
* ✅ Playwright MCP integration
* ✅ Browser automation
* ✅ Local LLM support
* ✅ Tool binding

## Phase 2

* ⏳ Reflection loop
* ⏳ Better planning
* ⏳ Vision-enabled reasoning
* ⏳ Memory optimization
* ⏳ Improved browser understanding

## Phase 3

* ⏳ Multi-agent workflows
* ⏳ Authentication handling
* ⏳ Long-running tasks
* ⏳ RAG integration
* ⏳ Web dashboard
* ⏳ API support

---

# 💡 Why April?

Traditional browser automation relies on predefined scripts.

```text
Script
   ↓
Browser
```

While fast, scripts are brittle and often break when websites change.

April follows a different approach.

```text
Goal
   ↓
Reason
   ↓
Plan
   ↓
Act
   ↓
Observe
   ↓
Repeat
```

Instead of executing rigid scripts, April continuously reasons about the task and adapts its actions based on the current browser state, while keeping every browser interaction deterministic and inspectable.

---

# 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/Stevin2006/April.git
cd April
```

Install dependencies using **uv**:

```bash
uv sync
```

Run the project:

```bash
uv run python src/agent.py
```

Or launch Jupyter Notebook:

```bash
uv run jupyter notebook
```

---

# 📌 Future Improvements

* Voice interaction
* Computer Vision integration
* Multi-browser support
* Human-in-the-loop mode
* Persistent memory
* Autonomous task scheduling
* Self-reflection
* Smarter planning algorithms
* Parallel browser sessions

---

# 🤝 Contributing

Contributions, ideas, and feedback are welcome.

If you'd like to contribute:

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a Pull Request

---

# 📄 License

This project is licensed under the **MIT License**.

---

# 👨‍💻 Author

**Stevin SJ**

Computer Science student passionate about **Generative AI**, **Agentic AI**, **Browser Automation**, **Machine Learning**, and **Open Source**.

GitHub: **https://github.com/Stevin2006**

---

⭐ **If you found this project interesting, consider giving it a star!**
