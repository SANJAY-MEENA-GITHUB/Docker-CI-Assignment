# Flask Docker CI Assignment

## Overview

This project demonstrates how to containerize a simple Flask application using Docker and automate Docker image builds using GitHub Actions.

## Tech Stack

- Python 3.11
- Flask
- Docker
- GitHub Actions

## Project Structure

```text
Docker-CI-Assignment/
├── app.py
├── requirements.txt
├── Dockerfile
├── README.md
└── .github/
    └── workflows/
        └── build.yml
```

## Application Endpoints

| Endpoint | Description |
|---|---|
| `/` | Returns Hello from DevOps! |
| `/health` | Returns application health status |

## Docker Setup

### Build Docker Image

```bash
docker build -t flask-devops-app .
```

### Run Container

```bash
docker run -d -p 5000:5000 --name flask-container flask-devops-app
```

### Test Application

Health endpoint:

```bash
curl http://localhost:5000/health
```

Expected output:

```json
{"status":"ok"}
```

Home endpoint:

```bash
curl http://localhost:5000/
```

Expected output:

```text
Hello from DevOps!
```

## GitHub Actions CI

A GitHub Actions workflow is configured in `.github/workflows/build.yml`.

The workflow:
1. Triggers on pushes and pull requests targeting the main branch.
2. Checks out the repository.
3. Builds the Docker image.
4. Reports build success or failure.

No Docker registry push is configured.

## Bugs Identified and Fixes

| Problem | Fix |
|---|---|
| Flask listens only on localhost inside the container (if configured that way) | Use `host="0.0.0.0"` |
| Container port is not published to the host | Run with `-p 5000:5000` |
| Flask dependency is missing | Add Flask to `requirements.txt` |
| Invalid `None` entry in requirements file | Remove it |
| Application and Docker port mismatch (if configured) | Use port 5000 consistently |

## Conclusion

Successfully containerized a Flask application using Docker and configured GitHub Actions to automatically build the Docker image on every push to the main branch.
