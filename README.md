# Django TODO App

Minimal Django TODO application with create, edit, delete, due dates and mark resolved functionality.

Requirements
- Python 3.8+
- See `requirements.txt` (Django)

Quickstart

1. Create a virtual environment and install requirements:

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

2. Run migrations and start the dev server:

```bash
python manage.py migrate
python manage.py runserver
```

Optional: run with uvicorn (ASGI) if you prefer:

```bash
# install uvicorn if you want to use it
pip install uvicorn
uvicorn todo_project.asgi:application --reload
```

Open http://127.0.0.1:8000/ to view the TODO app.
