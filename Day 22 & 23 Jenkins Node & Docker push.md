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

#

**Step 2:** 

I checked the images using sudo docker images and removed workshop-app:v1 using sudo docker rmi -f workshop-app:v1. I checked again, and the image was no longer in the list.

<img width="1178" height="312" alt="Screenshot 2026-12-27 173728" src="https://github.com/user-attachments/assets/0ccbc5d0-6b36-4e8d-b2d9-0b61b2e0a8ad" />

#

**Step 3:** 

I added a Docker push stage in the pipeline script. It uses docker-cred to log in to Docker Hub, tag the image and push it.

<img width="1917" height="906" alt="Screenshot 2026-12-27 174144" src="https://github.com/user-attachments/assets/db0e1000-1297-40a8-b6a4-c4a823d00aa7" />

#

**Step 4:** 

I went to Manage Jenkins and selected Credentials under the Security section. This is where the Docker Hub login details are added.

<img width="1917" height="892" alt="Screenshot 2026-12-27 174235" src="https://github.com/user-attachments/assets/82742481-d52f-42f9-8da4-2f01c8f20a62" />

#

**Step 5:** 

In the Add Credentials window, I selected Username with password.

<img width="1166" height="817" alt="Screenshot 2026-12-27 174301" src="https://github.com/user-attachments/assets/d86e2aa5-292a-4b6d-8977-de4e353b9a60" />

#

**Step 6:** 

I entered my username and the password from dockerhub account. I gave the ID as docker-cred and the description as docker-credentials.

<img width="1013" height="887" alt="Screenshot 2026-12-27 174821" src="https://github.com/user-attachments/assets/8bfd22e1-7bfc-4428-a867-b4c8e9dd2b7e" />

#

**Step 7:** 

The docker-cred credential is now showing in the Credentials page. 

<img width="1885" height="503" alt="Screenshot 2026-12-27 174848" src="https://github.com/user-attachments/assets/96fcd0f9-370f-40e6-9e54-65ef24b5be2a" />

#

**Step 8:**

Build failed, and I opened the Docker deploy stage logs. The error says the container name workshop-app is already in use.

<img width="1917" height="887" alt="Screenshot 2026-12-27 175404" src="https://github.com/user-attachments/assets/210c921a-eb3e-45dc-b2c2-a5a6b7c876f0" />

#

**Step 9:** 

In the script the Docker image stage removes the old image and builds workshop-app:v1 again. The Docker deploy stage runs the container on port 8081.


<img width="1260" height="445" alt="Screenshot 2026-12-27 175641" src="https://github.com/user-attachments/assets/21d1d217-8fa5-4479-8845-a50e73493b5b" />

#

**Step 10:** 

Build completed successfully. All stages from Git checkout to Docker push are green.

<img width="1917" height="901" alt="Screenshot 2026-12-27 175928" src="https://github.com/user-attachments/assets/38e1a4c4-1e38-4b88-8d68-d785a4d6b1c9" />

#

**Step 11:** 

I checked my Docker Hub profile. The saiviharika/workshop-app repository is showing there.

<img width="1237" height="602" alt="Screenshot 2026-12-27 180908" src="https://github.com/user-attachments/assets/0a9ca1e5-2865-4299-a6c4-1435d7ce80e2" />

#

**Step 12:**

In Manage Jenkins, I selected Nodes to start adding an agent machine.

<img width="1916" height="900" alt="Screenshot 2026-12-27 181223" src="https://github.com/user-attachments/assets/8b6a6054-83a2-4221-8a2a-47fad6d330a3" />


#

**Step 13:** 

I started creating a new instance with the name slave-1. I selected Ubuntu Server 26.04 LTS as the operating system.

<img width="1907" height="878" alt="Screenshot 2026-12-27 181903" src="https://github.com/user-attachments/assets/e12bec40-b059-4588-ba1a-d4c3b395ac13" />

#

**Step 14:** 

I selected t3.small as the instance type and aws as the key pair.

<img width="1112" height="480" alt="Screenshot 2026-12-27 181914" src="https://github.com/user-attachments/assets/23d294fb-3e28-47a3-9a8d-2867d81cca52" />

#

**Step 15:** 

I used the default VPC, enabled public IP and selected the launch-wizard-7 security group. I set the storage to 20 GiB with gp3.

<img width="1906" height="771" alt="Screenshot 2026-12-27 181930" src="https://github.com/user-attachments/assets/65bf5d54-ff38-4f12-a896-d3b2021ff437" />

#

**Step 16:** 

The Nodes page shows only the Built-In Node at this stage. I used the New Node option to add another one.

<img width="1917" height="885" alt="Screenshot 2026-12-27 182254" src="https://github.com/user-attachments/assets/eb15825a-f8eb-494c-88e2-1d56c6c04043" />

#

**Step 17:** 

I entered the node name as slave-1 and selected Permanent Agent.

<img width="1867" height="711" alt="Screenshot 2026-12-27 182323" src="https://github.com/user-attachments/assets/47dc8490-8712-4ae0-86c8-f4c2b7dfa672" />

#

**Step 18:** 

