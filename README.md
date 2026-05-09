# 🗺 Travel Bucket List Agent

A conversational AI agent that helps you manage your personal travel bucket list. Built with LangGraph and powered by Groq (free tier).

**Course:** AI Agents · TSU · 2026  
**Author:** _Zaza Dongadze_

---

## What it does

- **Add / remove / mark destinations as visited** — the agent confirms before any destructive action
- **Look up country facts** — capital, languages, currencies, population via REST Countries API
- **Fetch live weather** — current conditions for any city via Open-Meteo API
- **Multi-turn memory** — remembers context across a conversation using LangGraph checkpointing
- **Structured output** — returns destination summaries as typed Pydantic objects

---

## External services used

| Service | Auth | Purpose |
|---|---|---|
| [REST Countries API](https://restcountries.com) | None | Country facts |
| [Open-Meteo API](https://open-meteo.com) | None | Live weather |

No paid APIs. No OAuth. Just a free Groq key.

---

## Setup (under 10 minutes)

### 1. Clone the repo

```bash
git clone https://github.com/donga-93/travel-bucket-list-agent
cd travel-bucket-list-agent
```

### 2. Install dependencies

```bash
pip install langgraph langchain-groq langchain-community langchain-core requests pydantic
```

Requires **Python 3.10+**.

### 3. Get a free Groq API key

1. Go to [console.groq.com](https://console.groq.com)
2. Sign up with Google
3. Click **API Keys** → **Create API key**
4. Copy the key (starts with `gsk_...`)

### 4. Add your key to the notebook

Open `AI Agents Final Project - Zaza Dongadze.ipynb` and find cell 2:

```python
os.environ["GROQ_API_KEY"] = "gsk_..."  # paste your key here
```

### 5. Run the notebook

Open in VS Code (with the Jupyter extension) or JupyterLab:

```bash
jupyter notebook AI Agents Final Project - Zaza Dongadze.ipynb
```

Click **Run All**. All 19 sections will execute top to bottom.

---

## Project structure

```
.
├── AI Agents Final Project - Zaza Dongadze.ipynb   # main notebook — all code, tests, eval table
└── README.md             # this file
```

---

## Graph architecture

```
START → agent → tools → agent → END
              ↓
        human_approval      ← interrupt() pauses here
              ↓
        execute_or_skip     ← runs or cancels based on yes/no
              ↓
            agent → END
```

**Nodes:**
- `agent` — LLM with tools bound (Groq llama-3.1-8b-instant)
- `tools` — executes safe tool calls automatically
- `human_approval` — pauses with `interrupt()` for destructive actions
- `execute_or_skip` — runs or cancels based on human answer

**State schema:** `messages`, `pending_action`, `pending_args`

---

## Tools

| Tool | Type | Description |
|---|---|---|
| `list_bucket_list` | Custom Python | Show all destinations |
| `add_destination` | Custom Python | Add a new destination |
| `mark_visited` | Custom Python | Mark destination as visited |
| `remove_destination` | Custom Python ⚠ | Remove destination (requires approval) |
| `get_country_info` | REST Countries API | Capital, languages, currencies |
| `get_weather` | Open-Meteo API | Current weather for any city |

---

## Example queries

```
"Show me my travel bucket list."
"Add Japan to my list and tell me about it."
"Add Brazil and Portugal to my bucket list."
"What's the weather in Lisbon?"
"Add Georgia to my list, then mark it as visited."
"Remove Iceland from my bucket list."   ← triggers human approval
```

---

## Evaluation

| # | Query | Expected | Pass? | Notes |
|---|-------|----------|-------|-------|
| 1 | Show bucket list | Empty list message | ✅ | Correct tool call |
| 2 | Add Japan + tell me about it | Adds Japan, returns facts + weather | ✅ | Chained tool calls |
| 3 | Multi-turn: add 2 countries, ask weather | Remembers context, returns weather | ✅ | Checkpointer works |
| 4 | Add Georgia, mark visited | Adds + marks in one turn | ✅ | Sequential tool calls |
| 5 | Structured summary for Japan | Valid DestinationSummary Pydantic object | ✅ | All 6 fields populated |
| 6 | Remove Iceland — approved | Destination removed | ✅ | interrupt/resume correct |
| 7 | Remove New Zealand — denied | Destination kept, cancellation confirmed | ✅ | Cancel path correct |

**Success rate: 7/7 · Cost: $0.00 (Groq free tier)**
