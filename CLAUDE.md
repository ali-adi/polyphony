# Polyphony

MCP server that hands tasks to Antigravity (agy) in a private copy of the repo.
- `README.md` lists the tools and install.
- Code is in `polyphony/` (`agy.py`, `jobs.py`, `guard.py`, `workspace.py`); tests are in `tests/`.
- Tests: `.venv/bin/pytest`; `-m smoke` makes a real agy `/usage` call.
- `integrations/delegate/SKILL.md` is the agent-facing skill.
