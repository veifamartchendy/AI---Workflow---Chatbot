[Uploading README_AI_Workflow_Chatbot.md…]()
# 🤖 AI-Powered Chatbot Workflow Automation

> An automated chatbot pipeline built with no-code/low-code AI tools — integrating multi-LLM routing, real-time web search, and workflow automation into a single functional system.

---

## 📌 Project Overview

This project was developed as part of the **BNSP Artificial Intelligence Certification** training program (2025). The goal was to explore how modern AI tools can be composed together into an automated, intelligent workflow — without traditional software engineering.

The result is a chatbot pipeline capable of:
- Receiving user queries
- Routing them through a Large Language Model (LLM) via OpenRouter
- Enriching responses with real-time web search via Tavily
- Automating the full flow end-to-end via n8n

---

## 🛠️ Tech Stack

| Tool | Role |
|------|------|
| **n8n** | Workflow automation & pipeline orchestration |
| **OpenRouter** | Multi-LLM API gateway (routes to GPT-4, Claude, etc.) |
| **Tavily** | Real-time AI-optimized web search API |
| **Lovable** | AI-assisted web app prototyping & deployment |

---

## 🏗️ Architecture

```
User Input
    │
    ▼
 n8n Workflow
    │
    ├──► Tavily API  ──► Real-time Search Results
    │                            │
    └──► OpenRouter API ◄────────┘
              │
              ▼
        LLM Response
              │
              ▼
        Final Output (Chatbot Reply)
```

---

## ⚙️ How It Works

1. **Trigger** — A user sends a message/query to the chatbot
2. **Search** — Tavily searches the web in real-time for relevant, up-to-date context
3. **LLM Routing** — OpenRouter selects and routes the enriched prompt to the best available LLM
4. **Response** — The final answer is returned to the user via the n8n-orchestrated pipeline
5. **App Interface** — Lovable was used to prototype a simple front-end web app interface

---

## 📂 Repository Structure

```
📁 ai-workflow-chatbot
├── 📄 workflow.json          # n8n workflow export — importable directly into n8n
├── 📁 screenshots/           # Visual documentation of the workflow & output
│   ├── n8n-pipeline.png
│   ├── chatbot-output.png
│   └── lovable-app.png
└── 📄 README.md
```

---

## 🚀 How to Run

### Prerequisites
- [n8n](https://n8n.io/) (self-hosted or cloud)
- OpenRouter API Key → [openrouter.ai](https://openrouter.ai)
- Tavily API Key → [tavily.com](https://tavily.com)

### Steps
1. Clone this repository
   ```bash
   git clone https://github.com/veifamartchendy/ai-workflow-chatbot.git
   ```
2. Import `workflow.json` into your n8n instance
   - Open n8n → Workflows → Import from File
3. Add your API keys in n8n credentials:
   - `OPENROUTER_API_KEY`
   - `TAVILY_API_KEY`
4. Activate the workflow and test!

---

## 💡 Key Learnings

- Hands-on experience with **agentic AI architecture** — chaining multiple AI services into one pipeline
- Understanding of **LLM API routing** and how to select models based on task requirements
- Practical exposure to **workflow automation** patterns used in enterprise AI deployments
- Rapid app prototyping using **AI-assisted development** (Lovable)

---

## 👩‍💻 Author

**Veifa Martchendy Fridityani Putri**
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://linkedin.com/in/veifamartchendy)

> *Built during BNSP AI Certification — 2025*