I set the name to jenkins-slave-1 with 1 executor. The remote root directory is /home/ubuntu and the label is slave-1.

<img width="1853" height="832" alt="Screenshot 2026-12-27 183851" src="https://github.com/user-attachments/assets/3eb9408b-2fae-436d-badf-41e1fc541bce" />

#

**Step 19:** 

I selected Launch agents via SSH and entered the host IP 172.31.36.254 with the ubuntu credential. I chose the non-verifying host key strategy and kept the agent online as much as possible.

<img width="1907" height="886" alt="Screenshot 2026-12-27 183907" src="https://github.com/user-attachments/assets/9214d692-4ba7-48ff-bf52-7fdf1ac2aca1" />

#

**Step 20:** 

jenkins-slave-1 is now added to the nodes list. Its system details are still showing as N/A.

<img width="1917" height="852" alt="Screenshot 2026-12-27 184109" src="https://github.com/user-attachments/assets/ed6c73cd-70de-40e0-a5a8-2c8f02cb3128" />

#

**Step 21:** 

I opened jenkins-slave-1 and found that it was offline. Jenkins showed that it failed to launch the agent process.

<img width="1916" height="896" alt="Screenshot 2026-12-27 184526" src="https://github.com/user-attachments/assets/ab0a3572-e5e4-47cc-b5e5-295e9ae07a21" />

#

**Step 22:** 

I opened the page to take jenkins-slave-1 temporarily offline. It has an optional box to write the reason.

<img width="1917" height="728" alt="Screenshot 2026-12-27 184538" src="https://github.com/user-attachments/assets/189ca1c7-87b9-40d1-8daa-b0fbec70b832" />

#

**Step 23:** 

I logged in to the slave-1 machine and ran sudo apt update to update the package list.

<img width="1572" height="201" alt="Screenshot 2026-12-27 185157" src="https://github.com/user-attachments/assets/0e8d2728-7925-434a-ad6b-53ef0038c04f" />

#

**Step 24:** 

I installed Docker on the slave machine using sudo apt install docker.io -y.

<img width="1270" height="298" alt="Screenshot 2026-12-27 185206" src="https://github.com/user-attachments/assets/22d57eb2-3002-477b-a319-b072b7bf12a5" />

#

**Step 25:**

I added the ubuntu user to the Docker group using sudo usermod -aG docker ubuntu. I verified it using groups ubuntu.

<img width="1125" height="127" alt="Screenshot 2026-12-27 185211" src="https://github.com/user-attachments/assets/2c26b392-e35c-4a3d-8a29-01fa4f9c9df2" />

#

**Step 26:**

I edited the agent block and added slave-1, so that the pipeline can be pointed to the slave node.

<img width="1907" height="892" alt="Screenshot 2026-12-27 185240" src="https://github.com/user-attachments/assets/ddf38d8b-f787-4cf9-849a-61af4db99002" />

#

**Step 27:**

In Manage Jenkins > Tools, I added Maven with the name m1. I selected automatic installation from Apache with version 3.10.3.

<img width="1917" height="825" alt="Screenshot 2026-12-27 185426" src="https://github.com/user-attachments/assets/65f27a9d-3a8f-4bf2-bbc8-af9cbcacb624" />

#

**Step 28:**

I added a JDK with the name jdk25 and selected Install automatically.

<img width="1776" height="541" alt="Screenshot 2026-12-27 185630" src="https://github.com/user-attachments/assets/d7ef24bf-c1a2-4229-b261-ce1448de7c6e" />

#

**Step 29:**

In Available plugins, I searched for Eclipse Temurin and selected Eclipse Temurin installer for installation.

<img width="1908" height="536" alt="Screenshot 2026-12-27 185751" src="https://github.com/user-attachments/assets/81b2099b-189c-49eb-9621-6923b6074b82" />

#

**Step 30:**

For jdk25, I selected Install from adoptium.net and chose version jdk-25.0.5.1+2.

<img width="1917" height="901" alt="Screenshot 2026-12-27 190102" src="https://github.com/user-attachments/assets/feba3a34-8ebf-4c6a-b8c7-1545eb683591" />

#

**Step 31:**

I added a tools block with Maven m1 and JDK jdk25 in the pipeline script. The agent block and Git checkout stage are also visible.

<img width="1320" height="481" alt="day22 23 end" src="https://github.com/user-attachments/assets/c2b1dd80-9787-4763-8df1-2837b833ec03" />

#

**Step 32:**

The Node is still showing offline we will rectify it next day.

<img width="1600" height="308" alt="WhatsApp Image 2026-12-28 at 3 45 13 PM" src="https://github.com/user-attachments/assets/0a0808c2-dddd-4df3-a993-e69ad114d5cc" />

<img width="1600" height="436" alt="image" src="https://github.com/user-attachments/assets/90314f0d-8af0-4ccf-b0ee-3b198b2b59fd" />

<img width="1600" height="675" alt="image" src="https://github.com/user-attachments/assets/f4726550-57d3-4253-82ba-c3b7579ecec8" />

#

## Conclusion

Jenkins nodes help distribute build tasks across machines, while Docker integration enables automated image creation and publishing. Together, they support an efficient CI/CD workflow.
