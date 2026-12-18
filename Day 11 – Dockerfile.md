**Name:** Chitneni Sai Viharika  
**ID:** STU-00058  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:**  Dockerfile

# Day 11 – Dockerfile

## 1. Introduction

A Dockerfile is a text file that contains a set of instructions used to build a Docker image. It defines the base image, working directory, application files, dependencies, and commands required to run an application.

Dockerfiles help create consistent and reproducible application environments. Instead of manually configuring a container every time, we can define the required setup once and build an image from it.

## 2. Dockerfile Instructions

The following instructions are commonly used while creating a Dockerfile.

### FROM
Specifies the base image from which the new Docker image is created. It provides the required environment and tools.

### WORKDIR
Sets the working directory inside the container. All subsequent commands are executed relative to this directory.

### COPY
Copies files and directories from the host system into the Docker image.

### RUN
Executes commands during the image-building process. It is commonly used to install dependencies and build applications.

### CMD
Specifies the default command to execute when a container starts. It can be overridden when running the container.

### ENTRYPOINT
Defines the main executable that runs when the container starts. It is useful for specifying how an application should be launched.

### LABEL
Adds metadata to a Docker image, such as maintainer information.

### EXPOSE
Documents the port on which the application listens inside the container. It does not automatically publish the port to the host machine.

## 3. Docker Build Command

The `docker build` command is used to create a custom Docker image using the instructions provided in a Dockerfile.

**Syntax:**
```bash
docker build -t image_name:tag .
```

- `-t` assigns a name and tag to the image.
- `.` specifies the current directory as the build context.

## 4. Practical Implementation

### Step 1: Connecting to the EC2 Instance

Opened the AWS EC2 instance connection details and copied the required PEM key for connecting to the instance.


### Step 2: Connecting to the Instance

Connected to the EC2 instance using the PEM key through Git Bash. After establishing the connection, navigated to the `workshop` project directory.

<img width="1920" height="1080" alt="Screenshot (200)" src="https://github.com/user-attachments/assets/9fcfc03a-742e-4d78-8afd-2fdbce6768b1" />


### Step 3: Searching for Maven on Docker Hub

Opened the Docker Hub website and searched for the Maven image. Explored the available Maven versions to select a suitable base image for the project.

**Screenshot 3 – Searching for Maven on Docker Hub**

<img width="1920" height="1080" alt="Screenshot (202)" src="https://github.com/user-attachments/assets/8ce6d3ca-837a-413a-b698-dae0d793b084" />

### Step 4: Selecting the Maven Base Image

Selected the Maven image with the tag `4.0.0-rc-7-eclipse-temurin-25-alpine`. This image provides Maven and Java 25 in an Alpine-based environment.

The image reference was copied for use in the Dockerfile.

<img width="1920" height="1080" alt="Screenshot (203)" src="https://github.com/user-attachments/assets/f1ccb23a-d8bb-4b9d-9d36-d5e46eec1c44" />


### Step 5: Preparing a New Dockerfile

Renamed the existing Dockerfile to `Dockerfile-ORJF` to preserve the original file. Then opened a new Dockerfile using the Nano text editor.

**Commands:**
```bash
mv Dockerfile Dockerfile-ORJF
nano Dockerfile
```

<img width="1920" height="1080" alt="Screenshot (201)" src="https://github.com/user-attachments/assets/1b22e43e-d3f7-4c78-861c-a19c4e530b5e" />


### Step 6: Writing Dockerfile Instructions

Added the required instructions in the Nano editor to define the application environment and build process.

**Dockerfile:**
```dockerfile
FROM maven:4.0.0-rc-7-eclipse-temurin-25-alpine

LABEL maintainer="Viharika"

WORKDIR /App

COPY . .

RUN mvn clean package

RUN cp target/workshop-app.jar /App

EXPOSE 8081

ENTRYPOINT ["java", "-jar", "workshop-app.jar"]
```

**Explanation of the Dockerfile:**

- `FROM` selects the Maven and Java base image.
- `LABEL` specifies the maintainer information.
- `WORKDIR` creates and sets `/App` as the working directory.
- `COPY` copies the project files into the image.
- `RUN mvn clean package` builds the application and generates the JAR file.
- `RUN cp target/workshop-app.jar /App` copies the generated JAR file into the application directory.
- `EXPOSE 8081` documents the application port.
- `ENTRYPOINT` starts the Spring Boot application using the generated JAR file.

<img width="1920" height="1080" alt="Screenshot (204)" src="https://github.com/user-attachments/assets/ec7d8e63-dbb0-4928-b3a7-1388f85ae247" />


### Step 7: Verifying the Dockerfile

After saving the Dockerfile, displayed its contents using the `cat Dockerfile` command to verify that all instructions were added correctly.

**Command:**
```bash
cat Dockerfile
```

### Step 8: Building the Custom Docker Image

Used the Docker build command to create a new image for the workshop application with the version 2 tag.

**Command:**
```bash
docker build -t workshop:v2 .
```

<img width="1846" height="926" alt="Screenshot 2026-12-18 220453" src="https://github.com/user-attachments/assets/701b0ea1-26be-48a5-95f4-46c9fefdb95b" />


### Step 9: Running the Custom Image

After successfully building the image, executed it using the `docker run` command to start the workshop application inside a container.

<img width="1780" height="585" alt="Screenshot 2026-12-18 220601" src="https://github.com/user-attachments/assets/d9e76a7a-78c3-45b0-a0af-d4d9553c4dca" />


### Step 10: Accessing the Registration Portal

Opened the application through the browser using the mapped port. The workshop registration portal was displayed successfully, confirming that the application was running inside the Docker container.

<img width="1880" height="915" alt="Screenshot 2026-12-18 220618" src="https://github.com/user-attachments/assets/3d1e3a8e-f453-4f63-864b-abb489b87351" />


### Step 11: Accessing the Running Container

Used the `docker exec` command with the container ID to enter the running container and access its internal environment through the Bash shell.

**Command:**
```bash
docker exec -it <container_id> /bin/bash
```

<img width="1570" height="460" alt="Screenshot 2026-12-18 220634" src="https://github.com/user-attachments/assets/baac72d3-41ab-4e3b-afbe-49f10877cd51" />


## 5. Conclusion

In this session, I learned how to create and use a Dockerfile to build a custom Docker image. I explored important Dockerfile instructions such as FROM, WORKDIR, COPY, RUN, CMD, ENTRYPOINT, LABEL, and EXPOSE. I also practised selecting a Maven base image, writing Dockerfile instructions, building a custom image, running the application, accessing the registration portal, and entering the running container using Docker exec.

This practical session helped me understand how Dockerfiles automate application setup and make application deployment easier and more consistent.
