**Name:** Chitneni Sai Viharika  
**ID:** STU-00058  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** Nexus Repository Manager

# Day 26 – Nexus Repository Manager

## Introduction

Nexus Repository Manager is a tool used to store, manage, and share software components and build artifacts. It helps developers maintain all the required dependencies and packages in one central location.

Nexus is commonly used in DevOps workflows to store build outputs and manage dependencies. It can be integrated with tools like Maven, Jenkins, and Docker to support the CI/CD process.

## What is Nexus?

Nexus Repository Manager is a repository management tool developed by Sonatype. It acts as a central storage location for software artifacts such as JAR files, WAR files, Docker images, and other packages.

## Types of Repositories

- **Hosted Repository:** Stores artifacts uploaded by users or generated during builds.
- **Proxy Repository:** Caches artifacts from external repositories.
- **Group Repository:** Combines multiple repositories into a single access point.

## Advantages of Nexus

- Stores and manages build artifacts.
- Provides a central location for dependencies.
- Reduces repeated downloads through caching.
- Supports different package formats.
- Integrates with build and CI/CD tools.


## Practical Implementation

### Nexus Repository Manager Setup and Configuration

**Step 1: Updating Packages and Installing Java**
- I updated the Ubuntu packages using `sudo apt update` and installed the required Java versions, including JDK 25.
  
<img width="1920" height="1080" alt="day-26" src="https://github.com/user-attachments/assets/4d0ab830-bd1d-4412-bdfc-82c5aa9b9354" />

#

**Step 2: Checking Java Version**
- I checked the installed Java version to make sure Java was installed correctly.  
- I navigated to the `/opt` directory and downloaded the Nexus Repository Manager package using the `wget` command.

<img width="1917" height="561" alt="Screenshot 2026-12-30 184303" src="https://github.com/user-attachments/assets/02c2fef6-3570-4ddf-a432-24dba45425ab" />

#

**Step 4: Extracting the Nexus Package**
- I listed the downloaded files and extracted the Nexus package using the `tar` command.  
- I used the `ls` command to check the extracted Nexus folder and its version.  
- I renamed the extracted Nexus directory to `nexus` using the `mv` command.   
- I created a separate user for running Nexus and checked the user details using `getent passwd`.   
<img width="997" height="365" alt="Screenshot 2026-12-30 184319" src="https://github.com/user-attachments/assets/4447bcbc-5358-434b-bb6e-308cf9f13e9d" />

#

**Step 8: Changing Ownership and Configuring Nexus User**
- I changed the ownership of the Nexus directory to the Nexus user.  
- I also configured the `runAsUser` setting.  
- I reloaded the systemd configuration and enabled and started the Nexus service.   
- I checked the service status and verified that it was active.    

<img width="1917" height="456" alt="Screenshot 2026-12-30 184337" src="https://github.com/user-attachments/assets/6403fcb5-c9c0-43c1-a359-eadcbfa894ef" />

#

### EC2 Security Group and Application Configuration

**Step 10: Opening EC2 Security Group Settings**
- I opened the EC2 instance settings in AWS and selected the option to edit inbound rules.
  
  <img width="1912" height="761" alt="Screenshot 2026-12-30 185137" src="https://github.com/user-attachments/assets/ca288823-70df-49fe-9e30-0802bed913f0" />

#

**Step 11: Adding Inbound Rules**
- I added the required inbound rules for ports `8083` and `8081` to allow access to the applications.
  
  <img width="1915" height="802" alt="Screenshot 2026-12-30 185307" src="https://github.com/user-attachments/assets/c4fb5f60-36be-4c20-a1e0-56a13bca7aa5" />

#

**Step 12: Editing Application Properties**
- I opened the `application.properties` file using the nano editor and changed the application port.
  
- <img width="1920" height="1080" alt="Screenshot (247)" src="https://github.com/user-attachments/assets/cbb5fb93-0143-441a-aed0-5f1e0b71a300" />

#

**Step 13: Cloning the Workshop Repository**
- I cloned my workshop application repository and used the `ls` command to check the downloaded project files.   
- After making the changes, I checked the application status again and verified that it was running.
  
- <img width="1902" height="715" alt="Screenshot 2026-12-30 190323" src="https://github.com/user-attachments/assets/71052a1f-55b5-4a17-8c24-967b514a3e24" />

#

### Accessing Nexus Repository Manager

**Step 15: Opening Nexus in the Browser**
- I copied the public IP address of my EC2 instance and added port `8081` to it.  
- I opened the address in the browser and accessed the Nexus Repository Manager page.   
- I opened the Nexus login page and entered the administrator username to access the repository manager.
     
<img width="1917" height="957" alt="Screenshot 2026-12-30 190415" src="https://github.com/user-attachments/assets/21603b23-6831-4984-980e-71fb8c4f5c60" />

#

**Step 17: Retrieving the Initial Admin Password**
- I went back to Git Bash and executed the command `cat /opt/sonatype-work/nexus3/admin.password` to view the initial administrator password.
  
  <img width="890" height="66" alt="Screenshot 2026-12-30 190833" src="https://github.com/user-attachments/assets/a71e42ba-8ab3-4913-8ab2-129385dca641" />

#

**Step 18: Logging in to Nexus**
- I entered the retrieved password in the Nexus login page and completed the initial login process.   
- I opened the Nexus Repository Manager dashboard in the browser and checked that it was accessible.
  
- <img width="1912" height="938" alt="Screenshot 2026-12-30 191123" src="https://github.com/user-attachments/assets/3450fde6-17c0-47ee-9b5d-659c756f302c" />

#

### Creating a Repository and Deploying Artifacts

**Step 20: Configuring the Repository**
- I opened the nano editor again and added the required repository configuration in the project.
  
  <img width="1917" height="901" alt="Screenshot 2026-12-30 192030" src="https://github.com/user-attachments/assets/1acd0ac0-8a6d-473a-965f-b64047010790" />

#

**Step 21: Deploying the Project Using Maven**
- I executed `mvn clean deploy -DskipITs` to clean the project and deploy its build artifacts.  
- The Maven build completed successfully.  
  <img width="1900" height="737" alt="Screenshot 2026-12-30 194639" src="https://github.com/user-attachments/assets/b336d2d6-e54a-4267-9b44-8308983174e4" />
  <img width="1900" height="450" alt="Screenshot 2026-12-30 194652" src="https://github.com/user-attachments/assets/f49ec707-0db7-4c26-aac1-7bed17523e8b" />

#

**Step 22: Verifying Artifacts in Nexus**
- I opened the Nexus Repository Browser and selected Maven Releases.   
- I verified that the deployed release artifacts were available in the repository.  
  <img width="1913" height="926" alt="day-26-end" src="https://github.com/user-attachments/assets/7e310cd8-4d4e-4620-ab31-6d7e5cb98313" />


## Conclusion

Nexus Repository Manager helps store and manage software artifacts in a central location. It makes dependency management easier and supports the software development and CI/CD process.
