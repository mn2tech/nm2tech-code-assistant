# AGENTS.md

## Cursor Cloud specific instructions

### Overview

Single-file Streamlit application (`code_assistance.py`) — a GPT-4 powered code assistant that explains, debugs, and converts code. No tests, no build step, no Docker.

### Running the app

```bash
streamlit run code_assistance.py --server.enableCORS false --server.enableXsrfProtection false --server.headless true --server.port 8501
```

### Required secrets

- `OPENAI_API_KEY` must be set in `.env` (loaded via `python-dotenv`). Without it, the app UI loads but API calls fail with `openai.AuthenticationError`.
- Airtable secrets (`AIRTABLE_API_KEY`, `AIRTABLE_BASE_ID`) are read via `st.secrets` from `.streamlit/secrets.toml`. If missing, the `log_to_airtable()` call after each GPT response will crash. Create `.streamlit/secrets.toml` with placeholder values to avoid this.

### Gotchas

- `pip install` goes to `~/.local/` by default in this environment; ensure `~/.local/bin` is on `PATH` (it's added to `~/.bashrc`).
- The app opens `nm2tech_logo.png` at startup — if missing, the app will crash on import.
- No linting or test configuration exists in the repo. Use `flake8` for basic style checks and `python3 -m py_compile code_assistance.py` for syntax validation.
- No automated tests exist; manual GUI testing via the Streamlit UI is the only verification path.
