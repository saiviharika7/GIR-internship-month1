# Day 8 – Spring Boot Application Deployment on EC2

**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** Application Deployment using Spring Boot, Maven and AWS EC2

## 1. Introduction

Spring Boot is a Java framework used to develop and run standalone applications. It simplifies application development by providing built-in configurations and an embedded server.

In this session, I learned how to deploy a Spring Boot application on an AWS EC2 instance using Maven.

## 2. Technologies Used

- **AWS EC2:** Used to host the application on a cloud server.
- **Java:** Required to run the Spring Boot application.
- **Maven:** Used to manage dependencies and build the project.
- **Spring Boot:** Framework used to develop the application.
- **Git Bash:** Used to connect to the EC2 instance and execute commands.

## 3. Practical Implementation

### Activity 1 – Launching an EC2 Instance

**Step 1:** Opened the AWS Management Console and navigated to the EC2 service.

**Step 2:** Selected Launch Instance to create a new virtual server.

**Step 3:** Entered the instance name and selected the required Amazon Machine Image.
<img width="1920" height="1080" alt="Screenshot (99)" src="https://github.com/user-attachments/assets/01ba36dc-abbe-4337-b1e8-1ff7023b7555" />


**Step 4:** Selected the required large instance type as instructed during the session.

**Step 5:** Configured the key pair and network settings.
<img width="1920" height="1080" alt="Screenshot (100)" src="https://github.com/user-attachments/assets/97cd755f-90dd-4fe9-8ac9-6e2caf33fe79" />


**Step 6:** Reviewed the configuration and launched the EC2 instance.

**Step 7:** Checked the EC2 dashboard to verify that the instance was running.
<img width="1920" height="1080" alt="Screenshot (101)" src="https://github.com/user-attachments/assets/e7576c00-9b45-460e-bfbd-66b326e2c1df" />


### Activity 2 – Connecting to EC2 Using Git Bash

**Step 8:** Opened Git Bash on the local system.

**Step 9:** Navigated to the location where the EC2 key pair file was saved.

**Step 10:** Used SSH to establish a connection with the EC2 instance.
<img width="1909" height="850" alt="Screenshot (102)" src="https://github.com/user-attachments/assets/44b99968-1f7b-4a42-aa81-7950bf45a51b" />


**Step 11:** Verified that the connection was successful and accessed the remote server terminal.
<img width="1920" height="747" alt="Screenshot (111)" src="https://github.com/user-attachments/assets/9ed464f7-e435-4f49-8d91-282841286389" />


### Activity 3 – Accessing the Application Folder

**Step 12:** Navigated to the application directory using the command:

`cd workshop_app/`
<img width="1908" height="1022" alt="Screenshot (112)" src="https://github.com/user-attachments/assets/98a46d09-b5f6-4721-95cc-86cc4d2ce644" />


### Activity 4 – Installing Maven

**Step 14:** Checked whether Maven was available in the EC2 environment.

**Step 15:** Installed Maven and verified its installation.
<img width="1908" height="1022" alt="Screenshot (112)" src="https://github.com/user-attachments/assets/3fd4a261-bdc9-4ec0-84d7-4379ad2073bc" />


**Step 16:** Used the Maven version command to confirm that it was configured correctly.
<img width="1920" height="1080" alt="Screenshot (113)" src="https://github.com/user-attachments/assets/2e829f69-939c-4197-b073-889662724a64" />


### Activity 5 – Building the Spring Boot Application

**Step 17:** Navigated to the application project directory.
<img width="1894" height="1007" alt="Screenshot (115)" src="https://github.com/user-attachments/assets/9fbcb650-4697-4094-860f-b08ce2bc022c" />


**Step 18:** Executed the Maven clean and build command to prepare the project.
<img width="1920" height="1080" alt="Screenshot (116)" src="https://github.com/user-attachments/assets/9b6458d4-cf4e-432a-9665-adb362965577" />


**Step 19:** Maven processed the project dependencies and compiled the application.

