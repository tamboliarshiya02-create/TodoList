# TaskFlow – Advanced To-Do App

Flask + SQLite task manager with user accounts, password hashing, task CRUD,
priority, due dates, status, search, filters, and dashboard summaries.

## Run on Windows / VS Code

Open this folder in VS Code. In the terminal, make sure you are in the folder
containing `run.py`.

```powershell
py -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python run.py
```

If PowerShell blocks activation, use:

```powershell
.\venv\Scripts\python.exe -m pip install -r requirements.txt
.\venv\Scripts\python.exe run.py
```

Open http://127.0.0.1:5000 and register an account.
SQLite is created automatically at `instance/todo.db`.

For public deployment, set a strong SECRET_KEY, enable HTTPS and CSRF protection,
and do not run Flask debug mode in production.
