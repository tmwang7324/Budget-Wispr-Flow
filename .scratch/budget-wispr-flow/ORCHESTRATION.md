# Orchestration: budget-wispr-flow

Spec: https://github.com/tmwang7324/Budget-Wispr-Flow/issues/1
Batch start SHA: <set at B1>
Status: planned
Plugin: skibidi 0.7.0 (fc71bb6)
Review: loop
Pauses: off
Tests by: claude
Batch PR: <set at B1>
Codex review: off

## Layers

### Layer 1 (fixed point: <SHA>)
| Ticket | Owns | Tests | Blocked by | Status |
|---|---|---|---|---|
| #2 Contract and scaffold | `pyproject.toml`, `uv.lock`, `.github/workflows/ci.yml`, `src/budget_flow/__init__.py`, `src/budget_flow/types.py`, `src/budget_flow/ports.py`, `tests/fakes.py` | `tests/test_contract.py` | none | todo |

### Layer 2 (fixed point: <SHA>)
| Ticket | Owns | Tests | Blocked by | Status |
|---|---|---|---|---|
| #3 Dictation machine | `src/budget_flow/machine.py` | `tests/test_machine.py` | #2 | todo |
| #4 Overlay snapshot | `src/budget_flow/overlay_view.py` | `tests/test_overlay_view.py` | #2 | todo |
| #5 Config and history | `src/budget_flow/config.py`, `src/budget_flow/history.py` | `tests/test_config.py`, `tests/test_history.py` | #2 | todo |
| #6 OpenAI adapters | `src/budget_flow/transcriber.py`, `src/budget_flow/cleanup.py` | `tests/test_transcriber.py`, `tests/test_cleanup.py` | #2 | todo |
| #7 Mic and Talk key adapters | `src/budget_flow/keys.py`, `src/budget_flow/recorder.py` | `tests/test_keys.py`, `tests/test_recorder.py` | #2 | todo |
| #8 Paster | `src/budget_flow/paster.py` | `tests/test_paster.py` | #2 | todo |
| #9 Overlay panel | `src/budget_flow/overlay.py` | `tests/test_overlay.py` | #2 | todo |

### Layer 3 (fixed point: <SHA>)
| Ticket | Owns | Tests | Blocked by | Status |
|---|---|---|---|---|
| #10 Runner | `src/budget_flow/runner.py` | `tests/test_runner.py` | #3 | todo |

### Layer 4 (fixed point: <SHA>)
| Ticket | Owns | Tests | Blocked by | Status |
|---|---|---|---|---|
| #11 App wiring and CLI | `src/budget_flow/cli.py`, `src/budget_flow/app.py`, `README.md`, scripts table in `pyproject.toml` | `tests/test_cli.py` | #4–#10 | todo |

### Layer 5 (human, not built by the loop)
| Ticket | Owns | Tests | Blocked by | Status |
|---|---|---|---|---|
| #12 Mac acceptance run (`ready-for-human`) | `acceptance/` | the checklist | #11 | todo |

## Review log
