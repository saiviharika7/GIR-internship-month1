**Name:** Chitneni Sai Viharika  
**ID:** STU-00058  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:**  SonarQube: Code Quality Analysis    

# Day 13 – SonarQube: Code Quality Analysis

## 1. Introduction to SonarQube

SonarQube is an open-source platform used to continuously inspect and analyse source code to identify code quality issues and security vulnerabilities.

It helps developers improve code quality by detecting problems and providing suggestions for improvement.

### Why is SonarQube Used?

- To analyse source code automatically.
- To identify bugs and code smells.
- To detect security vulnerabilities.
- To improve code readability and maintainability.
- To maintain coding standards.

## 2. Static Code Analysis

Static Code Analysis is the process of examining source code without executing the program.

It helps identify potential errors, coding mistakes and security issues before the application is deployed.

### Benefits of Static Code Analysis

- Detects problems early.
- Improves code quality.
- Reduces debugging efforts.
- Helps maintain coding standards.
- Improves software security.

## 3. Code Quality Issues

SonarQube identifies different types of issues in source code.

### 1. Bugs

Bugs are errors in the code that may cause incorrect behaviour or unexpected results during program execution.

### 2. Code Smells

Code smells are coding patterns that indicate poor code structure and may make the application difficult to maintain.

### 3. Vulnerabilities

Vulnerabilities are security weaknesses in the code that may be exploited by attackers.

## 4. Quality Profiles

A Quality Profile is a collection of rules used by SonarQube to analyse source code.

- Defines which rules should be applied during analysis.
- Helps maintain coding standards.
- Identifies issues based on the selected rules.

## 5. Quality Gates

A Quality Gate is a set of conditions used to determine whether a project meets the required quality standards.

- Checks the results of code analysis.
- Helps identify whether the project meets quality requirements.
- Provides a pass or fail result based on configured conditions.

## 6. Difference Between Bugs, Code Smells and Vulnerabilities

| Bugs | Code Smells | Vulnerabilities |
|---|---|---|
| Errors that may affect program behaviour. | Poor coding practices. | Security weaknesses in code. |
| Can cause incorrect results. | Can make code difficult to maintain. | Can expose the application to attacks. |
| Focus on functionality. | Focus on maintainability. | Focus on security. |

## 7. Docker and SonarQube

### What is Docker?

Docker is a platform used to build, package and run applications inside containers.

### What is a Docker Container?

A Docker container is a lightweight environment that contains everything required to run an application.

SonarQube can be deployed using Docker containers, making its setup and management easier.

## 8. Practical Implementation

### Step 1: Start the EC2 Instance and Configure the Inbound Rule

- Opened the AWS EC2 console.
- Started the EC2 instance.
- Opened the security group's inbound rules.
- Added a new inbound rule for port `9000`.
- Port 9000 is used to access the SonarQube web interface.

<img width="1920" height="1080" alt="Screenshot (153)" src="https://github.com/user-attachments/assets/b0d5c1b6-ef5c-4aa3-96e8-5a47f98af810" />


### Step 2: Access SonarQube on Docker Hub

- Opened Docker Hub.
- Searched for the SonarQube image.
- Opened the SonarQube repository.
- Viewed the available configuration instructions.

<img width="1300" height="355" alt="Screenshot 2026-12-16 184705" src="https://github.com/user-attachments/assets/3983bf72-48b5-4088-ba20-e77831b02bf2" />


### Step 3: Configure SonarQube Using GitHub

- Opened GitHub.
- Copied the SonarQube configuration from Docker Hub.
- Pasted the configuration into the GitHub project.
- Encountered a configuration conflict while setting up SonarQube.

<img width="1920" height="1080" alt="Screenshot (158)" src="https://github.com/user-attachments/assets/98df6a48-a9d7-4b0b-8259-9c0a780a67c4" />


### Step 4: Resolve the Docker Configuration Issue

- Worked on resolving the configuration conflict.
- Executed Docker commands to stop and remove the existing setup.
- Re-executed the SonarQube configuration command.
- Checked the terminal output.
- Executed the required commands in the terminal to continue the SonarQube setup.
- Observed the command execution output.
- Received a successful execution message.
  
<img width="1920" height="1080" alt="Screenshot (159)" src="https://github.com/user-attachments/assets/5af6f600-521e-4f53-881d-639b06d68b19" />



### Step 5: Access the SonarQube Dashboard

- Opened Google Chrome.
- Refreshed the SonarQube web address using the EC2 public IP address and port `9000`.
- Accessed the SonarQube dashboard.

**Screenshot 6 – SonarQube Dashboard**

<img width="1920" height="1080" alt="Screenshot (155)" src="https://github.com/user-attachments/assets/57c6dda6-1920-4fe0-8436-f789b4160ac7" />


### Step 7: Log in to SonarQube

- Opened the SonarQube login page.
- Entered the default username `admin`.
- Entered the default password `admin`.
- Successfully logged in to the SonarQube dashboard.


<img width="1920" height="1080" alt="Screenshot (156)" src="https://github.com/user-attachments/assets/ccc14e86-639d-4d7b-8713-4f0c5e31b0eb" />


### Step 8: Change the Default Password

- After logging in, SonarQube prompted for a password change.
- Entered a new password.
- Saved the updated password to continue using the dashboard.
- after that projects dashboard will be displayed.

<img width="1920" height="1080" alt="Screenshot (157)" src="https://github.com/user-attachments/assets/2f271c91-e2dd-4937-9d93-8acc48456b9e" />

### Step 9: Run some commands 

<img width="1920" height="1080" alt="Screenshot (160)" src="https://github.com/user-attachments/assets/55edf936-fdc1-4742-823b-5e0cf9278225" />

<img width="1863" height="425" alt="Screenshot 2026-12-16 212700" src="https://github.com/user-attachments/assets/283c905d-70c9-4e4e-980a-5428a4475134" />


### Step 10: View Issues in SonarQube
- Refresh the page
- Opened the Issues section in the SonarQube dashboard.
- Observed the issues identified by SonarQube.
- The dashboard displayed two issues.

<img width="1920" height="1080" alt="Screenshot (161)" src="https://github.com/user-attachments/assets/fe56be67-bf9d-4379-9e13-bb91f84873af" />

### Step 11: Open the issues one by and check what is the error and how to correct it

<img width="1920" height="1080" alt="Screenshot (164)" src="https://github.com/user-attachments/assets/872a2d83-0f3d-4333-83ae-d429a8a65810" />

### Step 12: Copy the issue address and open it in nano editor 
- correct the issue in the nano editor and save.
- follow the same for all the issues.

<img width="1920" height="1080" alt="Screenshot (166)" src="https://github.com/user-attachments/assets/deabdc48-a0fa-4535-b098-24f9417dc84e" />

<img width="1920" height="1080" alt="Screenshot (165)" src="https://github.com/user-attachments/assets/92503117-23a5-4b60-8dda-75e30d0eba45" />



## 9. Conclusion

Through this practical session, I learned how to set up SonarQube using Docker on an AWS EC2 instance. I configured the required inbound port, accessed the SonarQube dashboard and completed the initial login and password setup. I also explored the Issues section and observed the code quality issues identified by SonarQube. This session helped me understand the importance of static code analysis in improving software quality and maintainability.
