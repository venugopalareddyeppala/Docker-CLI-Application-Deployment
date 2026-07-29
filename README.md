# 🚀 Docker CLI Application Deployment (Without Dockerfile)

<p align="center">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker%20CLI-000000?style=for-the-badge&logo=gnubash&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker%20Hub-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/docker/docs/main/images/engine-components-flow.png" width="850">
</p>

---

# 📌 Project Overview

This project demonstrates how to deploy a simple web application using **Docker CLI commands only**, without using a **Dockerfile** or **Docker Compose**. The project covers pulling images, creating containers, deploying a custom HTML page, creating a custom Docker image, pushing it to Docker Hub, and running a new container from the custom image.

---

# 📚 Docker Concepts

## 🐳 What is Docker?

Docker is an open-source containerization platform that enables developers to package applications and their dependencies into lightweight, portable containers. Containers ensure applications run consistently across different environments.

---

## 📦 Docker Image

A Docker Image is a read-only template used to create Docker containers. It contains the application, libraries, dependencies, and configuration required to run the application.

**Examples:**

- Nginx
- Apache HTTP Server
- Python
- MySQL

---

## 📦 Docker Container

A Docker Container is a running instance of a Docker Image. Containers are isolated, lightweight, and portable.

**Example:**

```bash
docker run nginx
```

---

## ☁️ Docker Hub

Docker Hub is the official cloud repository used to store, share, download, and manage Docker images. Users can pull existing images and push their own custom images.

---

## 💻 Docker CLI

Docker CLI (Command Line Interface) is used to interact with Docker Engine through commands.

**Common Commands**

```bash
docker pull
docker run
docker ps
docker images
docker stop
docker start
docker logs
docker inspect
docker commit
docker push
```

---

## 🌐 Port Mapping

Port mapping connects a host machine port to a container port, allowing applications inside the container to be accessed from the host.

**Example**

```bash
docker run -d --name my-nginx -p 8080:80 nginx
```

- Host Port: **8080**
- Container Port: **80**

Access the application:

```
http://localhost:8080
```

---

## 🔄 Container Lifecycle

```
Create
   │
   ▼
Run
   │
   ▼
Stop
   │
   ▼
Start
   │
   ▼
Restart
   │
   ▼
Remove
```

The lifecycle describes how a Docker container is created, executed, managed, and removed.

---

# 🎯 Objective

- Learn Docker architecture and containerization.
- Pull Docker images from Docker Hub.
- Create and manage Docker containers using Docker CLI.
- Deploy a custom HTML application.
- Create a custom Docker image using `docker commit`.
- Push the image to Docker Hub.
- Verify the deployment using a new container.

---

# 🛠 Technologies Used

- Docker Desktop
- Docker CLI
- Docker Hub
- Nginx
- HTML

---

# 🏗 Docker Architecture

```
Docker Client
      │
      ▼
Docker Daemon
      │
 ┌────┴─────┐
 │          │
Images   Containers
      │
      ▼
 Docker Host
      │
      ▼
 Docker Hub
```

---

# 📂 Project Structure

```
Docker-CLI-Application/
│
├── README.md
├── index.html
└── Screenshots/
    ├── docker-desktop.png
    ├── docker-hub.png
    ├── docker-ps.png
    ├── docker-images.png
    ├── docker-logs.png
    ├── browser-output.png
    ├── custom-image.png
    └── running-container.png
```

---

# 📥 Pull Docker Image

```bash
docker pull nginx
```

---

# ▶ Run Docker Container

```bash
docker run -d --name my-nginx -p 8080:80 nginx
```

Open your browser:

```
http://localhost:8080
```

---

# 📄 Deploy Custom HTML Page

```bash
docker cp index.html my-nginx:/usr/share/nginx/html/index.html
```

Refresh the browser to verify the updated webpage.

---

# 🔍 Verify Container

```bash
docker ps

docker images

docker logs my-nginx

docker inspect my-nginx
```

---

# 🔄 Manage Container

```bash
docker stop my-nginx

docker start my-nginx
```

---

# 📦 Create Custom Docker Image

```bash
docker commit my-nginx venu-nginx:v1
```

Verify:

```bash
docker images
```

---

# ☁ Push Image to Docker Hub

```bash
docker login

docker tag venu-nginx:v1 <dockerhub-username>/venu-nginx:v1

docker push <dockerhub-username>/venu-nginx:v1
```

---

# 🚀 Run Container from Docker Hub Image

```bash
docker stop my-nginx

docker rm my-nginx

docker run -d --name venu-hub-ng -p 8080:80 <dockerhub-username>/venu-nginx:v1
```

---

# 📸 Screenshots

Add your screenshots inside the **Screenshots** folder.

```
Screenshots/
│
├── Docker Desktop
├── Docker Hub Repository
├── Docker Pull Images
├── Running Containers
├── Browser Output
├── docker ps
├── docker images
├── docker logs
├── docker inspect
├── Custom Docker Image
└── Running Container
```

---

# 📚 Docker Commands Used

```bash
docker --version

docker info

docker pull nginx

docker images

docker run -d --name my-nginx -p 8080:80 nginx

docker cp index.html my-nginx:/usr/share/nginx/html/index.html

docker ps

docker logs my-nginx

docker inspect my-nginx

docker stop my-nginx

docker start my-nginx

docker commit my-nginx venu-nginx:v1

docker login

docker tag venu-nginx:v1 <dockerhub-username>/venu-nginx:v1

docker push <dockerhub-username>/venu-nginx:v1

docker stop my-nginx

docker rm my-nginx

docker run -d --name venu-hub-ng -p 8080:80 <dockerhub-username>/venu-nginx:v1
```

---

# 🔗 Docker Hub Repository

```
https://hub.docker.com/repository/docker/venugopalareddy/venu-nginx
```

---

# ✅ Project Outcome

Successfully deployed a Dockerized Nginx application using Docker CLI without a Dockerfile or Docker Compose. Managed the complete container lifecycle, created a custom Docker image using `docker commit`, pushed it to Docker Hub, and verified the application by running a new container from the custom image.

---

## 👨‍💻 Author

**Eppala Venu Gopala Reddy**

- GitHub: https://github.com/venugopalareddyeppala
- Docker Hub: https://hub.docker.com/u/venugopalareddy