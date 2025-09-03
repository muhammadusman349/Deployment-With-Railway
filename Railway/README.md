# 🚀 Django Railway Deployment Guide

This guide explains how to deploy a **Django project** to [Railway](https://railway.app) using GitHub integration.

---

## 📦 Required files in your repo

- __Procfile__ (required)
  ```procfile
  web: gunicorn your_project.wsgi --log-file -
  ```

- __requirements.txt__ (must include)
  ```text
  Django>=4.0
  gunicorn
  whitenoise
  dj-database-url
  psycopg2-binary
  ```

- __runtime.txt__ (optional; pins Python)
  ```text
  python-3.11.9
  ```

- __Aptfile__ (optional; OS packages if needed)
  ```text
  libpq-dev
  ```

- __build_files.sh__ (optional; post-install tasks)
  ```bash
  #!/usr/bin/env bash
  set -e
  pip install -r requirements.txt
  python manage.py collectstatic --noinput
  python manage.py migrate
  ```
  Make it executable locally if you use it:
  ```bash
  chmod +x build_files.sh
  ```

---

## ⚙️ Django settings for production (`conf/settings.py` or your settings module)

Update the following (adjust module names to your project):

```python
import os
from pathlib import Path
import dj_database_url

BASE_DIR = Path(__file__).resolve().parent.parent

SECRET_KEY = os.environ.get("DJANGO_SECRET_KEY", "unsafe-dev-secret")
DEBUG = os.environ.get("DJANGO_DEBUG", "False") == "True"

ALLOWED_HOSTS = [
    "localhost",
    "127.0.0.1",
    ".up.railway.app",  # any Railway default domain
]

CSRF_TRUSTED_ORIGINS = [
    "https://*.up.railway.app",
]

STATIC_URL = "/static/"
STATIC_ROOT = BASE_DIR / "staticfiles"

# Whitenoise for static files
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "whitenoise.middleware.WhiteNoiseMiddleware",
    # ... the rest of your middleware
]
STATICFILES_STORAGE = "whitenoise.storage.CompressedManifestStaticFilesStorage"

# Database from DATABASE_URL
DATABASES = {
    "default": dj_database_url.config(conn_max_age=600, ssl_require=True)
}
```

If you serve user uploads, use external storage (e.g., S3). Railway’s ephemeral filesystem is not suitable for persistent media.

---

## 🛠️ Deploy steps on Railway

1) __Prepare your repo__
   - Commit `Procfile`, `requirements.txt`, and optional files.
   - Do NOT commit `.env` secrets.

2) __Create a Railway project__
   - New Project → Deploy from GitHub → select your repo/branch.

3) __Add a PostgreSQL database__ (recommended)
   - Add Plugin → PostgreSQL → Railway will inject `DATABASE_URL` automatically.

4) __Configure variables__ (Project → Variables)
   - `DJANGO_SECRET_KEY` → your strong secret
   - `DJANGO_DEBUG` → `False`
   - Any API keys your app needs

5) __Build & start configuration__
   - If you use `build_files.sh`, set Build Command: `bash build_files.sh`
   - Otherwise, Railway will install from `requirements.txt` and use the `Procfile` start command.

6) __First deploy__
   - Push to the linked branch; Railway auto-deploys.
   - Open Logs to monitor build and runtime output.

7) __Run migrations & collect static__
   - If not using `build_files.sh` for this, run from Railway shell:
     ```bash
     railway run python manage.py migrate
     railway run python manage.py collectstatic --noinput
     ```

8) __Open your app__
   - Use the Railway-provided domain, or set a custom domain in Settings.

---

## 🔁 Continuous deployment

- Every push to the tracked branch triggers a new deployment.
- Use Railway Environments/Branches to stage changes if desired.

---

## 🧪 Local development `.env` example

```env
DJANGO_SECRET_KEY=your_local_secret
DJANGO_DEBUG=True
DATABASE_URL=postgresql://user:pass@localhost:5432/dbname
```

---

## 🐛 Troubleshooting

- __Build fails__
  - Check missing OS deps → add to `Aptfile`.
  - Confirm `requirements.txt` installs locally.

- __Static files not loading__
  - Ensure Whitenoise middleware is enabled and `collectstatic` ran.
  - Confirm `STATIC_ROOT` and files exist after deploy.

- __Database errors__
  - Verify `DATABASE_URL` exists (plugin added) and migrations ran.

- __400/403 CSRF issues__
  - Add your domain to `CSRF_TRUSTED_ORIGINS` and `ALLOWED_HOSTS`.

- __App not starting__
  - Procfile path/project import must match: `web: gunicorn your_project.wsgi`.

---

## 📖 References

- Django Deployment Checklist: https://docs.djangoproject.com/en/stable/howto/deployment/checklist/
- Railway Docs: https://docs.railway.app/

Author: Muhammad Usman
License: Unlicense