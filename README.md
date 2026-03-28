# 🎯 Soc Ops — Social Bingo for Real-World Connections

Turn awkward mixers into engaging icebreakers with **Soc Ops**, a modern social bingo game designed to help people connect authentically at in-person events. Find five people who match unique prompts across, down, or diagonally—and watch the magic happen.

Built to showcase **full-stack AI-powered development** with FastAPI, HTMX, and Jinja2.

---

## ✨ What You Get

- **Instant Ice-Breaker**: Fun, conversation-starting prompts that spark meaningful connections
- **Interactive Web Experience**: Smooth, real-time gameplay without page refreshes (powered by HTMX)
- **Production-Ready Code**: A complete example of modern Python web development with best practices
- **Learn AI Workflows**: Explore how GitHub Copilot agents can collaborate across design, testing, and development phases

🎮 **[Play the Live Game](https://madebygps.github.io/vscode-github-copilot-agent-lab/)** • 📚 **[Start the Lab Guide](https://madebygps.github.io/vscode-github-copilot-agent-lab/docs/)**

---

## 🚀 Quick Start

Get the game running locally in under a minute:

```bash
# Install dependencies
uv sync

# Start the dev server (opens at http://localhost:8000)
uv run uvicorn app.main:app --reload

# Run tests
uv run pytest
```

That's it! Head to **http://localhost:8000** and start playing.

---

## 🧠 Learn from This Project

Whether you're exploring **full-stack development**, **AI-assisted coding**, or **modern web patterns**, this project is a hands-on learning experience:

| What to Explore | Key Files |
|---|---|
| **Game Logic** | `app/game_logic.py` — Bingo detection, board generation, scoring |
| **API Design** | `app/main.py` — HTMX endpoints, session management |
| **Frontend** | `app/templates/` — Component-based Jinja2 architecture |
| **State Management** | `app/game_service.py` — Secure cookie-based sessions |
| **Testing** | `tests/` — Unit tests & API integration tests |

---

## 📚 Lab Guide

| Part | Title | Learn |
|------|-------|-------|
| [**00**](https://madebygps.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=00-overview) | Overview & Checklist | Project structure & prerequisites |
| [**01**](https://madebygps.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=01-setup) | Setup & Context Engineering | Configure Copilot agents & workspace |
| [**02**](https://madebygps.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=02-design) | Design-First Frontend | Build UI with AI-assisted design agents |
| [**03**](https://madebygps.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=03-quiz-master) | Custom Quiz Master | Create domain-specific AI agents |
| [**04**](https://madebygps.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=04-multi-agent) | Multi-Agent Development | Orchestrate multiple agents for complex tasks |

> 📝 Prefer to read offline? Guides are also in the [`.lab/`](.lab/) folder.

---

## ⚙️ Prerequisites

To get started, you'll need:

- **[Python 3.13](https://www.python.org/downloads/)** or higher
- **[uv](https://docs.astral.sh/uv/)** — A blazingly fast Python package installer
- **[GitHub Copilot](https://github.com/features/copilot)** (optional but recommended for the full lab experience)

## 🎬 Getting Started

### 1️⃣ Install Dependencies
```bash
uv sync
```

### 2️⃣ Run the Game Locally
```bash
uv run uvicorn app.main:app --reload --port 8000
```
Then open [http://localhost:8000](http://localhost:8000) in your browser and start playing!

### 3️⃣ Run Tests & Linting
```bash
# Run the test suite
uv run pytest

# Lint your code
uv run ruff check .

# Auto-format code
uv run ruff format .
```

---

## 🏗️ Project Architecture

```
Soc Ops
├── app/
│   ├── main.py              # FastAPI routes & HTMX endpoints
│   ├── game_logic.py        # Bingo detection & board generation
│   ├── game_service.py      # Session state management
│   ├── models.py            # Type-safe data models (Pydantic)
│   ├── data.py              # Question bank
│   ├── templates/           # Jinja2 component templates
│   └── static/              # CSS utilities & HTMX
├── tests/                   # Pytest integration & unit tests
└── docs/                    # Lab guide (published to GitHub Pages)
```

### Tech Stack

- **Backend**: FastAPI (async web framework)
- **Frontend**: HTMX (interactive without JavaScript)
- **Templating**: Jinja2 (server-side rendering)
- **Styling**: Custom CSS utilities (no framework bloat)
- **Testing**: Pytest + Starlette TestClient
- **Deployment**: GitHub Pages (automated on push)

---

## 🤝 Contributing

Found a bug? Want to add more questions? Have an idea for a new feature?

- Check [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines
- See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for community standards
- Review security concerns in [SECURITY.md](SECURITY.md)

---

## 📄 License & Support

- **License**: See [LICENSE](LICENSE)
- **Support**: Check [SUPPORT.md](SUPPORT.md) for troubleshooting

---

## 🚀 Deployment

This project deploys automatically to [GitHub Pages](https://madebygps.github.io/vscode-github-copilot-agent-lab/) whenever changes are pushed to the `main` branch.

---

**Ready to play?** [Start the game →](https://madebygps.github.io/vscode-github-copilot-agent-lab/)

**Want to learn?** [Begin the lab →](https://madebygps.github.io/vscode-github-copilot-agent-lab/docs/)