**Step 20:** Waited for the build process to finish and verified the BUILD SUCCESS message.
<img width="1920" height="1080" alt="Screenshot (117)" src="https://github.com/user-attachments/assets/9967f045-3f9f-4cd7-a650-8afc2c7c3836" />


### Activity 6 – Running the Application

**Step 21:** Navigated to the target directory using:

`cd target`

**Step 22:** Located the generated application JAR file named `workshop-app.jar`.

**Step 23:** Started the application using:

`java -jar workshop-app.jar`

**Step 24:** Observed the Spring Boot startup messages in the terminal.

**Step 25:** Verified that the embedded Tomcat server started successfully and the application was running.
<img width="1920" height="1080" alt="Screenshot (117)" src="https://github.com/user-attachments/assets/cb19d58d-7477-48fc-8b9b-9d68f53b2825" />


### Activity 7 – Configuring EC2 Inbound Rules

**Step 26:** Returned to the AWS EC2 dashboard.

**Step 27:** Opened the Security Groups section associated with the instance.
<img width="1920" height="1080" alt="Screenshot (104)" src="https://github.com/user-attachments/assets/e850ae93-a804-420d-81e3-e9da69011833" />


**Step 28:** Navigated to the Inbound Rules tab and selected Edit Inbound Rules.
<img width="1920" height="1080" alt="Screenshot (105)" src="https://github.com/user-attachments/assets/428da115-b24c-4452-9221-2d23d1e876e9" />


**Step 29:** Added a new custom TCP rule for the Spring Boot application port.
<img width="1920" height="1080" alt="Screenshot (106)" src="https://github.com/user-attachments/assets/09a5cf75-c63e-427d-8d20-69d582b09d22" />


**Step 30:** Saved the inbound rule to allow access to the application through the configured port.
<img width="1920" height="1080" alt="Screenshot (107)" src="https://github.com/user-attachments/assets/bff5e730-4f2c-408a-b7f0-6cbfbaad6abf" />

<img width="1920" height="1080" alt="Screenshot (108)" src="https://github.com/user-attachments/assets/0997968d-7b14-4a85-b492-89fd6f601def" />



### Activity 8 – Accessing the Application Through Chrome

**Step 31:** Copied the public IPv4 address of the EC2 instance.
<img width="1557" height="667" alt="ipv4" src="https://github.com/user-attachments/assets/d12879ee-f44d-48d9-a5e3-35075dd88456" />


**Step 32:** Opened Google Chrome and entered the instance's public IP address along with the application port.

**Step 33:** Verified that the Spring Boot registration application opened successfully.
<img width="1920" height="1080" alt="Screenshot (109)" src="https://github.com/user-attachments/assets/1e9e4a3e-f158-4b5b-8ab0-16bf2cbd166c" />


### Activity 9 – Testing Course Registration

**Step 34:** Opened the registration page in the browser.

**Step 35:** Entered the required course registration details.

**Step 36:** Submitted the registration form.
<img width="1920" height="1080" alt="Screenshot (118)" src="https://github.com/user-attachments/assets/4470de10-944e-449c-b42a-d54c858d6334" />


**Step 37:** Checked the Git Bash terminal and observed the new registration message displayed by the running application.
<img width="1920" height="373" alt="day8final" src="https://github.com/user-attachments/assets/50c48f95-4f46-400b-9b7d-fba5459de5f1" />


**Step 38:** Confirmed that the application was processing the registration request successfully.

## 4. Learning Outcomes

- Learned how to launch and connect to an AWS EC2 instance.
- Practiced connecting to a remote server using Git Bash.
- Understood Maven installation and project building.
- Learned how to generate and execute a Spring Boot JAR file.
- Explored embedded Tomcat server startup.
- Configured EC2 inbound rules for application access.
- Successfully accessed and tested a registration application through Chrome.

## Conclusion

The Day 8 session gave me practical experience in deploying a Spring Boot application on AWS EC2. I learned how to connect to a cloud instance using Git Bash, install Maven, build the application and run it using a JAR file. I also configured inbound rules to access the application through Chrome and tested the course registration functionality. This helped me understand the basic workflow of deploying and running a Java application in a cloud environment.
