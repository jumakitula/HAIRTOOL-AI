# HAIRTOOL AI

![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=flat-square&logo=node.js&logoColor=white)
![Groq](https://img.shields.io/badge/LLM-Groq%20Llama%203.1-F55036?style=flat-square)
![HTML5](https://img.shields.io/badge/Frontend-HTML5%20%2F%20JS-E34F26?style=flat-square&logo=html5&logoColor=white)

Clinical hair and follicle intelligence application combining client-side vision metrics with **Groq (`llama-3.1-8b-instant`)** clinical reasoning to generate recovery scores, risk levels, and protocol adjustments.

> Finalist at the **Taiwan Best AI Awards 2026**.

## Architecture

```text
Frontend (frontend/index.html)
   │  Vision-derived metrics (density, variance, miniaturization, inflammation)
   ▼
Express API (backend/server.js)
   │  Structured JSON clinical reasoning + chat context
   ▼
Groq SDK (llama-3.1-8b-instant)
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/vision/analyze` | Evaluates scan metrics via Groq and updates user trajectory |
| `POST` | `/api/chat` | Conversational hair-care assistant grounded in latest scan metrics |
| `GET` | `/api/user/profile` | Returns current profile, history, and alerts |
| `POST` | `/api/user/reset` | Clears scan history and alerts |

## Setup & Run Locally

```bash
cd backend
npm install
cp .env.example .env   # add your GROQ_API_KEY
npm start              # serves API + frontend on http://localhost:3001
```
