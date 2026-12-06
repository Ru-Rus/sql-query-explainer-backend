# AI SQL Query Explainer — Backend

[![CI](https://github.com/Ru-Rus/sql-query-explainer-backend/actions/workflows/ci.yml/badge.svg)](https://github.com/Ru-Rus/sql-query-explainer-backend/actions/workflows/ci.yml)
[![Python 3.13](https://img.shields.io/badge/Python-3.13-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-ASGI-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Google Gemini](https://img.shields.io/badge/AI-Google%20Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![pytest](https://img.shields.io/badge/Tests-pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)](https://docs.pytest.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=flat-square)](./LICENSE)
[![Case Study](https://img.shields.io/badge/Portfolio-Case%20Study-4F46E5?style=flat-square&logo=googlechrome&logoColor=white)](https://portfolio-2026-pi-green.vercel.app/projects/sql-query-explainer)

A FastAPI backend that validates SQL queries with heuristic/AST guards, enforces persistent per-IP rate limits, and returns structured AI-powered analysis via Google Gemini.

> **Companion Repository:** Pairs with [`sql-query-explainer-frontend`](https://github.com/Ru-Rus/sql-query-explainer-frontend) (React 19 + TypeScript + CodeMirror).

## Request Pipeline

```mermaid
flowchart LR
  Client["Frontend / API Client"] -->|POST /api/explain| RL["slowapi Rate Limiter\n(10 req/day per IP)"]
  RL -->|429 if exceeded| Client
  RL --> Val["SQL Validator\n(Keywords, Single-Statement, Length)"]
  Val -->|400 if invalid| Client
  Val --> Gemini["Google Gemini API"]
  Gemini -->|Structured JSON| Client
```

## Tech Stack

- **Python 3.13**
- **FastAPI** — API framework
- **Uvicorn** — ASGI server
- **Google Gemini** (`google-genai`, model `gemini-3.8-flash`) — AI analysis
- **slowapi** — rate limiting (10 requests/day per IP, file-backed persistent storage)
- **python-dotenv** — env var loading

## Endpoints

### `POST /api/explain`
Accepts a SQL query and returns structured analysis.

Request:
```json
{ "query": "SELECT * FROM Orders WHERE Status = 'Pending';" }
```

Response:
```json
{
  "explanation": "...",
  "performance_issues": ["..."],
  "erd_description": "...",
  "optimizations": ["..."]
}
```

Errors:
- `400` — failed SQL validation (no keyword, multi-statement, too long)
- `429` — rate limit exceeded (10/day per IP)
- `502` — Gemini call failed or returned invalid JSON

### `GET /health`
Returns `{"status": "ok"}`.

### `GET /`
Returns API running confirmation.

## Project Structure

## Setup

```bash
python -m venv venv
source venv/Scripts/activate
pip install -r requirements.txt
cp .env.example .env
# Fill in your GEMINI_API_KEY in .env
```

## Running

```bash
uvicorn app.main:app --reload --port 8000
```

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `GEMINI_API_KEY` | Yes | Gemini API key from https://aistudio.google.com/ |
| `ALLOWED_ORIGINS` | No | Comma-separated frontend URLs. Defaults to `http://localhost:5173` |

## Running Tests

```bash
python -m pytest -v