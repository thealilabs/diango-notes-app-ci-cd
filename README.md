# Django Notes App – CI/CD Deployment using Jenkins & Docker Compose

A simple Notes application built using **React and Django**, deployed on an Ubuntu EC2 instance using **Docker, Docker Compose and Jenkins**.

This project demonstrates how to automate application deployment using a Jenkins pipeline and run multiple application services together using Docker Compose.

## Tech Stack

- **Frontend:** React
- **Backend:** Django (Python 3.9)
- **Database:** MySQL
- **Web Server / Reverse Proxy:** Nginx
- **Containerization:** Docker
- **Multi-container Management:** Docker Compose
- **CI/CD:** Jenkins
- **Cloud Platform:** AWS EC2
- **Version Control:** Git & GitHub

## Application Architecture

The application runs using three Docker Compose services:

1. **Django:** Runs the Notes application.
2. **MySQL:** Stores application data.
3. **Nginx:** Acts as a reverse proxy and exposes the application through HTTP.

## CI/CD Pipeline

The Jenkins pipeline automates the deployment process through the following stages:

### 1. Code
- Jenkins clones the source code from my GitHub repository.

### 2. Build
- Jenkins uses Docker Compose to build the application image.

### 3. Test
- A placeholder test stage is included in the current pipeline.

### 4. Deploy
- Jenkins executes `docker compose up -d` to start the application services in detached mode.

## Deployment Workflow

```text
Developer
    |
    v
GitHub Repository
    |
    v
Jenkins Pipeline
    |
    v
Clone Repository
    |
    v
Build Docker Image
    |
    v
Deploy using Docker Compose
    |
    v
+----------------------+
|   Docker Containers  |
|                      |
|  Django              |
|  MySQL               |
|  Nginx               |
+----------------------+
    |
    v
Live Web Application
```

## Manual Deployment

Before automating the deployment, I tested the application manually on the Ubuntu EC2 instance.

Clone the repository:

```bash
git clone https://github.com/thealilabs/diango-notes-app-ci-cd.git
cd diango-notes-app-ci-cd
```

Build and start all services:

```bash
docker compose up -d --build
```

Check running containers:

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs
```

Stop the application:

```bash
docker compose down
```

## Jenkins CI/CD

After successfully testing the manual deployment, I integrated the deployment process with Jenkins.

The Jenkins pipeline performs:

- GitHub repository checkout.
- Docker Compose image build.
- Application deployment using Docker Compose.

The pipeline runs on an Ubuntu EC2 agent with Docker and Docker Compose installed.

## Key Learnings

Through this project, I gained hands-on experience with:

- Creating and managing Jenkins pipelines.
- Integrating GitHub with Jenkins.
- Building Docker images.
- Running multi-container applications using Docker Compose.
- Connecting Django with a MySQL database.
- Configuring Nginx as a reverse proxy.
- Deploying applications on AWS EC2.
- Troubleshooting Docker networking, port conflicts and file permission issues.

## Project Status

**Successfully deployed** using Jenkins, Docker and Docker Compose on an AWS EC2 instance.

## Author

**Ali**

GitHub: https://github.com/thealilabs
