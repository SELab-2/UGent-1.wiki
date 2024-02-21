# How to set up this repo for development:

## Prerequisites
* Docker and docker compose installed

## 1. Set up the .env file
The .env file contains all kinds of settings for the frontend, backend and database. An example setup for development looks like this:

```#./.env
DEBUG=1
SECRET_KEY=development_key
DJANGO_ALLOWED_HOSTS='localhost 127.0.0.1 [::1] django'
SQL_ENGINE=django.db.backends.postgresql
SQL_DATABASE=pigeonhole_dev
SQL_USER=pigeonhole
SQL_PASSWORD=password
SQL_HOST=db
SQL_PORT=5432
DATABASE=postgres
DJANGO_SUPERUSER_PASSWORD=abc
DJANGO_SUPERUSER_EMAIL=abc@example.com
```

> Notice the Django superuser credentials are inputted here.

## 2. Start the Docker compose service
This will start the frontend, backend and database containers.
Just run `docker compose up -d --build`

* The frontend is available at localhost:3000
* The backend is available at localhost:8000
* The database is available at localhost:5432 with the login from .env

## 3. Start coding
Changes in code will automatically update in the browser and backend, no need to reload anything


