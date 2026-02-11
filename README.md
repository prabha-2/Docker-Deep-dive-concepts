# Docker Deep Dive — Production-Oriented Guide

This document is explains **why Docker exists, what problems it actually solves, how it works under the hood**, and how you are expected to use it **in real projects**.

---

## 1. The Problem Docker Solves (Why Docker Exists)

Before Docker, teams had these problems:

* ❌ *"Works on my machine"* — different OS, libraries, versions
* ❌ Manual dependency installation (Node, Java, Python, DBs, etc.)
* ❌ Inconsistent dev, test, and prod environments
* ❌ Slow onboarding (days to set up a project)
* ❌ Heavy Virtual Machines for simple apps

### What Docker Actually Solves

Docker **packages an application + its dependencies + runtime** into a single, portable unit called a **container**.

That means:

* Same behavior on laptop, server, cloud
* No dependency conflicts
* Fast startup (seconds, not minutes)
* Easy CI/CD automation

Docker is **not** about virtualization.
Docker is about **environment standardization and speed**.

---

## 2. Virtual Machines vs Docker 
'
| Aspect         | Virtual Machines  | Docker Containers |
| -------------- | ----------------- | ----------------- |
| Virtualization | Hardware-level    | OS-level          |
| Guest OS       | Required          | Not required      |
| Size           | GBs               | MBs               |
| Startup Time   | Minutes           | Seconds           |
| Performance    | Heavy             | Near-native       |
| Use Case       | Full OS isolation | App isolation     |'

### Core Difference (Important)

* **VMs virtualize hardware**
* **Docker virtualizes the OS kernel**

Docker containers **share the host OS kernel**, which is why they are fast and lightweight.

If you need **different kernels (Windows + Linux)** → VM
If you need **fast, scalable apps** → Docker

---

## 3. Docker Architecture (What Gets Installed When You Install Docker)

When you install Docker, you are **not installing one thing**.
You are installing multiple components.

### 3.1 Docker Engine

The core of Docker.

Includes:

* **Docker Daemon (`dockerd`)** – runs containers
* **Docker REST API** – communication layer
* **Docker CLI (`docker`)** – commands you type

### 3.2 Container Runtime

Docker uses **containerd** (industry standard).

Responsibilities:

* Pull images
* Create containers
* Manage lifecycle (start/stop/delete)

### 3.3 Images

* Read-only templates
* Built from Dockerfiles
* Stored in registries (Docker Hub, ECR, GCR)

### 3.4 Containers

* Running instance of an image
* Has its own filesystem, network, process space

### Architecture Flow

```
Docker CLI → Docker API → Docker Daemon → containerd → runc → Container
```


## 4. Dockerfile Deep Dive 

Example Dockerfile:

```
FROM node:20-alpine
WORKDIR /app
COPY package.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

### Explanation

* `FROM node:20-alpine`

  * Base image
  * Alpine = small, secure

* `WORKDIR /app`

  * Sets working directory inside container
  * Avoids messy paths

* `COPY package.json ./`

  * Copy only dependency file
  * Enables layer caching

* `RUN npm install`

  * Executes at **build time**
  * Installs dependencies into image

* `COPY . .`

  * Copies application source code

* `EXPOSE 3000`

  * Documentation only
  * Does NOT publish ports

* `CMD [...]`

  * Runs when container starts
  * Only ONE CMD allowed

### Important Rule

* `RUN` → build time
* `CMD / ENTRYPOINT` → runtime

Mess this up and your image design is bad.

---

## 5. Key Docker Commands (That Actually Matter)

### Image Commands

```
docker build -t app:1.0 .
docker images
docker rmi image_id
```

### Container Commands

```
docker run -d -p 3000:3000 --name app app:1.0
docker ps
docker ps -a
docker stop app
docker rm app
```

### Debugging

```
docker logs app
docker exec -it app sh
docker inspect app
```

## 6. Docker Networking (Critical for Microservices)

### Network Types

* **bridge** (default)
* **host**
* **none**
* **custom bridge** (recommended)

### Why Custom Bridge Matters

* Automatic DNS resolution
* Container-to-container communication
* Isolation

Example:

```
docker network create app-net
docker run -d --network app-net --name backend backend-img
docker run -d --network app-net --name frontend frontend-img
```

Now `frontend` can reach `backend` via hostname.

---

## 7. Volumes & Data Persistence

Containers are **ephemeral**.
Delete container = data gone.

### Volume Types

* **Anonymous Volumes**
* **Named Volumes** (recommended)
* **Bind Mounts**

### Named Volume Example

```
docker volume create db-data
docker run -d -v db-data:/var/lib/postgresql/data postgres
```

Use volumes for:

* Databases
* Uploads
* Logs

Never store state inside container filesystem.

---

## 8. Docker Compose (Multi-Container Reality)

Docker Compose solves:

* Multiple containers
* Networking
* Volumes
* Environment variables

### docker-compose.yml Example

```
version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    depends_on:
      - db

  db:
    image: postgres:15
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: appdb
    volumes:
      - db-data:/var/lib/postgresql/data

volumes:
  db-data:
```

### Commands

```
docker compose up -d
docker compose down
docker compose logs
```

Compose is **mandatory** for real projects.

---
