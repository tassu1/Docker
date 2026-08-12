# Hello Docker 🐳

A simple Node.js + Express application containerized with Docker.

This project is my first hands-on Docker project, built to understand the fundamentals of Docker images, containers, Dockerfiles, and port mapping.

## 🚀 Tech Stack

* Node.js
* Express.js
* Docker

## 📁 Project Structure

```text
hello-docker/
├── app.js
├── package.json
├── package-lock.json
├── Dockerfile
├── .dockerignore
├── .gitignore
└── README.md
```

## 🐳 Dockerfile Concepts

This project covers the basic Dockerfile instructions:

* `FROM` — defines the base Node.js image
* `WORKDIR` — sets the working directory inside the container
* `COPY` — copies project files into the image
* `RUN` — executes commands while building the image
* `EXPOSE` — documents the application's listening port
* `CMD` — defines the default command used to start the application

## ⚙️ Run Locally Without Docker

Clone the repository:

```bash
git clone <your-repository-url>
cd hello-docker
```

Install dependencies:

```bash
npm install
```

Start the application:

```bash
node app.js
```

Open:

```text
http://localhost:3000
```

## 🐳 Run With Docker

### Build the image

```bash
docker build -t hello-docker .
```

### Run the container

```bash
docker run -p 3000:3000 hello-docker
```

The application will be available at:

```text
http://localhost:3000
```

## 🔍 Useful Docker Commands

Check available images:

```bash
docker images
```

Check running containers:

```bash
docker ps
```

Check all containers:

```bash
docker ps -a
```

Stop a running container:

```bash
docker stop <container-id>
```

Remove a container:

```bash
docker rm <container-id>
```

Remove an image:

```bash
docker rmi hello-docker
```

## 🎯 What I Learned

* Docker images vs containers
* Creating a Dockerfile
* Building a Docker image
* Running a container
* Mapping container ports to the host
* Installing dependencies inside a Docker image
* Basic Docker container management

## 📌 Next Steps

This project is the first step in a hands-on Docker learning series.

Future projects will explore:

* Docker volumes
* Environment variables
* Docker networking
* PostgreSQL with Docker
* Redis with Docker
* Docker Compose
* Multi-stage builds
* Production-ready Docker images
* Node.js + Redis + BullMQ architectures
