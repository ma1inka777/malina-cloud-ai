# ⚡ Deployable FastAPI + llama.cpp Qwen2.5-Coder-1.5B stack — Visual Workflow Guide

Welcome to your live **Deployable FastAPI + llama.cpp Qwen2.5-Coder-1.5B stack**! Everything inside this repository was automatically configured, pushed to GitHub, and launched inside **GitHub Codespaces**.

---

## 🗺️ How Your Cloud App Works (Visual Map)

```mermaid
flowchart LR
    You["👩‍💻 You (Browser / iPad)"] -->|"1. Send Message"| Waiter["🧑‍💼 FastAPI (main.py)\nPort 8000 Web UI"]
    Waiter -->|"2. Ask Internal Chef"| Chef["👨‍🍳 llama.cpp (llm)\nQwen2.5-Coder-1.5B-Instruct"]
    Chef <-->|"3. Reads AI Brain"| Pantry[("🗄️ model_cache\nSaved Model Volume")]
    Chef -->|"4. Streams Words Live"| Waiter
    Waiter ==>|"5. Live SSE Stream"| You
```

---

## 🍽️ The 4 Files in This Kitchen

| File | Kitchen Role | What It Does |
| :--- | :--- | :--- |
| **docker-compose.yml** | **The Manager** | Runs **Qwen2.5-Coder-1.5B-Instruct** on CPU (llama.cpp) and links it privately to FastAPI. |
| **Dockerfile** | **The Recipe Card** | Installs Python 3.11 and dependencies inside a clean Linux container. |
| **requirements.txt** | **The Grocery List** | Lists fastapi, uvicorn, and httpx. |
| **main.py** | **The Waiter & Menu** | Serves the live chat UI on **Port 8000** configured for **Deployable FastAPI + llama.cpp Qwen2.5-Coder-1.5B stack**. |