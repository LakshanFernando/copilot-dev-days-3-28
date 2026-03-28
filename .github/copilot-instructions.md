---
applyTo: "**"
---

# Soc Ops - Copilot Workspace Instructions

Social Bingo game for in-person mixers built with FastAPI, Jinja2, HTMX, and custom CSS utilities.

## Quick Start

### Build & Run Commands

```bash
# Install dependencies
uv sync

# Run development server (localhost:8000)
uv run uvicorn app.main:app --reload --port 8000

# Run tests
uv run pytest

# Lint & format
uv run ruff check .
uv run ruff format .
```

### Development Checklist

Before committing:
- [ ] `uv run ruff check .` passes with no errors
- [ ] `uv run pytest` passes all tests
- [ ] Code follows conventions (snake_case, type hints)
- [ ] No unused imports or variables

## Architecture

### Directory Structure

```
app/
├── main.py              # FastAPI app, routes, HTMX endpoints
├── models.py            # Pydantic models (GameState, BingoSquare)
├── game_logic.py        # Board generation, bingo detection, scoring
├── game_service.py      # GameSession state management, cookie persistence
├── data.py              # Question bank & constants
├── templates/           # Jinja2 HTML templates
│   ├── base.html        # Layout wrapper (head, nav, scripts)
│   ├── home.html        # Landing page (before/after game started)
│   └── components/      # Composable template fragments
│       ├── start_screen.html    # Game setup UI
│       ├── game_screen.html     # Active game board
│       ├── bingo_board.html     # 5x5 grid of squares
│       └── bingo_modal.html     # Victory/score overlay
└── static/
    ├── css/
    │   └── app.css      # Custom utility classes (Tailwind-like)
    └── js/
        └── htmx.min.js  # HTMX for interactive updates

tests/
├── test_api.py          # API endpoint tests (TestClient, httpx)
└── test_game_logic.py   # Unit tests for game logic
```

### Data Flow

1. **Session Management**: `GameSession` stores state server-side, persisted via signed cookies (itsdangerous)
2. **State**: `GameState` enum (NOT_STARTED, IN_PROGRESS, WINNER) tracks game phase
3. **HTMX**: Front-end uses `hx-post` to trigger game actions (start, toggle square)
4. **Templates**: Jinja2 renders partial HTML responses
5. **Scoring**: `BingoSquare` tracks marked/unmarked status; `check_bingo()` detects wins

## Code Conventions

### Python Style
- **Naming**: snake_case for functions/variables, UPPER_CASE for constants
- **Type Hints**: Required on all function signatures and return types
- **Imports**: Organized (stdlib → third-party → local)
- **Docstrings**: Brief one-liners for simple functions, detailed for complex logic

### Pydantic Models
```python
from pydantic import BaseModel

class ExampleModel(BaseModel):
    field: str
    count: int = 0  # Default values
```

### FastAPI Routes
```python
@app.post("/action", response_class=HTMLResponse)
async def action(request: Request) -> Response:
    session = _get_game_session(request)
    # ... logic
    return templates.TemplateResponse(request, "template.html", {"key": value})
```

### Testing
- Use `TestClient` from `starlette.testclient` for API tests
- Test game logic independently in `test_game_logic.py`
- Mock sessions in API tests as needed
- Aim for >80% coverage

## Styling & Frontend

### CSS Utilities
See [css-utilities.instructions.md](.github/instructions/css-utilities.instructions.md) for detailed utility class reference.

**Quick Reference:**
- Layout: `.flex`, `.grid`, `.grid-cols-5`, `.items-center`, `.justify-center`
- Spacing: `.p-4`, `.mb-2`, `.mx-auto`, `.gap-2`
- Colors: `.bg-accent` (primary), `.bg-marked` (selected), `.text-gray-700`
- Sizing: `.w-full`, `.h-full`, `.aspect-square`

### Frontend Design
See [frontend-design.instructions.md](.github/instructions/frontend-design.instructions.md) for UI/UX design guidance.

### HTMX Integration
- HTMX endpoints return single template fragments, not full pages
- Use `hx-post` for mutations (game start, square toggle)
- Use `hx-swap` to replace specific elements
- Example: `<button hx-post="/toggle/1" hx-target="closest .square">Mark</button>`

## Common Development Tasks

### Adding a New Game Action
1. Add route in `main.py` that returns a template fragment
2. Update `GameSession` state if needed in `game_service.py`
3. Add HTMX trigger in template (e.g., `hx-post="/action"`)
4. Write test in `test_api.py`
5. Update `game_logic.py` if adding game rules

### Adding a New Question
Edit `app/data.py`, add question to the list. Questions are randomly selected when boards are generated.

### Updating Templates
- Keep templates modular in `components/`
- Use `{% extends "base.html" %}` for page-level templates
- Use `{% include "components/name.html" %}` for fragments
- Pass context variables from route handlers

### Testing Game Logic
```python
def test_bingo_detection():
    board = generate_board()
    assert check_bingo(board) is False
    # Mark squares...
    assert check_bingo(board) is True
```

## General Guidelines

- **No Browser Preview**: Start the dev server; don't use Simple Browser (`open_simple_browser`). Access via http://localhost:8000
- **Error Handling**: Include try-catch in critical paths; log errors for debugging
- **State Consistency**: Always get/validate session before mutations
- **Performance**: Bingo detection is O(15) rows/cols/diagonals; acceptable for UI response
- **Accessibility**: Use semantic HTML (`<button>`, `<form>`); ensure form labels match inputs

## Documentation

- **Lab Guide**: [https://madebygps.github.io/vscode-github-copilot-agent-lab/docs/](https://madebygps.github.io/vscode-github-copilot-agent-lab/docs/) (hosted via GitHub Pages)
- **Contributing**: See [CONTRIBUTING.md](CONTRIBUTING.md)
- **Security**: See [SECURITY.md](SECURITY.md)

---

**Last Updated**: 2026-03-28
