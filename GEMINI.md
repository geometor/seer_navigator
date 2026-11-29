# GEOMETOR • `seer_navigator` (`geometor/seer_navigator`)

Keyboard-driven **Textual TUI** browser for inspecting `geometor/seer` ARC-AGI reasoning sessions, puzzle pass/fail metrics, color grid diffs, and synthesized Python `transform()` programs.

## Key Paths & Usage

- **`src/geometor/seer_navigator/`**: Textual application, session/task navigator screens, grid renderers, and diff heatmaps.
- **`docsrc/`**: Usage and autoapi reference docs compiled by `photon-platform/publish`.
- **CLI**: `seer_navigator --session_dir <path/to/sessions>`

## Verification Gates (Offline Sandbox)

```bash
ruff check src tests
/home/phi/PROJECTS/geometor/.venv/bin/python -m pytest
publish build
```
