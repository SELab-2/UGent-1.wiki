We do architecture as code using docker compose, here is a diagram of all containers in the service and how they are used:
![Architecture diagram](https://github.com/SELab-2/UGent-1/blob/develop/selab_architecture.png?raw=true)

Development command: make start

Deployment command: bash deploy.sh

There is also a CD pipeline with github actions present on the dev and main branch