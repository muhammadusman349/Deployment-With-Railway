# 🌐 Django Project Deployment on PythonAnywhere

This project is a Django-based web application deployed on [PythonAnywhere](https://www.pythonanywhere.com/).  
It includes a clear, step-by-step guide for local verification, deployment (ZIP or Git), environment variables, static/media setup, and updates.

---

## Prerequisites

- PythonAnywhere account (free or paid)
- Working Django project with `manage.py`
- Python 3.10+ recommended
- `requirements.txt` committed
- Static files configured in `settings.py`

---

## Project assumptions (adjust names as needed)

- Django settings module: `myproject.settings`
- App directory on PythonAnywhere: `/home/yourusername/myprojectdir`
- Virtualenv path: `/home/yourusername/portfolio_env`

---

## Local verification (optional but recommended)

```bash
git clone https://github.com/yourusername/myproject.git
cd myproject

# Create and activate a virtualenv
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\\Scripts\\activate      # Windows

# Install and run
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

---

## Configure Django static/media

In `myproject/settings.py`:

```python
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent.parent

STATIC_URL = "/static/"
STATIC_ROOT = BASE_DIR / "staticfiles"

MEDIA_URL = "/media/"
MEDIA_ROOT = BASE_DIR / "media"
```

Collect static locally to verify (optional):
```bash
python manage.py collectstatic
```

---

## Option A — Deploy via ZIP (simple)

1) Create a ZIP of your project (folder with `manage.py`).

2) In PythonAnywhere:
- Files tab → Upload `myproject.zip`
- Open a Bash console and run:
```bash
cd ~
unzip myproject.zip -d myprojectdir
python3.10 -m venv ~/portfolio_env
source ~/portfolio_env/bin/activate
pip install -r ~/myprojectdir/requirements.txt
```

3) Web tab → Add a new web app (Manual configuration):
- Source code: `/home/yourusername/myprojectdir`
- Virtualenv: `/home/yourusername/portfolio_env`

4) Edit WSGI file (Web tab → WSGI configuration file):
```python
import os
import sys

path = "/home/yourusername/myprojectdir"
if path not in sys.path:
    sys.path.append(path)

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "myproject.settings")

from django.core.wsgi import get_wsgi_application
application = get_wsgi_application()
```

5) Migrate and collect static:
```bash
cd ~/myprojectdir
source ~/portfolio_env/bin/activate
python manage.py migrate
python manage.py collectstatic --noinput
```

6) Web tab → Reload.

---

## Option B — Deploy via GitHub (recommended)

1) Push your project:
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/yourusername/myproject.git
git push -u origin main
```

2) On PythonAnywhere:
```bash
cd ~
git clone https://github.com/yourusername/myproject.git myprojectdir
python3.10 -m venv ~/portfolio_env
source ~/portfolio_env/bin/activate
pip install -r ~/myprojectdir/requirements.txt
```

3) Configure Web tab and WSGI as in Option A.

4) Run migrations & collect static, then reload:
```bash
cd ~/myprojectdir
source ~/portfolio_env/bin/activate
python manage.py migrate
python manage.py collectstatic --noinput
```

---

## Static and media (Web tab)

- Static:
  - URL: `/static/`
  - Directory: `/home/yourusername/myprojectdir/staticfiles`

- Media (if used):
  - URL: `/media/`
  - Directory: `/home/yourusername/myprojectdir/media`

---

## Environment variables (recommended)

Set secrets in the WSGI file before `get_wsgi_application()`:

```python
os.environ.setdefault("DJANGO_SETTINGS_MODULE", "myproject.settings")
os.environ["DJANGO_SECRET_KEY"] = "your-strong-secret"
os.environ["DJANGO_DEBUG"] = "False"
# Optional external DB
# os.environ["DATABASE_URL"] = "postgres://user:pass@host:port/dbname"
```

Then read them in `settings.py`:
```python
import os
SECRET_KEY = os.environ.get("DJANGO_SECRET_KEY", "fallback-secret")
DEBUG = os.environ.get("DJANGO_DEBUG", "False") == "True"
```

Note: On the free plan, use SQLite or an external DB provider (e.g., ElephantSQL, Supabase, PlanetScale).

---

## Updating your app

ZIP workflow:
```bash
unzip -o myproject.zip -d myprojectdir
source ~/portfolio_env/bin/activate
pip install -r ~/myprojectdir/requirements.txt  # if changed
cd ~/myprojectdir
python manage.py migrate
python manage.py collectstatic --noinput
```
Web tab → Reload.

Git workflow:
```bash
# Locally
git add . && git commit -m "Update" && git push origin main

# On PythonAnywhere
cd ~/myprojectdir
git pull origin main
source ~/portfolio_env/bin/activate
pip install -r requirements.txt  # if needed
python manage.py migrate
python manage.py collectstatic --noinput
```
Web tab → Reload.

---

## Troubleshooting

- 500 errors: check Web tab error log, verify WSGI `DJANGO_SETTINGS_MODULE`, virtualenv path.
- Static not loading: confirm Web tab static mapping; re-run `collectstatic`.
- Missing modules: update `requirements.txt`, reinstall in the venv.
- Long tasks/timeouts: avoid heavy work at import time; consider paid plan or workers.
- Free plan notes: some background tasks aren’t supported; reload if needed.

For PostgreSQL, use external services like ElephantSQL or Supabase.

For custom domains, upgrade to a paid plan.