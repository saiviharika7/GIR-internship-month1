# Day 12 – Docker Image Management & Push

**Name:** Chitneni Sai Viharika  
**ID:** STU-00058  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** Docker Image Management & Push

## 1. Introduction

Docker Image Management involves creating, tagging, storing, removing, and sharing Docker images. Docker Hub is a cloud-based container registry that allows developers to store and distribute Docker images.

Using Docker commands, we can upload locally created images to Docker Hub and download them whenever required.

## 2. Docker Hub

Docker Hub is a cloud-based platform used to store and share Docker images. It provides public and private repositories where users can upload and download container images.

## 3. Docker Image Tags

Docker image tags are used to identify different versions of an image. They help developers manage and distinguish between multiple versions of the same application.

**Example:**
```bash
docker tag workshop:2.0 username/internship:day12
```

## 4. Docker Login

The `docker login` command is used to authenticate with Docker Hub. It allows users to access their repositories and upload or download images.

**Command:**
```bash
docker login -u username
```

Docker Hub credentials or an access token can be used for authentication.

## 5. Docker Push

The `docker push` command uploads a locally available Docker image to a Docker Hub repository.

**Syntax:**
```bash
docker push username/repository:tag
```

## 6. Docker Pull

The `docker pull` command downloads a Docker image from Docker Hub to the local system.

**Syntax:**
```bash
docker pull username/repository:tag
```

## 7. Docker Image Management Commands

| Command | Purpose |
|---|---|
| `docker images` | Lists locally available images. |
| `docker ps` | Displays running containers. |
| `docker ps -a` | Displays all containers. |
| `docker tag` | Creates a new tag for an image. |
| `docker login` | Authenticates with Docker Hub. |
| `docker push` | Uploads an image to Docker Hub. |
| `docker pull` | Downloads an image from Docker Hub. |
| `docker rmi` | Removes a local Docker image. |

## 8. Practical Implementation

### Step 1: Preparing the PEM Key

Opened the required EC2 connection details and copied the PEM key to establish a connection with the EC2 instance.

<img width="1920" height="1080" alt="Screenshot (208)" src="https://github.com/user-attachments/assets/8b8f9dc8-fa89-4255-98c2-d6652aaa82a0" />

### Step 2: Creating a Docker Hub Access Token

Opened the Docker Hub website and generated a new access token. This token was used for authentication while logging in to Docker Hub from the terminal.

<img width="1920" height="1080" alt="Screenshot (209)" src="https://github.com/user-attachments/assets/2da8e798-8396-44b4-97d6-a8c7e13a2e72" />

### Step 3: Connecting to the EC2 Instance

Opened Git Bash and connected to the EC2 instance using the PEM key. After connecting, checked the available Docker images and containers using the following commands.

**Commands:**
```bash
docker images
docker ps
docker ps -a
```

These commands helped verify the existing images and container status.


### Step 4: Logging in to Docker Hub

Logged in to Docker Hub from the Git Bash terminal using the Docker login command and the required credentials or access token.

**Command:**
```bash
docker login -u <username>
```

After successful authentication, checked the available Docker images again.

<img width="1257" height="512" alt="Screenshot 2026-12-20 172542" src="https://github.com/user-attachments/assets/7918d562-0076-44d1-a7d1-dd8071527dcb" />


### Step 5: Tagging the Docker Image

Used the `docker tag` command to assign a new repository name and tag to the existing workshop image. This prepared the image for uploading to Docker Hub.

**Command format:**
```bash
docker tag <local-image>:<tag> <username>/<repository>:<tag>
```


### Step 6: Pushing the Docker Image

Uploaded the newly tagged Docker image to Docker Hub using the `docker push` command. The image layers were transferred to the remote repository.

**Command format:**
```bash
docker push <username>/<repository>:<tag>
```

<img width="1112" height="395" alt="Screenshot 2026-12-20 172604" src="https://github.com/user-attachments/assets/cc6fa6e8-a973-4477-adf6-e9b2c720c297" />


### Step 7: Verifying the Image in Docker Hub

Opened Docker Hub and navigated to the profile repository section. Verified that the workshop image was successfully uploaded and available in the repository.

<img width="1890" height="890" alt="Screenshot 2026-12-20 172620" src="https://github.com/user-attachments/assets/a388844a-9a8a-43e6-9de2-a0e09b836dcb" />


### Step 8: Removing the Local Docker Image

Returned to Git Bash and removed the locally available Docker image. This was done to understand the difference between a local image and an image stored in a remote repository.

**Command:**
```bash
docker rmi <image_id>
```

<img width="1031" height="625" alt="Screenshot 2026-12-20 173558" src="https://github.com/user-attachments/assets/0b4494d9-0b7e-4c9f-8aa7-98b0a2f95caa" />


### Step 9: Verifying the Image in Docker Hub

After removing the local image, returned to Docker Hub and checked the repository again. The uploaded image was still available because removing a local image does not delete the image stored in Docker Hub.

<img width="1901" height="767" alt="Screenshot 2026-12-20 173901" src="https://github.com/user-attachments/assets/1d75b893-70bc-4087-a673-9a304c6cf516" />


### Step 10: Pulling the Docker Image

Opened the uploaded image repository in Docker Hub and copied the pull command provided there.

Executed the command in Git Bash to download the image from Docker Hub back to the EC2 instance.

**Command format:**
```bash
docker pull <username>/<repository>:<tag>
```

<img width="1917" height="822" alt="Screenshot 2026-12-20 174424" src="https://github.com/user-attachments/assets/2f511691-129a-44b3-b71e-618cd51cf074" />


### Step 11: Verifying the Pulled Image

After the pull operation was completed, executed `docker images` to check the locally available images. The downloaded workshop image was displayed successfully.

**Command:**
```bash
docker images
```


### Step 12: Removing Docker Images

Finally, used the Docker image removal command to remove the locally stored images and checked the image list again.

**Command:**
```bash
docker rmi $(docker images -q)
docker images
```

This helped verify the removal of the local images.

<img width="1917" height="948" alt="Screenshot 2026-12-20 174935" src="https://github.com/user-attachments/assets/6eea3c05-f1d8-4265-8439-484d132d48e1" />


## 9. Conclusion

In this session, I learned how to manage and distribute Docker images using Docker Hub. I practised creating access tokens, logging in to Docker Hub, tagging images, pushing images to remote repositories, and pulling them back to the local system.

I also understood that removing a local Docker image does not delete the image stored in Docker Hub. This practical helped me understand how Docker images can be versioned, stored, shared, and retrieved using container registries.
