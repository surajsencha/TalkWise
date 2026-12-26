# TalkWise Backend

## Prerequisites

Use Python 3.13 and PowerShell. Run these commands from the backend folder. In VS Code, select the Python interpreter at `backend/.venv/Scripts/python.exe` relative to the project root.

## Local Setup

For a fresh checkout, create the environment and install the locked development packages. Skip these steps if the environment is already set up.

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
```

Create a private .env file once. This command refuses to overwrite an existing file.

```powershell
.\.venv\Scripts\python.exe -c "from pathlib import Path; import secrets; Path('.env').open('x', encoding='ascii').write('APP_ENV=development\nSECRET_KEY=' + secrets.token_hex(32) + '\n')"
```

Keep .env private. Commit .env.example with an empty secret so each developer generates their own key.

### Updating dependencies

Add server packages to requirements.in and development tools to requirements-dev.in. Generate the runtime lock first because the development lock uses it to keep shared versions consistent. Commit both input files and both generated files.

```powershell
.\.venv\Scripts\python.exe -m piptools compile --strip-extras --no-header --no-emit-index-url --no-emit-trusted-host requirements.in
.\.venv\Scripts\python.exe -m piptools compile --strip-extras --no-header --no-emit-index-url --no-emit-trusted-host requirements-dev.in
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
```

## Starting the API

The Flask entry point will be added in Section 03 of the beginner guide.

## Starting the Worker

The background worker will be added during database setup.

## Running Checks

Check dependency compatibility after installation. Run the remaining checks as you add Python files and tests.

```powershell
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\ruff.exe check .
.\.venv\Scripts\ruff.exe format --check .
.\.venv\Scripts\python.exe -m mypy
.\.venv\Scripts\python.exe -m pytest
```

## Troubleshooting

If VS Code reports missing packages, select the backend interpreter again and open a new terminal. The commands above use the virtual environment directly, so PowerShell activation is optional.
