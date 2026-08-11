# Anime Recommendation Agent 🎌

A prompt-engineered LLM agent that recommends anime based on your mood/vibe — powered by Groq (Llama 3.3) and wrapped in a FastAPI backend.

## What it does

Tell it your vibe (e.g. "dark and morally grey"), and it recommends 3-5 anime that match — with reasoning and a vibe tag for each. Leans towards dark, psychological, morally complex stories (think Attack on Titan / One Piece level plot depth).

## Tech Stack

- **LLM:** Groq API (llama-3.3-70b-versatile)
- **Backend:** FastAPI
- **Server:** Uvicorn
- **Tunneling (dev):** ngrok

## How it works

1. User sends a mood/vibe as a query param to `/recommend`
2. The system prompt (agent's "taste") + user's mood get sent to Groq
3. LLM returns 3-5 tailored anime recs with reasoning

## API Usage

```
GET /recommend?mood=dark and morally grey
```

**Response:**
```json
{
  "recommendations": "..."
}
```

## Setup

1. Install dependencies:
```bash
pip install groq fastapi uvicorn
```

2. Add your Groq API key:
```python
client = Groq(api_key="YOUR_API_KEY_HERE")
```

3. Run the server:
```bash
uvicorn main:app --port 8000
```

## Notes

- Built as part of an Agentic AI internship project
- Core focus: prompt engineering + LLM function calling, wrapped in a FastAPI structure
