# Soc Ops - Workspace Guidelines

## Code Style
- Python conventions: snake_case for variables/functions, PascalCase for classes, type hints required
- Line length: 88 characters (ruff default)
- Linting: `uv run ruff check .` (selects E, F, I, N, W rules)
- Formatting: ruff handles import sorting and basic formatting

## Architecture
Soc Ops is a social bingo game built with:
- **Backend**: FastAPI with Jinja2 templating and HTMX for dynamic interactions
- **Frontend**: Server-rendered HTML with HTMX partial updates, custom CSS utilities
- **State**: Server-side session management with signed cookies
- **Game Logic**: Pure functions for board generation, bingo detection, and state transitions

Key components:
- `app/main.py`: FastAPI routes and HTMX endpoints
- `app/game_service.py`: Session state management
- `app/game_logic.py`: Bingo rules and board operations
- `app/templates/`: Jinja2 HTML with HTMX attributes
- `app/static/css/app.css`: Custom utility classes (Tailwind-like)

## Build and Test
```bash
uv sync                    # Install dependencies
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000  # Dev server
uv run pytest              # Run tests
uv run ruff check .        # Lint code
```

## Conventions
- **HTMX-first**: Use HTMX for all dynamic interactions, avoid JavaScript
- **CSS utilities**: Use custom classes from `app.css` instead of inline styles
- **Session state**: All game state managed server-side, no client-side persistence
- **Type safety**: Use Pydantic models and type hints throughout
- **Testing**: Unit tests for game logic, integration tests for API endpoints

See [workshop/GUIDE.md](workshop/GUIDE.md) for development workflow and [README.md](README.md) for project overview.</content>
<parameter name="filePath">/workspaces/my-soc-ops-python/.github/copilot-instructions.md