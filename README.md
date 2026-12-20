# Django CRM

A customer relationship management (CRM) demo built with Django — accounts, customers, and order/status tracking, based on the classic Django CRM tutorial structure.

## Features

- User registration and login (`accounts` app)
- Customer and user pages
- Order/product status views
- Django admin panel
- Heroku-ready: `Procfile`, `runtime.txt`, and pinned `requirements.txt` included

## Tech

Python · Django · SQLite · HTML templates + static CSS

## Run locally

With Pipenv (as in the original setup):

```bash
pipenv install
pipenv shell
```

Or with pip:

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Then:

```bash
python manage.py migrate
python manage.py runserver      # http://127.0.0.1:8000/
```

Optional: `python manage.py createsuperuser` for `/admin/`, and `python manage.py collectstatic` before deploying.

## Project structure

```
crm1/       Project settings and root URLs
accounts/   Registration, login, user and status pages
static/     CSS and images
templates/  (via app templates)
db.sqlite3  Local SQLite database
Procfile / runtime.txt   Heroku deployment config
```

## License

Personal project — all rights reserved.
