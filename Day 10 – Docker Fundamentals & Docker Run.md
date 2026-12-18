**Name:** Chitneni Sai Viharika  
**ID:** STU-00058  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:**  Docker Fundamentals & Docker Run    

# Day 10 – Docker Fundamentals & Docker Run

## 1. Introduction

Docker is an open-source platform used to develop, package, and run applications inside containers. It helps developers run applications consistently across different environments without worrying about differences in system configurations.

Docker uses containerization to make applications portable, lightweight, and easy to deploy.

## 2. Docker Engine

Docker Engine is the core component responsible for creating and managing Docker containers.

It consists of three main components:

- **Docker Client:** Allows users to interact with Docker through commands.
- **Docker Daemon:** Runs in the background and manages images, containers, and networks.
- **Docker REST API:** Enables communication between the Docker client and daemon.

## 3. Docker Images

A Docker image is a read-only template that contains the application code, dependencies, libraries, and configuration required to run an application.

Images are used to create containers.

## 4. Docker Containers

A Docker container is a running instance of a Docker image. It provides an isolated environment in which an application can execute.

Containers are lightweight and share the host operating system kernel.

## 5. Difference Between Docker Image and Container

| Docker Image | Docker Container |
|---|---|
| It is a template. | It is an instance of an image. |
| It is read-only. | It can run applications and maintain runtime changes. |
| Used to create containers. | Used to execute applications. |
| Created using a Dockerfile. | Created using commands such as `docker run`. |

## 6. Docker Run Command

The `docker run` command is used to create and start a container from a Docker image.

**Example:**
```bash
docker run hello-world
```

This command downloads the image if it is not available locally and runs the container.

## 7. Docker Port Mapping

Port mapping connects a port on the host machine to a port inside a Docker container. It allows users to access an application running inside the container through a browser.

**Syntax:**
```bash
docker run -p host_port:container_port image_name
```

The `-p` option is used to map the ports.

## 8. Practical Implementation

### Step 1: Installing Docker and Checking the Dockerfile

Docker was installed and the contents of the Dockerfile were displayed using the `cat Dockerfile` command.

The `hello-world` image was executed to verify that Docker was working correctly.

**Command:**
```bash
cat Dockerfile
docker run hello-world
```

<img width="1920" height="1080" alt="Screenshot (191)" src="https://github.com/user-attachments/assets/2f13fbb6-c419-459e-9555-0e6272dc796d" />


### Step 2: Building a Docker Image

The Docker image was created using the `docker build` command with the name `workshop-app` and tag `version1`.

**Command:**
```bash
docker build -t workshop-app:version1 .
```

<img width="1920" height="1080" alt="Screenshot (192)" src="https://github.com/user-attachments/assets/708d3294-25dc-464b-93ba-a2928ebf2654" />


### Step 3: Running the Docker Image

The newly created image was executed using the `docker run` command to start a container.

<img width="1920" height="1080" alt="Screenshot (193)" src="https://github.com/user-attachments/assets/976ca2c1-2b1c-4211-bccb-02e64a81d7a8" />


### Step 4: Stopping and Removing the Container and Image

The running container was stopped using its container ID. The Docker image was then removed, and the available containers and images were checked using Docker commands.

**Commands:**
```bash
docker ps
docker stop <container_id>
docker rmi workshop-app:version1
docker ps -a
docker images
```


### Step 5: Rebuilding the Docker Image

The Docker image was built again using the same image name and tag. The `docker images` command was used to verify that the image was available.

**Command:**
```bash
docker build -t workshop-app:version1 .
docker images
```

<img width="1920" height="1080" alt="Screenshot (195)" src="https://github.com/user-attachments/assets/69c997aa-c18d-43dc-bfbd-6225ce59681f" />


### Step 6: Running the Container with Port Mapping

A container named `workshop` was started in detached mode with port mapping. This allowed the application running inside the container to be accessed through the host machine.

**Command:**
```bash
docker run --name workshop -p <host_port>:<container_port> -d workshop-app:version1
```

### Step 7: Accessing the Application Through a Browser

The mapped port was used to access the application through the browser. The workshop registration portal opened successfully, confirming that the application was running inside the Docker container.

<img width="1920" height="1080" alt="Screenshot (196)" src="https://github.com/user-attachments/assets/1f6be564-020c-4e36-86e1-19c3ae1962c8" />


### Step 8: Stopping the Docker Container

After verifying the application, the running container was stopped using the `docker stop` command.

**Command:**
```bash
docker stop workshop
```

<img width="903" height="127" alt="Screenshot 2026-12-17 224538" src="https://github.com/user-attachments/assets/e1449611-eaa5-4e20-961a-414af550da5a" />

### Step 9: Verifying Application Shutdown

After stopping the container, the browser was refreshed. The registration portal was no longer accessible through the mapped port, confirming that the container had stopped.

<img width="1920" height="1080" alt="Screenshot (198)" src="https://github.com/user-attachments/assets/2a120092-93bb-40cc-8284-76e1246cd481" />


## 9. Conclusion

In this session, I learned the fundamentals of Docker, including Docker Engine, images, and containers. I practised building and running Docker images, managing containers, removing images, and mapping ports. I also accessed a registration application through a browser and verified how stopping a container affects application availability.

This practical session helped me understand how Docker simplifies application deployment and provides an isolated environment for running applications.
