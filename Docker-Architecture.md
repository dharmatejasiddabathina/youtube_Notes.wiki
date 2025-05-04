# 🐳 Architecture of Docker

Docker makes use of a **client-server architecture**.

---

## 🖥️ Client-Server Architecture

### 🔄 What Is It?

It’s a communication model where:

- **Client**: Sends a request (like asking a question)
- **Server**: Processes it and sends back a response (gives the answer)

They work together over a **network** (like the internet or a local network).

---

### 🎯 Real-Life Example: Google Search

- **Client**: Your web browser (Chrome, Firefox)
- **Server**: Google’s search server  
- You type a query → browser sends request → server processes it → sends results back.

---

## 🐳 Docker's Use of Client-Server Model

- The **Docker client** is the tool you use to run Docker commands  
  (e.g., `docker build`, `docker run`).

- It communicates with the **Docker daemon**, which does the actual work:
  - Building images
  - Running containers
  - Pushing/pulling images

- The client and daemon can run:
  - On the **same machine**, or
  - On **different machines** over a network.

- They communicate via a **REST API** 

  ![alt text](image.png)
  
  
---


# Docker Client

The **Docker Client** is the tool you use to give instructions to Docker. When you type a command (like `docker run` or `docker pull`) in the terminal, the client sends these instructions to the **Docker Daemon**.

- The client can talk to **many daemons**.
- The client’s main job is to help you:
  - Pull Docker images from a **registry**.
  - Run those images on the **Docker host**.

Common commands include:
- `docker build`
- `docker pull`
- `docker run`


---
# What is Docker Daemon?

The **Docker Daemon** is like the "manager" of Docker. It controls everything by communicating with other daemons. It handles important Docker objects like:

- **Images**
- **Containers**
- **Networks**
- **Volumes**

It does this by receiving and processing requests through Docker’s **API**.

---

# Docker Host

A **Docker Host** is a machine that runs multiple Docker containers. It includes:
- Docker Daemon
- Docker Images
- Docker Containers
- Networks
- Storage

---

# Docker Registry

A **Docker Registry** is where Docker images are stored.

- The public Docker registry is called **Docker Hub**, and anyone can use it.
- You can also create your own **private registry**.

Using commands like:
- `docker pull` to **download** images
- `docker push` to **upload**
