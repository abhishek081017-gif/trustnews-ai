# TrustNews AI — Evidence Intelligence Platform

> **"Don't just trust an AI verdict. Investigate the evidence behind it."**

[![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://python.org)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla%20ES6+-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

TrustNews AI is a modern, evidence-first web application engineered to investigate digital headlines, viral social media messages, WhatsApp rumors, pasted news articles, and public URLs. Rather than returning an ungrounded binary judgment, TrustNews AI cross-examines claims against real-time retrieved web evidence, categorizes sources into verifiable tiers, and partitions evidence into supporting and contradicting proof.

---

## Key Features

- **Strict Anti-Hallucination Pipeline**: The AI is forbidden from fabricating URLs, citations, dates, or quotes. Only live retrieved links from Tavily or Brave Search are cited. If evidence is absent or ambiguous, the engine defaults to `UNVERIFIED`.
- **Domain Tier Classification**: Automatically classifies domains into:
  - 🏛️ *Official Source* (`.gov.in`, `.gov`, `.nic.in`, `who.int`, `isro.gov.in`, `rbi.org.in`, etc.)
  - 🎓 *Peer-Reviewed / Academic* (`pubmed.ncbi.nlm.nih.gov`, `.edu`, `.ac.in`, etc.)
  - 📰 *Reputable Independent Reporting* (`reuters.com`, `apnews.com`, `thehindu.com`, etc.)
  - 🌐 *General Web Source*
- **SSRF Defense Architecture**: Safe URL fetcher validates target hostnames against DNS, blocking private IP ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `127.0.0.0/8`, `0.0.0.0`, `169.254.0.0/16`, and IPv6 loopbacks).
- **Dual-Mode AI Connectors**: Pluggable backend support for **Google Gemini** (`gemini-2.5-flash`), **Groq** (`llama-3.3-70b-versatile`), and **OpenAI** (`gpt-4o-mini`).
- **Reliable Sources Directory**: Curated, filterable directory of 15+ accredited portals (PIB Fact Check, WHO, IMD, ISRO, RBI, ECI, Reuters, etc.).
- **Zero Frontend Key Exposure**: Frontend never asks for or stores API keys in `localStorage`. All secrets reside strictly in backend environment variables.
- **Client-Side Privacy**: Investigation history and KPI counters are stored strictly in your local browser sandbox (`localStorage`).
- **Modern Responsive SaaS UI**: Dark Navy (`#0a0f1d`) and Clean Light mode toggle, atomic claim breakdowns, and exportable JSON reports.

---

## Repository Structure

```
trustnews-ai/
├── frontend/                  # Pure static HTML/CSS/JS (100% compatible with GitHub Pages)
│   ├── index.html             # Semantic Single-Page Application (7 views, drawer, modals)
│   ├── styles.css             # Polished SaaS design system (Inter + JetBrains Mono)
│   ├── app.js                 # Modular SPA controller (StorageService, XSS defense, RAG client)
│   └── assets/
│       └── logo.svg           # High-resolution vector emblem
├── backend/                   # Lightweight Python FastAPI server (Deployable on Render/Railway)
│   ├── main.py                # FastAPI app, SSRF check, Rate Limiter, Search RAG, LLMs
│   ├── requirements.txt       # Minimal dependencies (fastapi, uvicorn, httpx, python-dotenv, pydantic)
│   └── .env.example           # Environment template for AI and Search keys
├── .gitignore                 # Excludes .env, __pycache__, venv, logs
└── README.md                  # Comprehensive setup and deployment manual
```

---

## Quickstart (Run Locally in 2 Commands)

### 1. Start the Backend Server

```bash
# Navigate to the backend directory
cd backend

# Create and activate a virtual environment (optional but recommended)
python -m venv venv
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Configure your API keys (copy template)
cp .env.example .env
```

Open `.env` in any text editor and add at least one AI key and one Search key:
```env
GEMINI_API_KEY=your_gemini_key_here
TAVILY_API_KEY=your_tavily_key_here
```
> **Tip:** You can obtain a free Gemini API key at [Google AI Studio](https://aistudio.google.com/) and a free Tavily Search key at [Tavily](https://tavily.com/).

Launch the server:
```bash
uvicorn main:app --reload
```
The backend API is now running at `http://127.0.0.1:8000`. You can visit `http://127.0.0.1:8000/api/health` to confirm its health.

### 2. Open the Frontend

Simply double-click or open `frontend/index.html` in your favorite web browser (Chrome, Edge, Firefox, Safari).

*Alternatively, serve it with Python:*
```bash
cd frontend
python -m http.server 3000
```
Then visit `http://127.0.0.1:3000`.

---

## Step-by-Step GitHub Push Guide

To push this entire repository directly to GitHub:

```bash
# 1. From the project root (trustnews-ai/)
git init
git add .
git commit -m "Initial commit: TrustNews AI — Evidence Intelligence Platform"

# 2. Link your GitHub repository
git branch -M main
git remote add origin https://github.com/<your-username>/trustnews-ai.git

# 3. Push to GitHub
git push -u origin main
```

---

## Production Deployment Guide (Free Tier)

### Step A: Deploy the Frontend on GitHub Pages (100% Free)

1. Open your repository on GitHub.
2. Go to **Settings** > **Pages** (under Code and automation).
3. Under **Build and deployment**:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main`
   - **Folder**: `/frontend` (or create a GitHub Actions workflow to publish `/frontend`).
4. Click **Save**. Your frontend will be live in ~60 seconds at:
   `https://<your-username>.github.io/trustnews-ai/`

*(If your repo root only allows `/root` or `/docs`, simply copy `frontend/` files into `/docs` or keep `index.html` at root).*

---

### Step B: Deploy the Backend on Render (100% Free)

1. Create a free account at [Render.com](https://render.com/).
2. Click **New +** > **Web Service**.
3. Connect your GitHub repository (`trustnews-ai`).
4. Configure the service settings:
   - **Name**: `trustnews-api`
   - **Root Directory**: `backend`
   - **Environment**: `Python 3`
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `uvicorn main:app --host 0.0.0.0 --port $PORT`
5. Under **Environment Variables**, add:
   - `GEMINI_API_KEY`: *(Your Google AI Studio key)*
   - `TAVILY_API_KEY`: *(Your Tavily search key)*
   - `ALLOWED_ORIGIN`: `https://<your-username>.github.io` (or `*`)
6. Click **Deploy Web Service**.
7. Once deployed, Render will provide a public HTTPS URL:
   `https://trustnews-api.onrender.com`

---

### Step C: Connect Frontend to Backend

1. Open your deployed GitHub Pages frontend URL.
2. Click **Settings** in the sidebar.
3. Paste your Render backend URL (`https://trustnews-api.onrender.com`) into the **Backend Server URL** input.
4. Click **Test Connection** (you should see a green "Backend: Online" toast).
5. Click **Save Settings**. Your full-stack platform is now live!

---

## API Reference

### 1. `GET /api/health`
Checks backend and provider connectivity without exposing credentials.

**Response:**
```json
{
  "ok": true,
  "service": "TrustNews AI Backend",
  "version": "1.0.0",
  "aiConfigured": true,
  "searchConfigured": true,
  "providers": { "gemini": true, "groq": false, "openai": false },
  "searchEngines": { "tavily": true, "brave": false }
}
```

### 2. `POST /api/analyze`
Submits a claim or article URL for live RAG verification.

**Request Body:**
```json
{
  "text": "ISRO's Chandrayaan-3 mission successfully landed on August 23, 2023.",
  "inputType": "text",
  "provider": "gemini",
  "verificationMode": "standard",
  "sourcePrioritization": "official_first",
  "detailLevel": "comprehensive"
}
```

**Response Body:**
```json
{
  "verdict": "VERIFIED",
  "confidence": "High confidence: Corroborated by official telemetry and press notices.",
  "claim": "ISRO Chandrayaan-3 Moon Landing",
  "summary": "...",
  "reasoning": "...",
  "claims": [ ... ],
  "supportingEvidence": [ ... ],
  "contradictingEvidence": [ ... ],
  "limitations": [ ... ],
  "sourceMode": "Live Web Search + AI Cross-Examination",
  "checkedAt": "2026-11-29T19:00:00Z"
}
```

---

## Security Safeguards

1. **SSRF Blocking**: Resolves IP addresses before issuing requests, rejecting loopback, multicast, link-local, and RFC1918 private subnets.
2. **Rate Limiting**: In-memory sliding-window limiter blocks abuse exceeding 15 requests/minute per IP address.
3. **HTML Sanitization**: All dynamic strings rendered in the UI pass through strict HTML entity encoding.
4. **Zero Key Storage**: The client app never requests, stores, or transmits API keys through the browser.

---

## License

Distributed under the MIT License. See `LICENSE` for details.
