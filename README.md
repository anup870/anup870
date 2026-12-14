### Hi, I'm Anup 👋

Software engineer in Hyderabad working on applied ML and GenAI. At Rugged Monitoring I build ML for condition monitoring of power equipment: models on industrial sensor data, a RAG assistant over internal docs, and LLM agents that test our web app for us.

I came into software from mechanical engineering, so I like problems where ML meets real hardware and messy data.

**Currently:** building agentic systems with LangGraph, and open to ML / GenAI engineering roles in Hyderabad or Bangalore.

---

#### 🔧 Featured

**[f1-chatbot](https://github.com/anup870/f1-chatbot)**: a fully local Formula 1 assistant. An intent router picks between SQL stats over 75 years of results, hybrid RAG (BM25 + vectors + RRF) with citations, and the OpenF1 live API. A small local LLM (Qwen 2.5 3B) ties it together, and its numbers are checked against the database so it can't make them up. Has a 57-case eval set and tests in CI.
`Python` `FastAPI` `llama.cpp` `ChromaDB` `sentence-transformers` `SQLite`

**[machine-health-copilot](https://github.com/anup870/machine-health-copilot)**: an agent that does a reliability engineer's first pass on vibration alarms. It pulls the trend, matches envelope-spectrum peaks to bearing defect frequencies, runs a fault classifier, searches the maintenance notes and drafts a work order that a human has to approve. Every number in its summary is checked against tool outputs. The end-to-end eval runs 80 random assets, scores 100% on standard and 85% on hard (early-stage faults, noisy sensors), and runs in CI.
`Python` `scikit-learn` `SciPy` `FastAPI` `tool-calling LLM agents` `Ollama`

**[mcp-support-agent](https://github.com/anup870/mcp-support-agent)**: a support agent that can issue refunds and cancel orders, but can't change anything without a human approving it. The tools live on an MCP server, and the LangGraph agent reads each tool's MCP annotations to decide what needs an `interrupt()` for approval. It's evaluated on 22 tasks (policy refusals, escalations, identity checks, prompt injection) by comparing the final database against gold actions, and reports pass^k.
`Python` `MCP` `LangGraph` `LangChain` `SQLite` `Ollama`

#### 💼 What I do at work (not open source)

- **RAG assistant** over internal technical docs with LangChain, Pinecone and HuggingFace embeddings, with metadata filtering so answers stay grounded
- **LLM test agent** that writes Playwright UI tests for our monitoring web app and repairs them when the UI changes
- **ML on sensor data**: CNNs and classical models (XGBoost, RF, SVM) for fault analysis and peak detection, deployed on Azure behind REST APIs
- **Firmware**: C++ (Ethernet / MQTT) for a next-gen analog input module

#### 🧰 Stack

**ML / GenAI:** PyTorch · TensorFlow · scikit-learn · LangChain · LangGraph · HuggingFace · Pinecone · ChromaDB · OpenAI API · llama.cpp
**Backend / infra:** Python · FastAPI · SQL (PostgreSQL, MySQL, SQLite) · Azure ML / Functions · AWS · Git
**Also:** C/C++ · JavaScript · React

#### 📫 Reach me

[LinkedIn](https://www.linkedin.com/in/anup-srivastav-b4a30a147/)
