# 🤖 Agentic AI Chatbot (LangChain + LangGraph)

An **Agentic AI Chatbot** built using **LangChain** and **LangGraph**, designed with a modular, graph-based architecture for reasoning, planning, tool usage, and stateful conversations.

This project follows a **clean, scalable folder structure** suitable for research, MVPs, and production-ready agentic systems.

---

## 🚀 Features

- 🧠 Agent-based reasoning and decision-making
- 🕸 LangGraph-powered stateful execution flow
- 🔗 LangChain for LLM orchestration
- 🛠 Extensible tool system
- 🧩 Modular nodes and graph design
- 💬 Conversation state management
- 🌐 Web-ready (UI & API support)

---

## 🏗 High-Level Architecture

### User
- ↓
- UI / API
- ↓
- LangGraph Execution Flow
- ├── Nodes (Reasoning, Tool Calls)
- ├── State Management
- └── LLM Invocation
- ↓
- Response



LangGraph manages **how the agent moves between nodes**, while LangChain handles **LLMs, prompts, and tools**.

---

## 📁 Project Structure

``` bash
CHATBOT_WEB/
├── src/
│ ├── langgraphagenticai/
│ │ ├── graph/ # LangGraph graph definitions
│ │ ├── LLMS/ # LLM configurations & wrappers
│ │ ├── nodes/ # Agent nodes (reasoning, decision, etc.)
│ │ ├── state/ # Shared agent state & schemas
│ │ ├── tools/ # Tool implementations
│ │ ├── ui/ # UI logic (optional web interface)
│ │ ├── init.py
│ │ └── main.py # Agent entry point
│ ├── init.py
│
├── app.py # Web / API entry point
├── requirements.txt
├── README.md
├── .gitignore

```


---

## 🧠 Core Concepts

### LangGraph
- Defines the **execution flow** of the agent
- Enables branching, looping, and conditional logic
- Maintains deterministic state transitions

### LangChain
- Manages LLM calls
- Handles prompts, memory, and tools
- Enables agent reasoning patterns

---

## 🧩 Key Modules

### `graph/`
Defines the LangGraph structure:
- Nodes
- Edges
- Entry & exit points

### `nodes/`
Contains agent logic such as:
- Reasoning nodes
- Tool decision nodes
- Response generation nodes

### `state/`
Defines:
- Agent state schema
- Conversation memory
- Intermediate results

### `LLMS/`
Responsible for:
- LLM initialization
- Model selection (OpenAI, Azure, etc.)
- Temperature & config control

### `tools/`
Custom tools such as:
- Web search
- Calculators
- Database queries
- RAG pipelines

---

## 🔧 Installation

### 1️⃣ Clone Repository
```bash
git clone https://github.com/DEVANSHRAJPOOT/Chatbot_web.git
cd CHATBOT_WEB

```

### 2️⃣ Create Virtual Environment
``` bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
```

### 3️⃣ Install Dependencies
``` bash
pip install -r requirements.txt
```

### 🔑 Environment Variables
``` bash
tavily_api_key= "To be placed on the streamlit web ui"
groq_api_key= "To be placed on the streamlit web ui"
```

### ▶️ Running the Application
Run Agent Directly

``` bash
python src/langgraphagenticai/main.py
```

### Run Web / API Server
``` bash
python app.py
```

### 📈 Future Enhancements

- Multi-agent collaboration

- RAG with vector databases

- Persistent memory

- Human-in-the-loop approval

- Observability with LangSmith

- Role-based agents (Planner, Executor, Critic)

### 🤝 Contributing

- Fork the repository

- Create a new branch

- Commit your changes

- Open a Pull Request

### 📄 License

- MIT License

### ⭐ Acknowledgements

- LangChain

- LangGraph

- OpenAI community

### Author
- Devansh Rajpoot  .  AI/ML Engineer . RAG chatbot specialist
