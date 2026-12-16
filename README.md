# ✈️ AI Travel Agent

A multi-agent travel planner. You describe a trip in plain language; a team of AI agents researches flights, hotels, weather and budget, drafts a day-by-day itinerary, and **waits for your approval** before writing the final plan. Don't like the draft? Send feedback and it revises.

**Live demo:** https://ai-travel-agent-981145428347.europe-west1.run.app

---

## What it does

- **Understands a free-text request** such as "10 days in Lisbon in May, mid budget, I like food and history".
- **Guardrails:** a supervisor agent checks that the request is a travel request and extracts the destination, dates and preferences. Off-topic requests are blocked with a clear message.
- **Specialist agents** (flight, hotel, weather, budget) gather their own data through MCP tools.
- **Itinerary agent** writes the day-by-day plan.
- **Human-in-the-loop:** the graph pauses with LangGraph `interrupt()`. You approve, or reject with feedback, and the itinerary agent revises in a loop.
- **Final plan** with a copy button and PDF download.
- **Persistent memory:** every step is checkpointed in PostgreSQL, so a thread can be resumed after a page reload.

## Architecture

```mermaid
flowchart LR
    U[User request] --> S[Supervisor + guardrails]
    S --> F[Flight agent]
    S --> H[Hotel agent]
    S --> W[Weather agent]
    S --> B[Budget agent]
    F --> I[Itinerary agent]
    H --> I
    W --> I
    B --> I
    I --> A{Human approval}
    A -- "revise with feedback" --> I
    A -- approve --> P[Final agent: full plan]
```

| Piece | Role |
|---|---|
| **LangGraph `StateGraph`** | Orchestrates supervisor → specialists → itinerary → approval → final, including the revision loop |
| **PostgreSQL checkpointer** | Stores graph state per `thread_id` (`PostgresSaver` with a connection pool) |
| **MCP tools** | Tavily (remote server) for web search, AviationStack (stdio) for flights, and a custom OpenWeather MCP server for forecasts |
| **Groq LLM** | `openai/gpt-oss-120b` with low reasoning effort, configurable by environment variable |
| **FastAPI** | JSON API with input validation, safe error handling and rate limits |
| **Vanilla JS frontend** | Single page: request form, live progress, review panel, plan view, PDF export |

## Tech stack

Python 3.13 · LangGraph · LangChain · Model Context Protocol (`langchain-mcp-adapters`) · Groq · FastAPI · PostgreSQL (`psycopg`) · HTML / CSS / JavaScript · Docker · Google Cloud Run · LangSmith (optional tracing)

## Project structure

```
ai-travel-agent/
├── app.py                        # FastAPI app: endpoints, validation, rate limiter
├── backend.py                    # LangGraph agents, graph, checkpointing, run/resume
├── llm_setup.py                  # Groq model setup
├── mcp_client.py                 # MCP client helpers (Tavily, AviationStack, weather)
├── custom_weather_mcp_server.py  # Custom OpenWeather MCP server
├── requirements.txt
├── Dockerfile
├── DEPLOY.md                     # Cloud Run deployment guide
├── env.yaml.example              # Template for Cloud Run environment variables
├── templates/
│   └── index.html
└── static/
    ├── style.css
    └── script.js
```

## API

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/travel` | Start a plan (`message`, `thread_id`). Returns the draft itinerary for review |
| `POST` | `/api/travel/approve` | Approve, or reject with `feedback`, for a thread waiting on review |
| `GET` | `/health` | Health check |

## Run it locally

**Requirements:** Python 3.13, a PostgreSQL database, and [`uv`](https://docs.astral.sh/uv/) (the AviationStack MCP server is started with `uvx`).

```bash
git clone https://github.com/manojmurali-ai/ai-travel-agent.git
cd ai-travel-agent

python -m venv venv
source venv/Scripts/activate        # Windows Git Bash; on macOS/Linux: source venv/bin/activate
pip install -r requirements.txt uv
```

Create a `.env` file next to `app.py`:

```env
GROQ_API_KEY=your_key
TAVILY_API_KEY=your_key
OPENWEATHER_API_KEY=your_key
DATABASE_URL=postgresql://user:password@host:5432/dbname?sslmode=require
```

Then start the app:

```bash
python app.py
```

Open http://127.0.0.1:8000.

### Environment variables

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `GROQ_API_KEY` | yes | – | LLM access |
| `TAVILY_API_KEY` | yes | – | Hotel and destination web search (MCP) |
| `OPENWEATHER_API_KEY` | yes | – | Weather and forecast (custom MCP server) |
| `DATABASE_URL` | yes | – | PostgreSQL for LangGraph checkpoints |
| `GROQ_MODEL` | no | `openai/gpt-oss-120b` | Model name |
| `GROQ_REASONING_EFFORT` | no | `low` | Applied to `gpt-oss` models |
| `AVIATIONSTACK_AIRPORT_SEARCH` | no | `false` | Airport lookups need a paid AviationStack plan |
| `AVIATION_STACK_API_KEY` | no | – | Only used when the switch above is `true` |
| `RATE_LIMIT_PER_IP_PER_HOUR` | no | `10` | Plans per IP per hour |
| `RATE_LIMIT_PER_DAY` | no | `40` | Plans per day, all users |

## Deploy

The app ships as a Docker image and runs on **Google Cloud Run**. The full step-by-step guide is in [DEPLOY.md](DEPLOY.md). In short:

```bash
gcloud run deploy ai-travel-agent --source . --region europe-west1 \
  --allow-unauthenticated --env-vars-file env.yaml \
  --memory 1Gi --cpu 1 --timeout 300 --concurrency 10 \
  --min-instances 0 --max-instances 1
```

`env.yaml` holds your secrets, stays on your machine, and is excluded from Git, Docker and Cloud Run uploads.

## Design decisions

- **Long itineraries stay complete.** Each agent gets a size-capped prompt, and the approved itinerary is inserted verbatim into the final plan by code, not rewritten by the model. This prevents long plans from being truncated.
- **Model errors stop the run.** Rate-limit or model-not-found errors from Groq return a clear 429 or 503. They don't silently pass the guardrail.
- **Safe errors.** Users see a short message and an error ID. Details go to the server logs only.
- **One MCP session per agent**, started with a minimal subprocess environment, so tool servers only see the variables they need.
- **Pinned dependencies and CDN scripts** for repeatable builds.

## Known limitations

- Groq's free tier limits daily tokens, which is why the app has per-IP and daily limits.
- Flight data on the free AviationStack plan has no airport search, so flight details are labelled as estimates.
- The rate limiter is in memory, so it assumes a single Cloud Run instance (`--max-instances 1`).
- The first request after idle can take several seconds (Cloud Run cold start).

## Author

**Manoj Murali** · M.Sc. Digital Engineering, Bauhaus-Universität Weimar
[LinkedIn](https://linkedin.com/in/manoj-murali-de) · [GitHub](https://github.com/manojmurali-ai)
