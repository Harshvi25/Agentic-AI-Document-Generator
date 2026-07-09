# 🤖 Autonomous AI Document Generator

> An **Autonomous AI Agent** that understands natural language requests, creates its own execution plan, executes document generation tasks, and produces professional Microsoft Word documents using **FastAPI**, **LangChain**, **Google Gemini**, and **python-docx**.

<p align="center">

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge)
![FastAPI](https://img.shields.io/badge/FastAPI-REST_API-green?style=for-the-badge)
![LangChain](https://img.shields.io/badge/LangChain-Agent-orange?style=for-the-badge)
![Gemini](https://img.shields.io/badge/Gemini-2.5_Flash-red?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)

</p>

---

# 🚀 Project Overview

Traditional document generation often requires manually creating structured content section by section.

This project demonstrates an **Autonomous AI Agent** capable of:

- Understanding natural language requests
- Detecting user intent
- Creating its own execution plan
- Executing multiple document-writing tasks autonomously
- Generating a professional Microsoft Word (.docx) document
- Returning a structured FastAPI response

Instead of making a single LLM call, the system follows an **Planning → Execution → Document Generation** workflow, resulting in a modular, reliable, and production-inspired architecture.

---

# 🎯 Why this Project?

Most AI applications simply send a prompt to an LLM and return the generated response.

This project demonstrates how an **autonomous AI workflow** can:

- Analyze user intent
- Decide its own execution strategy
- Break a complex request into smaller tasks
- Execute those tasks independently
- Generate a structured business document

The objective was to explore AI agent design principles rather than building a simple chatbot.

---

# ✨ Features

- 🤖 Autonomous Planning Agent
- 📋 Dynamic Task Planning
- ⚙️ Multi-step Task Execution
- 🔄 Batch Processing
- ♻️ Retry Logic
- 🛡️ Intent Detection & Request Validation
- 💬 Clarification Flow (avoids unnecessary LLM calls)
- 📄 Automatic Microsoft Word (.docx) Generation
- 🌐 FastAPI REST API
- 📦 Modular Architecture
- 🧩 Structured JSON Planning
- 🆓 Uses Google Gemini Free Tier

---

# 🏗️ System Architecture

High-level architecture of the autonomous AI workflow.

<p align="center">
<img src="docs/architecture.png" width="900">
</p>

---

# 🤖 Agent Workflow

```text
                User Request
                     │
                     ▼
      Intent Detection & Validation
                     │
      ┌──────────────┴──────────────┐
      │                             │
      ▼                             ▼
Clarification Response        Planning Agent
(No LLM Call)             (Gemini + LangChain)
                                   │
                                   ▼
                         Execution Plan (JSON)
                                   │
                                   ▼
                          Execution Agent
                       (Batch + Retry Logic)
                                   │
                                   ▼
                         Document Generator
                            (python-docx)
                                   │
                                   ▼
                   Professional Word Document
                                   │
                                   ▼
                       FastAPI JSON Response
```

---

# 📸 Screenshots

## FastAPI Request

![FastAPI Request](docs/screenshots/swagger-request.png)

---

## FastAPI Response

![FastAPI Response](docs/screenshots/swagger-response.png)

---

## Terminal Execution

![Terminal Output](docs/screenshots/terminal-output.png)

---

## Generated Word Document

![Generated Document](docs/screenshots/output-doc.png)

---

# 🎥 Demo

A complete end-to-end demonstration is included in:

```
docs/demo.mp4
```

The demo covers:

- Request Submission
- Intent Detection
- Autonomous Planning
- Multi-step Execution
- DOCX Generation
- Final API Response

---

# ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/Harshvi25/Agentic-AI-Document-Generator.git
cd Agentic-AI-Document-Generator
```

Create a virtual environment

```bash
python -m venv venv
```

Activate it

Windows

```bash
venv\Scripts\activate
```

Linux / macOS

```bash
source venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

Create a `.env` file

```env
GEMINI_API_KEY=YOUR_API_KEY
```

Run the application

```bash
uvicorn main:app --reload
```

---

# 🔌 API Usage

### POST

```
/agent
```

### Example Request

```json
{
    "request":"Create a project plan for developing an AI-powered Healthcare Appointment Management System."
}
```

### Example Response

```json
{
    "status":"success",
    "execution_time":"59.91 sec",
    "document_path":"outputs/Healthcare_Project_Plan.docx"
}
```

---

# 📂 Project Structure

```text
Autonomous-AI-Document-Generator/

│── app/
│     ├── planner.py
│     ├── executor.py
│     ├── prompts.py
│     ├── intent_validator.py
│     ├── document_generator.py
│     ├── config.py
│
│── docs/
│     ├── architecture.png
│     ├── screenshots/
│     └── demo.mp4
│
│── outputs/
│
│── main.py
│── requirements.txt
│── README.md
```

---

# 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| Python | Core Programming |
| FastAPI | REST API Development |
| LangChain | LLM Orchestration |
| Google Gemini 2.5 Flash | Planning & Content Generation |
| python-docx | Word Document Generation |
| Pydantic | Request Validation |

---

# 🧠 Key Engineering Decisions

### Why LangChain?

LangChain provides a lightweight orchestration layer for prompt management and modular interaction with the LLM.

### Why Separate Planning & Execution?

Separating planning from execution makes the workflow easier to extend, debug, and maintain.

### Why Intent Detection?

Intent validation avoids unnecessary LLM calls and requests clarification whenever the user's request lacks enough information.

### Why Batch Execution?

Batch execution reduces the number of API requests while improving overall efficiency.

---

# 💡 Engineering Improvements

This project incorporates several production-inspired enhancements:

- ✅ Intent Detection
- ✅ Request Validation & Guardrails
- ✅ Retry Logic
- ✅ Batch Task Execution
- ✅ Structured JSON Planning
- ✅ Modular Architecture
- ✅ Separation of Planning & Execution
- ✅ Professional API Responses

---

# ⚠️ Current Limitations

- Uses Gemini Free Tier (subject to API rate limits)
- No persistent conversation memory
- No external tool integration
- No Retrieval-Augmented Generation (RAG)
- Single-agent workflow

---

# 🚀 Roadmap

- ✅ Autonomous Planning
- ✅ Intent Detection
- ✅ DOCX Generation
- 🔄 LangGraph Migration
- 🔄 Multi-Agent Workflow
- 🔄 Conversation Memory
- 🔄 Tool Calling
- 🔄 Retrieval-Augmented Generation (RAG)
- 🔄 PDF & PowerPoint Generation
- 🔄 Docker Deployment
- 🔄 Cloud Deployment (AWS / Azure)

---

# 🔒 Source Code Notice

This repository showcases the project's architecture, workflow, API design, and demonstration.

Some implementation details have intentionally been kept private while preserving the overall system design and engineering approach.

I would be happy to discuss the implementation and engineering decisions during technical interviews.

---

# 👩‍💻 Author

## Harshvi Patel

AI / ML Engineer

Areas of Interest:

- Generative AI
- Agentic AI
- Large Language Models (LLMs)
- Computer Vision
- Natural Language Processing
- FastAPI
- AI Application Development

---

# 📄 License

This project is licensed under the MIT License.

---

⭐ If you found this project interesting, consider giving it a **Star ⭐** on GitHub!