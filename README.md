<div align="center">

# Advance AI Engineering Course

**Production-grade Agentic AI engineering for 2027: LangChain · LangGraph · LangSmith · Production AI**

</div>

---

## Courses in This Repo

| Part 1: LangChain | Part 2: LangGraph | Part 3: Production AI |
|:---:|:---:|:---:|

**Recommended order:** start with LangChain, then LangGraph, then Production AI. LangChain covers tools, RAG, middleware, guardrails, memory and MCP. LangGraph goes deeper into state, workflows and multi-agent systems. Production AI takes those agents from prototype to production: observability, security, testing, reliability, cost control and monitoring.

## Learning Path

```text
Part 1: LangChain  →  Part 2: LangGraph  →  Part 3: Production AI  →  Coming next: Advanced MCP · Deployment
```

## Repository Structure

```text
Advance-AI-Engineering-Course/
├── langchain/                        # Part 1: code for the LangChain course
├── langgraph/                        # Part 2: code for the LangGraph course
├── production/                       # Part 3: code for the Production AI course
│   ├── 01-langsmith/                 # Observability & tracing
│   ├── 02-security-patters/          # Prompt injection, PII, LLM guards
│   ├── 03-testing/                   # Unit, integration, regression, LLM-as-a-Judge
│   ├── 04-error-handling-and-retry/  # Retries, circuit breaker, fallback chains
│   ├── 05-cost-optimization/         # Model routing, semantic caching, token budgeting
│   ├── 06-logging/                   # Structured logging
│   └── 07-monitoring/                # Latency, errors, token usage
├── .env.example                      # Template for your API keys
├── requirements.txt                  # Python dependencies
└── README.md
```

## Getting Started

**1. Clone the repo**

```bash
git clone https://github.com/SyedArhumHussain/Agentic-AI-Concept.git
cd Advance-AI-Engineering-Course
```

**2. Create a virtual environment**

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Add your API keys**

```bash
# Windows
copy .env.example .env

# macOS / Linux
cp .env.example .env
```

Open `.env` and fill in the keys listed there (the Production course also needs a LangSmith API key). Never commit your real `.env` file.

**5. Follow along**

Open the video, pick a chapter, and run the matching code from `langchain/`, `langgraph/` or `production/`. Stuck on an error? Leave a comment on the video with your code and the error message.

---

## Part 1: LangChain

Build tool-using agents with `create_agent()`, implement a complete RAG pipeline, control agents with middleware, human-in-the-loop approval and guardrails, add short-term and long-term memory with Postgres and Supabase, and connect agents to external services through MCP.


<details>
<summary><b>View all LangChain chapters</b></summary>

<br>

| # | Stage | Chapter | Watch |
|---|-------|---------|-------|
| 1 | Foundations | Introduction to Course | 
| 2 | Foundations | What is Agentic AI? | 
| 3 | Foundations | Getting Started with LangChain | 
| 4 | Build with LLMs | Tools in LangChain | 
| 5 | Knowledge (RAG) | What is RAG? | 
| 6 | Knowledge (RAG) | RAG Implementation | 
| 7 | Production Agents | Agents in LangChain |
| 8 | Production Agents | Middleware in LangChain | 
| 9 | Production Agents | Human-in-the-Loop (HITL) | 
| 10 | Production Agents | Guardrails in LangChain |
| 11 | Context & Integrations | Short-Term & Long-Term Memory (Postgres + Supabase) | 
| 12 | Context & Integrations | Runtime in LangChain | 
| 13 | Context & Integrations | Context Engineering | 
| 14 | Context & Integrations | Model Context Protocol (MCP) with LangChain | 

</details>

---

## Part 2: LangGraph

Start with LangGraph fundamentals and progress to advanced agent architectures, memory, parallel execution, human-in-the-loop workflows, Agentic RAG with ChromaDB, a multi-agent customer support system, and reliable production agents with guardrails, retries and fallbacks.

<details>
<summary><b>View all LangGraph chapters</b></summary>

<br>

| # | Stage | Chapter | Watch |
|---|-------|---------|-------|
| 1 | Foundations | Introduction to Course | 
| 2 | Foundations | Getting Started with LangGraph | 
| 3 | Foundations | MessageState & StateReducer | 
| 4 | Foundations | Tool Calling & ToolNode | 
| 5 | Advanced Workflows | Branching & Parallel Workflows | 
| 6 | State & Memory | Short-Term Memory | 
| 7 | State & Memory | Long-Term Memory | 
| 8 | State & Memory | Human-in-the-Loop, Interrupt & Resume | 
| 9 | State & Memory | Time Travel & State Inspection | 
| 10 | Advanced Workflows | Streaming in LangGraph | 
| 11 | Advanced Workflows | Subgraphs | 
| 12 | Advanced Workflows | Send API (Map-Reduce) & Dynamic Routing | 
| 13 | Agentic RAG | Agentic RAG Using ChromaDB | 
| 14 | Agent Architectures | Build ReAct Agent in LangGraph | 
| 15 | Agent Architectures | Build Planner-Executor Agent (Research Agent) | 
| 16 | Multi-Agent Systems | Build Multi-Agent Customer Support System | 
| 17 | Production Agents | Reflection & Evaluator-Optimizer Architecture | 
| 18 | Multi-Agent Systems | Agent Handoffs in LangGraph |
| 19 | Production Agents | Safe Agent Execution & Guardrails | 
| 20 | Production Agents | Retries, Error Handling & Fallback in LangGraph | 

</details>

---

## Part 3: Production AI Engineering

Your AI agent works in the demo. Will it survive production? Learn to secure, test and scale production AI agents with LangGraph, LangSmith and ChromaDB: trace and debug LLM apps, defend against prompt injection and PII leaks, test with LLM-as-a-Judge and evaluation datasets, build reliable agents with retries, circuit breakers and fallback chains, control cost with model routing, semantic caching and token budgets, and monitor requests, errors, latency and token usage.

<details>
<summary><b>View all Production AI chapters</b></summary>

<br>

| # | Stage | Chapter | Watch |
|---|-------|---------|-------|
| 1 | Observability | Introduction | 
| 2 | Observability | What is Observability |
| 3 | Observability | Setup LangSmith | 
| 4 | AI Security | Prompt Injection & PII | 
| 5 | AI Security | Defense in Depth: Input Sanitization, PII Detection & LLM Guard |
| 6 | AI Security | Production Considerations for LLM Security | 
| 7 | Testing | Testing LLM Apps: Unit, Integration, Regression & LLM-as-a-Judge | 
| 8 | Reliability | Error Handling & Retry Mechanisms | 
| 9 | Reliability | Circuit Breaker Pattern | 
| 10 | Reliability | Fallback Chain for LLMs | 
| 11 | Cost Control | Cost Optimization: Model Routing | 
| 12 | Cost Control | Semantic Caching with ChromaDB | 
| 13 | Cost Control | Token Budgeting | 
| 14 | Monitoring | Monitoring & Logging | 

</details>

---

## Who This Is For

Developers with Python basics who want to move from simple LLM apps to production-grade agents: aspiring AI Engineers, Python developers, Machine Learning Engineers, Generative AI developers, and anyone preparing for AI engineering roles.

## Coming Next

- Advanced MCP (Model Context Protocol)
- Deployment

Subscribe to get notified when new parts are released.
