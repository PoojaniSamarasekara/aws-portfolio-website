# Personal Portfolio Website – AWS Deployment, Docker Containerization & CI/CD

## Project Description

This project involves developing and deploying a personal portfolio website using **Amazon Web Services (AWS)** and **Docker**, with an automated CI/CD pipeline using **GitHub Actions**.

Initially, the portfolio website was deployed using AWS S3 Static Website Hosting. As an extension, I containerized the same website using Docker and explored container management, networking, volumes, and Docker Compose.

Finally, I implemented a GitHub Actions CI/CD workflow to automate Docker image building, testing, and publishing to Docker Hub.

The website introduces my technical background, skills, projects, and contact information.

## Technologies Used

- HTML
- CSS
- JavaScript
- Amazon Web Services (AWS)
- Amazon S3
- AWS IAM
- Docker
- Docker Compose
- Nginx Alpine
- Git and GitHub
- GitHub Actions
- YAML
- Docker Hub

---

# Part 1: AWS Deployment

## AWS Services Used

- **Amazon S3:** Used to store website files and host the static website.
- **AWS IAM:** Used to manage permissions and access securely.

## Deployment Process

1. Created an S3 bucket named `poojani-portfolio-assets-2026`.
2. Uploaded the website files (HTML, CSS, and JavaScript).
3. Enabled static website hosting in the S3 bucket.
4. Configured the required bucket permissions.
5. Accessed the website through the S3 website endpoint.
6. Verified that the deployed portfolio website was accessible.

## Live Website URL

[Visit My Portfolio Website – AWS S3](http://poojani-portfolio-assets-2026.s3-website-ap-southeast-2.amazonaws.com/)

## Security Practices

- Configured the required access permissions for website hosting.
- Avoided uploading AWS credentials, passwords, and secret keys to GitHub.
- Followed basic access management practices.

## Cost Management

- Monitored AWS resource usage.
- Used available AWS credits where eligible.
- Avoided keeping unnecessary AWS resources running.

---

# Part 2: Docker Containerization

## Docker Implementation

The same portfolio website was containerized using Docker, with **Nginx Alpine** serving the static website files.

## Dockerfile

Created a Dockerfile to:

- Use Nginx Alpine as the base image.
- Copy website files into the Nginx web server directory.
- Prepare the image to serve the portfolio website.

## Docker Implementation Process

1. Created a Dockerfile for the portfolio website.
2. Built a Docker image using `docker build`.
3. Created and ran a Docker container.
4. Configured port mapping to access the website through localhost.
5. Created a custom Docker bridge network named `poojani-network`.
6. Connected the container to the custom network.
7. Configured a bind mount to connect the local website folder to the container.
8. Used read-only volume mounting to prevent the container from modifying the local website files.
9. Tagged and published the Docker image to Docker Hub.
10. Created a Docker Compose configuration using YAML to simplify container management.

## Docker Image

**Docker Hub Repository:**

[View Docker Hub Repository – poojani-portfolio](https://hub.docker.com/r/yasandara/poojani-portfolio)

**Image Name:**

`yasandara/poojani-portfolio:latest`

## Running the Website with Docker

Build the Docker image:

```bash
docker build -t poojani-portfolio .
```

Run the container:

```bash
docker run -d -p 8080:80 --name poojani-portfolio-container poojani-portfolio
```

The website can be accessed at:

`http://localhost:8080`

## Running the Website with Docker Compose

Docker Compose was used to define and manage the application using a YAML configuration file (`docker-compose.yml`).

Start the application:

```bash
docker compose up -d
```

Check running containers:

```bash
docker compose ps
```

Stop and remove Compose-managed containers:

```bash
docker compose down
```

The Docker Compose configuration defines the image, container name, port mapping, volume, and custom network.

The website can be accessed locally at:

`http://localhost:8081`

---

# Part 3: CI/CD Automation Using GitHub Actions

## GitHub Actions Implementation

Implemented a CI/CD pipeline using **GitHub Actions** to automate the Docker image build, testing, and publishing process.

The workflow is configured using a YAML file located at:

`.github/workflows/docker-ci.yml`

## CI/CD Workflow

The pipeline is triggered when changes are pushed to the GitHub repository's `main` branch.

The workflow includes the following steps:

1. Checks out the latest source code from the GitHub repository.
2. Sets up Docker Buildx for building Docker images.
3. Builds the Docker image.
4. Executes the configured build and test steps.
5. Authenticates with Docker Hub using GitHub repository secrets.
6. Tags and publishes the Docker image to Docker Hub.

## GitHub Repository Secrets

Configured the following repository secrets to securely authenticate with Docker Hub:

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`

The Docker Hub access token was configured with the required Read and Write permissions.

Sensitive credentials were stored in GitHub Actions Secrets rather than being included in the workflow file or source code.

## Automated Docker Image Publishing

After a successful workflow execution, the Docker image is published to:

[Docker Hub – yasandara/poojani-portfolio](https://hub.docker.com/r/yasandara/poojani-portfolio)

**Published Image:**

`yasandara/poojani-portfolio:latest`

The successful GitHub Actions workflow runs verified the automated build, test, and publishing process.

---

# Learning Outcomes

Through this project, I gained practical experience with the following concepts.

## AWS

- AWS S3 static website hosting.
- Basic IAM and access management concepts.
- Cloud storage and website deployment.
- Basic cloud security and cost management.

## Docker

- Docker images, containers, and Dockerfiles.
- Building and running Docker images.
- Docker networking and bridge networks.
- Port mapping and container connectivity.
- Docker volumes and bind mounts.
- Publishing images to Docker Hub.
- Docker Compose and YAML configuration.

## CI/CD and DevOps

- Understanding Continuous Integration and Continuous Deployment.
- Creating automated workflows using GitHub Actions.
- Writing YAML workflow configurations.
- Automating Docker image builds and testing.
- Publishing Docker images automatically to Docker Hub.
- Managing sensitive credentials using GitHub repository secrets.
- Reviewing workflow execution logs and troubleshooting errors.

## General Skills

- Git and GitHub repository management.
- Practical problem-solving and debugging.
- Understanding different approaches to application deployment.
- Working with automation and basic DevOps practices.

---

# Challenges Faced

During the implementation, I encountered and resolved several practical challenges:

- Understanding the relationship between Docker images and containers.
- Configuring Docker networking and port mapping.
- Setting up bind mounts correctly.
- Resolving port allocation conflicts when running containers through Docker Compose.
- Understanding how YAML configuration simplifies container management.
- Configuring GitHub Actions workflows for Docker image building and publishing.
- Resolving Docker Hub authentication and access-token permission issues.
- Managing credentials securely through GitHub repository secrets.

Working through these challenges helped strengthen my practical understanding of containerization, automation, and deployment.

---

# Conclusion

This project provided an opportunity to explore different approaches to deploying the same web application using AWS S3 and Docker.

By extending the project with Docker Compose and GitHub Actions, I gained practical experience in containerization, automated builds, testing, and Docker image publishing.

Overall, this project strengthened my understanding of cloud computing, containerization, CI/CD automation, and fundamental DevOps practices.

---

## Project Links

- **GitHub Repository:** https://github.com/PoojaniSamarasekara/aws-portfolio-website
- **Docker Hub Repository:** https://hub.docker.com/r/yasandara/poojani-portfolio
- **Live AWS Portfolio:** http://poojani-portfolio-assets-2026.s3-website-ap-southeast-2.amazonaws.com/