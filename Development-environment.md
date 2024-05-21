# How to set up this repo for development:

## Prerequisites
* Docker and docker compose installed

## 1. Set up the .env file
The .env file contains all kinds of settings for the frontend, backend and database. An example setup for development looks like this:

```#./.env
DATABASE=postgres
DEBUG=1
DJANGO_ALLOWED_HOSTS='localhost example.com 127.0.0.1 [::1] django'
DJANGO_SUPERUSER_EMAIL=abc@example.com
DJANGO_SUPERUSER_PASSWORD=abc
FRONTEND_URL=http://localhost:3000
NEXT_PUBLIC_BACKEND_URL=http://localhost:8000
NEXT_PUBLIC_REDIRECT_URL=/redirect
OAUTH_CLIENT_ID=1234
OAUTH_CLIENT_SECRET=1234
OAUTH_TENANT_ID=1234
REGISTRY_NAME=sel2-1.ugent.be:2002
REGISTRY_PASSWORD=testding
REGISTRY_URL=https://sel2-1.ugent.be:2002
REGISTRY_USER=test
SECRET_KEY=development_key
SQL_DATABASE=pigeonhole_dev
SQL_ENGINE=django.db.backends.postgresql
SQL_HOST=pigeonhole-database
SQL_PASSWORD=password
SQL_PORT=5432
SQL_USER=pigeonhole
SUBMISSIONS_PATH=./backend/uploads/submissions/
```

> Notice the Django superuser credentials are inputted here.

## 2. Start the Docker compose service
This will start the frontend, backend and database containers.
Just run `make start`

* The frontend is available at localhost:3000
* The backend is available at localhost:8000
* The database is available at localhost:5432 with the login from .env

## Troubleshooting
* If the build or startup of the container shows timeout or other network errors, it may be a problem with docker's network ranges, especially on eduroam. You can fix this by making a new file /etc/docker/daemon.json and entering the following:
```
{
  "bip": "10.200.0.1/24",
  "default-address-pools":[
    {"base":"10.201.0.0/16","size":24},
    {"base":"10.202.0.0/16","size":24}
  ]
}
```
Then restart docker or just reboot and try again.

## 3. Start coding
Changes in code will automatically update in the browser and backend, no need to reload anything

### Makefile shortcuts
There is a Makefile script with handy actions you can run from the terminal, such as:
* make start: Does the relevant docker compose up command
* make stop: Does the relevant docker compose down command
* make lint: Lints both Frontend and Backend locally and gives the results (If empty, you're good.)
