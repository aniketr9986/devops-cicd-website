# Automated CI/CD Pipeline for Website Deployment

A CI/CD pipeline that automatically builds and deploys a containerized website to AWS EC2 every time code is pushed to GitHub.

**Tech stack:** AWS EC2, Jenkins, Docker, Git, GitHub, Linux (Ubuntu), Nginx

## Architecture

```
Developer → git push → GitHub → Webhook → Jenkins (EC2)
         → Docker build → Container (port 8081) → Nginx (port 80) → Browser
```

## How it works

1. A developer pushes code to the `main` branch on GitHub.
2. A GitHub webhook notifies Jenkins.
3. Jenkins reads the `Jenkinsfile` and runs these stages:
   - **Checkout:** pulls the latest code
   - **Build Docker Image:** builds an image tagged with the build number and `latest`
   - **Deploy Container:** removes the old container and runs the new one on port 8081
   - **Health Check:** verifies the site responds, otherwise the build fails
4. Nginx on port 80 acts as a reverse proxy to the container.

## Project structure

```
.
├── index.html      # Website page
├── style.css       # Styling
├── Dockerfile      # Builds the image (nginx:alpine + site files)
├── Jenkinsfile     # Pipeline as code
├── .dockerignore   # Files excluded from the image
└── README.md
```

## Setup summary

1. Launch an Ubuntu 22.04 EC2 instance (t3.small). Security group: 22 (my IP), 80 (public), 8080 (Jenkins).
2. Install Docker, Nginx, Java 17 and Jenkins. Add the `jenkins` user to the `docker` group.
3. Configure Nginx to proxy port 80 to `127.0.0.1:8081`.
4. Create a Jenkins Pipeline job using "Pipeline script from SCM" with branch `*/main`.
5. Add a GitHub webhook: `http://<EC2-IP>:8080/github-webhook/`.

## Screenshots

**Jenkins pipeline**
![Pipeline](screenshots/pipeline-stage-view.png)

**Live website**
![Website](screenshots/website-live.png)

**Running container**
![Docker](screenshots/docker-ps.png)

**GitHub webhook**
![Webhook](screenshots/webhook-green.png)

## Challenges and fixes

- **Jenkins couldn't find the branch:** the job defaulted to `master` while the repo used `main`. Fixed the Branch Specifier.
- **Docker permission denied in Jenkins:** added the `jenkins` user to the `docker` group and restarted Jenkins.

## Future improvements

- Push images to Docker Hub or AWS ECR
- HTTPS with Let's Encrypt
- Provision infrastructure with Terraform
- Monitoring with CloudWatch

## Run locally (no AWS needed)

```bash
git clone https://github.com/aniketr9986/devops-cicd-website.git
cd devops-cicd-website
docker build -t devops-website .
docker run -d -p 8081:80 devops-website
```

Open http://localhost:8081

## Why these choices

- **Docker:** the same image runs identically on any machine, and each build is tagged so an older version can be started again if a release breaks.
- **Nginx reverse proxy:** keeps the app container off port 80 and is the place to add HTTPS or more apps later.
- **Jenkinsfile (pipeline as code):** the pipeline is versioned in Git together with the application.
- **Health check stage:** a broken deployment fails the build instead of silently going live.

## Security notes

- SSH (port 22) is restricted to my IP.
- The Jenkins dashboard is protected by an admin login.
- No keys, tokens or passwords are stored in the repository.

## What I learned

- How a CI/CD flow connects source control, build, containers and deployment end to end.
- Writing a declarative Jenkins pipeline and debugging build failures from the console output.
- Running and troubleshooting Docker, Nginx and Jenkins on a Linux server.
