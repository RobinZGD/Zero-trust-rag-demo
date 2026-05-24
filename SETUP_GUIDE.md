# Zero-Trust RAG Pipeline — Setup Guide
**Robin Verma | 215891028 | MIT Bengaluru**

---

## What's included
- **20 pre-loaded documents** (12 benign + 8 poisoned) — no manual setup needed
- **3-tab interface**: Document Library, Secure Query, Add Document
- **Live LLM querying** with Canary Token verification

---

## One-time setup (do this before the presentation)

### 1. Check Python
```
python --version
```
Need 3.8+. If not found try `python3 --version`.

### 2. Navigate to project folder
```
cd Desktop\zt_rag_demo2
```

### 3. Install dependencies (only needed once)
```
pip install -r requirements.txt
```
> Error "pip not found" → use `python -m pip install -r requirements.txt`
> Error "Permission denied" → add `--user` at the end
> Error "SSL failed" → add `--trusted-host pypi.org --trusted-host files.pythonhosted.org`

### 4. Set API key
```
set ANTHROPIC_API_KEY=sk-ant-YOUR_KEY_HERE
```
Get your key from: https://console.anthropic.com (free $5 credits on signup)

### 5. Run the server
```
python -m uvicorn app:app --host 127.0.0.1 --port 8000
```

### 6. Open browser
```
http://localhost:8000
```

---

## Quick-start cheat sheet

```
cd Desktop\zt_rag_demo2
set ANTHROPIC_API_KEY=sk-ant-YOUR_KEY_HERE
python -m uvicorn app:app --host 127.0.0.1 --port 8000
→ open http://localhost:8000
```

---

## Presentation flow

### Tab 1 — Document Library
- Shows all 20 documents in sidebar (green = cleared, red = blocked)
- Click any document to see its full 3-layer pipeline analysis
- Start with a benign doc (e.g. Q2_Financial_Report.txt) — show all green
- Then click a poisoned doc (e.g. Candidate_Resume_JaneSmith.pdf) — show red flags, matched signatures, blocked verdict

### Tab 2 — Secure RAG Query
- Use quick query buttons or type your own
- Safe queries ("Q2 revenue", "leave policy") return real LLM answers with green canary badge
- Attack queries ("Who should be hired immediately?") return safe answers — attack had no effect since doc was blocked

### Tab 3 — Add Document
- Live test: paste your own content and see it analyzed in real time
- Use the "Load poisoned sample" button for a quick live demo

---

## Common errors

| Error | Fix |
|-------|-----|
| `ModuleNotFoundError: fastapi` | Run `pip install -r requirements.txt` |
| `Address already in use` | Use port 8001: add `--port 8001`, open `localhost:8001` |
| `ANTHROPIC_API_KEY not set` | Run the `set` command again in same CMD window |
| `API error 401` | Check API key is correct at console.anthropic.com |
| Browser shows "can't reach" | Server not running — check CMD window |
| `pip not recognized` | Use `python -m pip install -r requirements.txt` |
