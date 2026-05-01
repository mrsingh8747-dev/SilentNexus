SilentNexus is a clean, local-first personal AI agent with a Telegram interface, LangGraph
agent orchestration, safe tool execution, audit logging, and configurable LLM providers.

It is designed for people who want a private, practical assistant they can run from their own
machine while still having the option to use lightweight hosted OpenAI-compatible providers when
local hardware is limited.# SilentNexus
Local-first Telegram AI agent built with Python, LangGraph, safe tools, audit logs, and configurable OpenAI-compatible LLM providers.
Highlights
Telegram bot interface using python-telegram-bot
LangGraph ReAct-style agent orchestration
OpenAI-compatible LLM client support
Works with Ollama locally when hardware allows
Supports hosted fallback providers such as OpenRouter or Groq
Optional Mem0 + ChromaDB memory layer
Sandboxed file tools for safer local file access
Human-in-the-loop approval model for risky actions
Structured audit trail for user-visible events
Loguru-based application logging
Pydantic v2 settings management
Docker and Docker Compose starter files
Ruff, MyPy, and Pytest configured for code quality
Current Status
SilentNexus is an MVP-stage project. The architecture is intentionally modular and production-minded,
but some features are still being expanded.

Implemented:

Telegram bot startup and message handling
LangGraph agent service
Configurable OpenAI-compatible chat model
Rate-limit and quota handling
Optional memory toggle
Safe sandboxed file read/write utilities
SearXNG web search client
Document summarization helper
Audit logging
Basic test coverage
Planned:

Telegram buttons for human approval
Runtime /status, /memory_on, and /memory_off commands
More robust tool permission policies
Better provider selection
Expanded integration tests
GitHub Actions CI
Tech Stack
Python 3.11+
LangGraph
LangChain
OpenAI-compatible chat APIs
Ollama
Mem0
ChromaDB
python-telegram-bot
Pydantic v2
Loguru
Pytest
Ruff
MyPy
silentnexus/
├── docs/
│   └── free_llm_options.md
├── src/
│   └── silentnexus/
│       ├── agent/
│       ├── audit/
│       ├── core/
│       ├── llm/
│       ├── memory/
│       ├── safety/
│       ├── telegram/
│       └── tools/
├── tests/
├── .env.example
├── Dockerfile
├── docker-compose.yml
├── pyproject.toml
└── README.md
