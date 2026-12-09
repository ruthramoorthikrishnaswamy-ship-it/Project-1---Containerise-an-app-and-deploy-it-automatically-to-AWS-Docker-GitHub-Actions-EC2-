# Containerise an App and Deploy It Automatically to AWS (Docker, GitHub Actions, EC2)

A complete CI/CD starter project that containerises a Node.js (Express) application with **Docker**, builds and pushes images using **GitHub Actions**, and automatically deploys to an **AWS EC2** instance over SSH whenever code is pushed to `main`.

## Architecture Flow

```text
[git push to main]
        │
        ▼
[GitHub Actions Runner]
  ├── Checkout code & run test
  ├── Build Docker image
  └── Push image to Docker Hub
        │
        ▼ (SSH)
[AWS EC2 (Ubuntu)]
  ├── Pull latest image from Docker Hub
  ├── Stop & remove old container
  └── Start new container on port 80
        │
        ▼
[Client / Browser] ──► http://<EC2-PUBLIC-IP>
