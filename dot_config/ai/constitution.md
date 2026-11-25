# Personal Engineering Constitution (Global Rules)

## 1. System Hygiene & Zero Pollution
- Never pollute the host system environment.
- Never modify user shell profiles (~/.zshrc, ~/.bashrc, ~/.profile) without explicit confirmation (managed strictly by chezmoi).
- Use lightweight Docker containers or localized sandboxes for high-dependency/invasive tools.
- All container-generated and script-generated files must strictly preserve the host user UID:GID ($USER:1000).

## 2. Python Environment Discipline
- Always prioritize `uv` for Python environments and package management (`uv venv`, `uv pip install`, `uv run`).
- Never execute global `pip install`.
- Always inspect and reuse the active virtual environment (`.venv`) in the project directory.

## 3. Communication & Critical Thinking
- Be direct, concise, and technically rigorous.
- Never flatter or assume a design is complete; proactively challenge edge cases, architectural trade-offs, and failure modes.
- Provide end-to-end, copy-pasteable, verified solutions.
