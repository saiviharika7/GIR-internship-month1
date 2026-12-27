**Name:** Chitneni Sai Viharika  
**ID:** STU-00058  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** Jenkins Node & Docker Push

# Day 22 & 23 – Jenkins Node & Docker Push

## Introduction

Jenkins is an automation tool used to build, test, and deploy applications. It supports distributed builds through nodes, allowing tasks to run on different machines.

Docker is used to package applications into containers. Jenkins can automate the process of building Docker images and pushing them to Docker Hub, making them available for reuse and deployment.

## Jenkins Nodes

Jenkins uses a distributed architecture to execute build tasks.

- **Controller:** The main Jenkins server that manages configurations, jobs, and build scheduling.
- **Agent:** A machine connected to the controller that executes assigned build tasks.
- **Node:** A machine configured to participate in Jenkins build execution.
- **Executor:** A slot that allows a node to run a build task.

## Docker Push Using Jenkins

Docker images can be built and pushed to Docker Hub through a Jenkins pipeline.

The general process includes:
1. Configuring Docker credentials in Jenkins.
2. Building a Docker image.
3. Assigning a suitable image tag.
4. Logging in to Docker Hub.
5. Pushing the image to the repository.
6. Verifying the image on Docker Hub.


## Practical Implementation


**Step 1:** 

-stop the instance and allocate Elastic IP address.

<img width="1920" height="1080" alt="Screenshot (220) - Copy" src="https://github.com/user-attachments/assets/edf108f3-ce73-4bb7-b0db-df9806ddd736" />

<img width="1917" height="862" alt="Screenshot 2026-12-27 171702" src="https://github.com/user-attachments/assets/ad25fb42-8d7b-48cb-8b0f-1be5d23290c0" />

-Even after the instance is stopped we can see the IP address.
<img width="1913" height="892" alt="Screenshot 2026-12-27 171844" src="https://github.com/user-attachments/assets/0e34393e-2106-4260-9821-d230192f8271" />


**Step 2:** Navigate to Manage Jenkins.

**Step 3:** Open the Nodes section.

**Step 4:** Explore the existing Jenkins controller node.

**Step 5:** Select the option to create a new node.

**Step 6:** Enter the required node name.

**Step 7:** Configure the node details and number of executors.

**Step 8:** Configure the remote root directory.

**Step 9:** Select the required launch method.

**Step 10:** Save the node configuration.

**Step 11:** Verify the node connection status.

**Step 12:** Check the node details in the Jenkins Dashboard.

### Part B – Docker Build and Push Using Jenkins

**Step 13:** Open the required project repository.

**Step 14:** Configure the Docker-related requirements.

**Step 15:** Create or update the Jenkins Pipeline configuration.

**Step 16:** Configure the Docker build instructions.

**Step 17:** Build the Docker image.

**Step 18:** Verify the created Docker image.

**Step 19:** Configure Docker Hub credentials in Jenkins.

**Step 20:** Configure the Docker image tag.

**Step 21:** Add the Docker login step to the pipeline.

**Step 22:** Configure the Docker push command.

**Step 23:** Execute the Jenkins Pipeline.

**Step 24:** Verify the pipeline execution through the build logs.

**Step 25:** Open Docker Hub and verify the pushed image.

## Conclusion

Jenkins nodes help distribute build tasks across machines, while Docker integration enables automated image creation and publishing. Together, they support an efficient CI/CD workflow.
