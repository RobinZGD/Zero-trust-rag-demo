# Zero-Trust RAG Pipeline
**Robin Verma | 215891028 | MIT Bengaluru**

A Zero-Trust Sanitization Pipeline to defend RAG systems against 
Indirect Prompt Injection attacks.

## Stack
- Python + FastAPI
- OpenAI GPT-4o-mini
- Vanilla HTML/CSS/JS

## Run
pip install -r requirements.txt
set OPENAI_API_KEY=your_key_here
python -m uvicorn app:app --host 127.0.0.1 --port 8000
