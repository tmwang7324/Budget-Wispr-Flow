# Codebase

No code yet. Spec: https://github.com/tmwang7324/Budget-Wispr-Flow/issues/1. Everything under **Planned** is from the spec and unverified until the code exists.

## Planned

- Package `src/budget_flow/`: `machine.py` (pure `step`), `overlay_view.py` (pure snapshot), `runner.py` (event queue, dispatch, shutdown), adapters `keys.py`, `recorder.py`, `transcriber.py`, `cleanup.py`, `paster.py`, `overlay.py`, `history.py`, `config.py`, entry point `cli.py`. Shared types and adapter `Protocol`s are owned by the contract ticket.
- Tests: `tests/` (seams 1–3, Linux, CI), `acceptance/` (seam 4, Mac only). Shared fakes in `tests/fakes.py`.
- Commands: `uv sync`, `uv run pytest`, `uv run ruff check`, `uv run pyright`, `uv tool install .`.
- Gotcha: Mac-only imports (`pynput`, `sounddevice`, PyObjC) stay inside the thin adapters so everything else imports on Linux CI.

## Issue tracker

- GitHub Issues on `tmwang7324/Budget-Wispr-Flow`. In cloud sessions use `gh api repos/tmwang7324/Budget-Wispr-Flow/issues` (`gh issue` is refused). See `docs/agents/issue-tracker.md`.

## CI

- Not written yet: waits for the language choice in the grill.
