# 🗓 A2A Meeting Scheduler — Multi-Agent System

A Python-based Agent-to-Agent (A2A) architecture where 4 Friend Agents collect availability and a Coordinator Agent finds a common meeting time.

---

## 📁 File Structure

```
a2a_meeting_scheduler/
├── agents.py          # Core: all agent classes + LLM abstraction + demo mode
├── interactive.py     # Interactive CLI: real user input for each friend
├── requirements.txt   # Python dependencies
└── memory/            # Auto-created: JSON memory files per agent
```

---

## 🚀 Quick Start

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Set environment variables
```bash
# For OpenAI (default)
export MODEL_PROVIDER=openai
export OPENAI_API_KEY=sk-...

# For Ollama (local)
export MODEL_PROVIDER=ollama
export OLLAMA_BASE_URL=http://localhost:11434  # default
```

### 3. Run (demo mode — simulated responses)
```bash
python agents.py
```

### 4. Run (interactive mode — real user input)
```bash
python interactive.py
```

---

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────┐
│                    Message Bus (A2A)                │
│                                                     │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────┐│
│  │  Alice   │  │   Bob    │  │ Charlie  │  │Diana ││
│  │  Agent   │  │  Agent   │  │  Agent   │  │Agent ││
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └──┬───┘│
│       │              │              │             │  │
│       └──────────────┴──────────────┴─────────────┘  │
│                             │                        │
│                    ┌────────▼────────┐               │
│                    │  Coordinator   │               │
│                    │    Agent       │               │
│                    └────────────────┘               │
└─────────────────────────────────────────────────────┘
```

### Components

| Component | Description |
|-----------|-------------|
| `MessageBus` | In-process A2A message router. Routes messages by agent_id. |
| `BaseAgent` | Abstract base: LLM integration, memory, conversation history |
| `FriendAgent` | Collects availability from user, responds to coordinator queries |
| `CoordinatorAgent` | Queries all friend agents, analyzes times, proposes meeting |

### A2A Message Protocol

**Query (Coordinator → Friend):**
```json
{ "action": "query_availability" }
```

**Response (Friend → Coordinator):**
```json
{
  "status": "ok",
  "agent_id": "agent_alice",
  "friend_name": "Alice",
  "available_time": "Friday 6 PM"
}
```

---

## 🔀 LLM Provider Switching

| Variable | Value | Model Used |
|----------|-------|------------|
| `MODEL_PROVIDER` | `openai` | `gpt-4o-mini` (fallback: `gpt-4o`) |
| `MODEL_PROVIDER` | `ollama` | `llama3:latest` (conversation) |
| — | — | `deepseek-coder:latest` (code tasks) |

---

## 💾 Memory Persistence

Each agent saves its memory as JSON after the run:
```
memory/
├── agent_alice.json
├── agent_bob.json
├── agent_charlie.json
├── agent_diana.json
└── coordinator.json
```

---

## 🧩 Extending the System

- **Add more friends:** Instantiate more `FriendAgent` objects and register their IDs with the coordinator.
- **Add network transport:** Replace `MessageBus.send()` with HTTP/WebSocket calls for distributed agents.
- **Add calendar integration:** Replace `collect_availability()` with a Google Calendar API call.
- **Add persistent memory:** Replace the dict with SQLite or Redis in `save_memory()`/`load_memory()`.
