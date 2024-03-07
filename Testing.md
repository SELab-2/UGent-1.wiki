# Backend testing

## Django Testing

To run all backend Unit and Integration tests, you can use:

`docker exec -it pigeonhole-backend python manage.py test backend/`

## Django coverage

To get an overview of the code's coverage, use:

`docker exec -it pigeonhole-backend coverage run manage.py test backend/`

`docker exec -it pigeonhole-backend coverage report`

## Fill database with testdata

To quickly fill the database with dummy data to test the application:

`docker exec -it pigeonhole-backend python manage.py loaddata backend/fixtures.json`


