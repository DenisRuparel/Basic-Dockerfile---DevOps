# 🚀 Basic Dockerfile

A simple Docker project that demonstrates how to build a Docker image using a minimal base image and print a message when the container runs.

🔗 **Project Reference:**  
https://roadmap.sh/projects/basic-dockerfile

---

## 📌 Project Description

This project focuses on creating a **basic Dockerfile** that builds a Docker image using **Alpine Linux**.  
When the container is executed, it prints a message to the console and exits immediately.

**Expected Output:**
Hello, Captain!


---

## 🛠 Requirements

- Dockerfile must be named **Dockerfile**
- Dockerfile must be located in the **root directory**
- Base image: `alpine:latest`
- Only **one instruction** to print the output

---

## 📄 Dockerfile

```dockerfile
FROM alpine:latest
CMD echo "Hello, Captain!"

🏗 Build the Docker Image

Run the following command from the project root:

docker build -t basic-dockerfile .

▶️ Run the Docker Container
docker run basic-dockerfile

Output
Hello, Captain!

🎯 Learning Objectives

Understand Dockerfile structure

Learn how Docker images are built

Use a lightweight base image (Alpine)

Execute commands using CMD

Build and run containers locally

📚 References

Roadmap.sh Project:
https://roadmap.sh/projects/basic-dockerfile

Docker Documentation:
https://docs.docker.com
