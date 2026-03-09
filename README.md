# Node.js Docker GitHub Actions Demo

This project demonstrates:

- Node.js Express API
- Docker containerization
- GitHub Actions CI/CD
- Publishing Docker images to GitHub Container Registry (GHCR)

## Run locally

Install dependencies:

npm install

Start the app:

npm start

Visit:

http://localhost:3000

## Build Docker image

docker build -t node-demo .

Run container:

docker run -p 3000:3000 node-demo

## GitHub Actions

Workflow automatically:

1. Builds Docker image on Pull Request
2. Pushes it to GitHub Container Registry
3. Ready to deploy from registry
