# Personal Portfolio Website – AWS Deployment & Docker Containerization

## Project Description

This project involves developing and deploying a personal portfolio website using **Amazon Web Services (AWS)** and **Docker**.

Initially, the website was deployed using AWS S3 Static Website Hosting. As an extension of this project, I containerized the same website using Docker to explore containerization, networking, volumes, and container management.

The website introduces my technical background, skills, projects, and contact information.

## Technologies Used

- HTML
- CSS
- JavaScript
- Amazon Web Services (AWS)
- Docker
- Docker Compose
- Nginx Alpine
- Git and GitHub

## Part 1: AWS Deployment

### AWS Services Used

- **Amazon S3:** Used to store website files and host the static website.
- **AWS IAM:** Used to manage permissions and access securely.

### Deployment Process

1. Created an S3 bucket named `poojani-portfolio-assets-2026`.
2. Uploaded the website files (HTML, CSS, and JavaScript).
3. Enabled static website hosting in the S3 bucket.
4. Configured the required bucket permissions.
5. Accessed the website through the S3 website endpoint.
6. Verified that the deployed portfolio website was accessible.

### Live Website URL

[Visit My Portfolio Website – AWS S3](http://poojani-portfolio-assets-2026.s3-website-ap-southeast-2.amazonaws.com/)

### Security Practices

- Used IAM roles and permissions to manage AWS access.
- Avoided uploading AWS credentials, passwords, and secret keys to GitHub.
- Configured access permissions for website hosting.

### Cost Management

- Monitored AWS resource usage.
- Used AWS Free Tier or available credits where eligible.
- Avoided keeping unnecessary AWS resources running.

## Part 2: Docker Containerization

### Docker Implementation

The same portfolio website was containerized using Docker, with Nginx Alpine serving the static website files.

### Dockerfile

Created a Dockerfile to:

- Use Nginx Alpine as the base image.
- Copy website files into the Nginx web server directory.
- Prepare the image to serve the portfolio website.

### Docker Implementation Process

1. Created a Dockerfile for the portfolio website.
2. Built a Docker image using `docker build`.
3. Created and ran a Docker container.
4. Configured port mapping to access the website through `localhost`.
5. Created a custom Docker bridge network named `poojani-network`.
6. Connected the container to the custom network.
7. Configured a bind mount to connect the local website folder to the container.
8. Used read-only volume mounting to prevent the container from modifying the local website files.
9. Tagged and published the Docker image to Docker Hub.
10. Created a Docker Compose configuration using YAML to simplify container management.

### Docker Image

**Docker Hub Repository:**

[View Docker Hub Repository – poojani-portfolio](https://hub.docker.com/r/yasandara/poojani-portfolio)

**Image:** `yasandara/poojani-portfolio:latest`

### Running the Website with Docker

Build the Docker image:

```bash
docker build -t poojani-portfolio .
```

Run the container:

```bash
docker run -d -p 8080:80 --name poojani-portfolio-container poojani-portfolio
```

### Running the Website with Docker Compose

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

[http://localhost:8081](http://localhost:8081)

## Learning Outcomes

Through this project, I gained practical experience with:

### AWS

- AWS S3 static website hosting.
- Basic IAM concepts.
- Cloud storage and website deployment.
- Basic cloud security and cost management.

### Docker

- Docker images, containers, and Dockerfiles.
- Building and running Docker images.
- Docker networking and bridge networks.
- Port mapping and container connectivity.
- Docker volumes and bind mounts.
- Publishing images to Docker Hub.
- Docker Compose and YAML configuration.
- Troubleshooting container and port allocation issues.

### General Skills

- Git and GitHub repository management.
- Practical problem-solving and debugging.
- Understanding different approaches to application deployment.

## Challenges Faced

During the implementation, I encountered and resolved several practical challenges:

- Understanding the relationship between Docker images and containers.
- Configuring Docker networking and port mapping.
- Setting up bind mounts correctly.
- Resolving port allocation conflicts when running containers through Docker Compose.
- Understanding how YAML configuration simplifies container management.

Working through these challenges helped strengthen my practical understanding of containerization and deployment.

## Conclusion

This project provided an opportunity to explore two approaches to deploying the same web application: AWS S3 static website hosting and Docker containerization.

It strengthened my understanding of cloud computing, containerization, application deployment, and basic DevOps practices.
