# 🎓 Bailey's Course Creator

> A distributed multi-agent AI system that researches any topic and automatically generates a structured course — built with Google's Agent Development Kit (ADK) and deployed on Google Cloud Run.

**Built by Behlly Tamar** | Agentcon Nairobi 2026 | CS @ University of the People & Commerce @ Multimedia University of Kenya

🌍 **Live Demo:** https://course-creator-739047570899.us-central1.run.app

---

## What it does

Type any topic and Bailey's Course Creator will:

1. 🕵️ Research the topic using Google Search
2. ⚖️ Judge the quality — and retry if not good enough (up to 3 times)
3. ✍️ Build a beautifully structured course module automatically

No human needed. The agents talk to each other and self-correct until the output is great.

---

## Architecture

User sends a topic to the Orchestrator. The Orchestrator runs a Research Loop (max 3 times) where the Researcher searches Google, the Judge gives Pass or Fail feedback, and the Escalation Checker breaks the loop when the Judge says Pass. Once research passes, the Content Builder writes the final course.

### The 4 Agents

| Agent | Job | Port |
|---|---|---|
| 🕵️ Researcher | Searches Google for information | 8001 |
| ⚖️ Judge | Gives structured Pass or Fail feedback | 8002 |
| ✍️ Content Builder | Writes the final course module | 8003 |
| 🎻 Orchestrator | Manages the whole pipeline | 8004 |

### Key Concepts
- ADK (Agent Development Kit) — Google's framework for building AI agents
- A2A Protocol — Agents communicate with each other over HTTP like microservices
- LoopAgent — Retries research until quality passes
- SequentialAgent — Runs agents one after another in order
- Pydantic Schema — Forces the Judge to always return structured Pass/Fail output
- Cloud Run — Each agent deployed as an independent serverless container

---

## Quick Start (Local)

### Prerequisites
- Google Cloud account with billing enabled
- gcloud CLI installed
- uv Python package manager

### Steps

1. Clone the repo and enter the folder
2. Run: uv sync
3. Create a .env file with your GOOGLE_CLOUD_PROJECT, GOOGLE_CLOUD_LOCATION=us-central1, and GOOGLE_GENAI_USE_VERTEXAI=true
4. Run: source .env
5. Enable APIs: gcloud services enable run.googleapis.com artifactregistry.googleapis.com cloudbuild.googleapis.com aiplatform.googleapis.com compute.googleapis.com
6. Run: ./run_local.sh
7. Open http://localhost:8000

---

## Deploy to Google Cloud Run

Deploy each agent as a separate Cloud Run service:

- researcher from agents/researcher/
- judge from agents/judge/
- content-builder from agents/content_builder/
- orchestrator from agents/orchestrator/ (pass the URLs of the 3 agents above as env vars)
- course-creator from app/ (pass the orchestrator URL as AGENT_SERVER_URL)

---

## Tech Stack

- Google ADK — Multi-agent framework
- Gemini 2.5 Pro — AI model powering all agents
- Vertex AI — Google's AI platform
- Cloud Run — Serverless container deployment
- Python + FastAPI — Backend
- Pydantic — Structured data validation
- uv — Python package manager

---

## About the Builder

Built by Behlly Tamar — Computer Science student at University of the People and Commerce student at Multimedia University of Kenya, Aspire Leaders Program alumni, based in Nairobi, Kenya 🇰🇪

"I built this as a complete beginner at Agentcon Nairobi 2026. If I can do it, you can too."

---

## License

MIT License — feel free to build on top of this!
