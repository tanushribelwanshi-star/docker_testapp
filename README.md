# docker-testapp
# Docker Test App

This project demonstrates Docker containerization using:

* Node.js application
* MongoDB
* Mongo Express
* Docker Compose

## Technologies Used

* Node.js
* Docker
* MongoDB
* Mongo Express
* YAML

## Project Structure

* `Dockerfile` → builds Node.js app image
* `mongodb.yaml` → Docker Compose configuration
* `server.js` → backend server
* `public/` → frontend files

## Docker Commands

Build image:

```bash
docker build -t testapp:1.0 .
```

Run container:

```bash
docker run -p 5050:5050 testapp:1.0
```

Run all services:

```bash
docker compose -f mongodb.yaml up
```

## Services

* Node App → localhost:5050
* MongoDB → localhost:27017
* Mongo Express → localhost:8081

## Author

Tanushri
