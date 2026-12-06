# MagisAir

A group airline booking project built with Django. The [application models](airline/models.py) connect flight routes and schedules to passengers, bookings and crew assignments. The [airline app](airline) contains the workflows and templates.

## Run locally

From the repository root on macOS or Linux, use a fresh Python 3.12 environment.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
export SECRET_KEY="$(python -c 'from django.core.management.utils import get_random_secret_key;print(get_random_secret_key())')"
python manage.py makemigrations airline
python manage.py migrate
python manage.py createsample
python manage.py runserver
```

Open `http://127.0.0.1:8000/`.
