# Node.js CI/CD Demo

This project demonstrates a simple Node.js app deployed through a CI/CD pipeline using GitHub Actions and Docker.

## Features
- Node.js server (`index.js`)
- Docker containerization
- GitHub Actions CI/CD workflow

## CI/CD Pipeline
- On push to `main`, GitHub Actions:
  - Installs dependencies
  - Builds a Docker image
  - Pushes the image to DockerHub

## Setup
1. Add DockerHub credentials as GitHub Secrets:
   - `DOCKER_USERNAME`
   - `DOCKER_PASSWORD`

2. Push to `main` to trigger deployment.

