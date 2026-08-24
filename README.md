# Codomax Module 5 - DevOps, CI/CD & Monitoring

## Architecture
GitHub → Build → Test → Docker → Push to Docker Hub → Deploy to AWS EC2 → Monitor

## Tech Stack
- Spring Boot REST API
- Gradle
- Docker & Docker Compose
- GitHub Actions
- AWS EC2 (Self-hosted runner)
- Docker Hub (Container registry)

## Deployment URL
http://<EC2-PUBLIC-IP>:8080

## CI/CD Pipeline
- On push to `main` branch:
  1. Build & test Spring Boot app
  2. Build Docker image
  3. Push to Docker Hub
  4. Deploy to AWS EC2 self-hosted runner

## Monitoring
- Health check endpoint: `/actuator/health`
- Logs persist in `logs/status.log`
