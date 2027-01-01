#### Name: Ch Sai Viharika
#### Student ID: STU-00058
#### Organization: GIR Technologies
#### Internship Domain: DevSecOps

# GIR-internship-month1

## Day 28 – GitLeaks — Secret Detection

# Practical Implementation

### Step 1: Connecting to EC2 Instance and Cloning the Repository

- I first connected to my AWS EC2 instance to perform the GitLeaks practical implementation.
- I cloned the `hackathon-app` repository from GitHub using the `git clone` command.
- After cloning the repository, I navigated into the project directory using the `cd hackathon-app` command.
- I accessed the project files to continue with the secret detection process.

<img width="1296" height="315" alt="Screenshot 2027-01-01 212337" src="https://github.com/user-attachments/assets/3dcb8d2d-4767-4332-839b-3320dd4a9dd2" />


### Step 2: Preparing the Git Repository

- I accessed the Git repository where I wanted to perform secret detection.
- I used the `cd` command to navigate to the project directory.
- I used the `ls` command to list the available files and folders.
- I checked the repository contents before starting the scan.
  
<img width="1920" height="1080" alt="Screenshot (205)" src="https://github.com/user-attachments/assets/b27b5b0f-1340-471a-8e4a-86ea72baacf0" />


### Step 3: Scanning the Repository for Secret Leaks

- I used the `gitleaks detect --source .` command to scan the `hackathon-app` repository for secret leaks.
- GitLeaks checked the repository for sensitive information such as passwords, API keys and access tokens.
- To get detailed information about the detected leaks, I used the `gitleaks detect --source . --verbose` command.
- The `--verbose` option displayed detailed scan information, helping me understand the detected security issues.


<img width="1920" height="1080" alt="Screenshot (206)" src="https://github.com/user-attachments/assets/5620dea5-3d3d-4250-9e84-d03b89053e09" />


### Step 4: Fixing the Detected Secret Leaks

- I opened the `src/application.properties` file using the `nano` command.
- I checked the sensitive information present in the file.
- I fixed the detected leaks by changing the `payment.gateway.url` and API details.
- After making the changes, I used the `gitleaks dir -v --redact` command to scan the directory again.
- The `--redact` option hides sensitive values in the scan output.
- I checked the results to verify whether the detected leaks were reduced.


<img width="1920" height="1080" alt="Screenshot (207)" src="https://github.com/user-attachments/assets/81f9812f-37d8-483e-88e2-6712565ccff0" />

<img width="1920" height="1080" alt="Screenshot (210)" src="https://github.com/user-attachments/assets/6948982a-092c-4577-9797-449c55f1e49f" />




### Step 5:


- I also opened the `AccountTokenService.java` file to check the sensitive information present in the code.
- I modified the related code to address the detected secret leak.
- After making the changes, I scanned the directory again using the `gitleaks dir -v --redact` command to check the results.

<img width="1920" height="1080" alt="Screenshot (208)" src="https://github.com/user-attachments/assets/e9c9a71a-9796-4065-9a34-7ebff231fe1a" />

<img width="1920" height="1080" alt="Screenshot (211)" src="https://github.com/user-attachments/assets/d4576330-430f-4197-af05-117d16699bf4" />


### Step 6:

<img width="1920" height="1080" alt="Screenshot (209)" src="https://github.com/user-attachments/assets/5a74df39-bece-468e-ae0b-2a562ab7cf11" />

<img width="1920" height="1080" alt="Screenshot (202)" src="https://github.com/user-attachments/assets/b36072c0-76a1-4579-bdc8-eae23437b69b" />


<img width="1920" height="1080" alt="Screenshot (203)" src="https://github.com/user-attachments/assets/a5ad19b0-d6aa-45a9-a081-2fffc658d959" />


## Conclusion

Through this practical implementation, I learned how to install and use GitLeaks to detect secret leaks in a GitHub repository. I scanned the `hackathon-app` project, identified sensitive information, and fixed the detected leaks in the configuration and Java files. I also performed rescanning using GitLeaks to verify the changes. This practical helped me understand the importance of protecting API keys, payment details and other sensitive information in DevSecOps.








### Step 2: Preparing the Git Repository

- I accessed the Git repository where I wanted to perform secret detection.
- I used the `cd` command to navigate to the project directory.
- I used the `ls` command to list the available files and folders.
- I checked the repository contents before starting the scan.
  
<img width="1920" height="1080" alt="Screenshot (205)" src="https://github.com/user-attachments/assets/b27b5b0f-1340-471a-8e4a-86ea72baacf0" />


### Step 3: Scanning the Repository for Secret Leaks

- I used the `gitleaks detect --source .` command to scan the `hackathon-app` repository for secret leaks.
- GitLeaks checked the repository for sensitive information such as passwords, API keys and access tokens.
- To get detailed information about the detected leaks, I used the `gitleaks detect --source . --verbose` command.
- The `--verbose` option displayed detailed scan information, helping me understand the detected security issues.


<img width="1920" height="1080" alt="Screenshot (206)" src="https://github.com/user-attachments/assets/5620dea5-3d3d-4250-9e84-d03b89053e09" />


### Step 4: Fixing the Detected Secret Leaks

- I opened the `src/application.properties` file using the `nano` command.
- I checked the sensitive information present in the file.
- I fixed the detected leaks by changing the `payment.gateway.url` and API details.
- After making the changes, I used the `gitleaks dir -v --redact` command to scan the directory again.
- The `--redact` option hides sensitive values in the scan output.
- I checked the results to verify whether the detected leaks were reduced.


<img width="1920" height="1080" alt="Screenshot (207)" src="https://github.com/user-attachments/assets/81f9812f-37d8-483e-88e2-6712565ccff0" />

<img width="1920" height="1080" alt="Screenshot (210)" src="https://github.com/user-attachments/assets/6948982a-092c-4577-9797-449c55f1e49f" />




### Step 5:


- I also opened the `AccountTokenService.java` file to check the sensitive information present in the code.
- I modified the related code to address the detected secret leak.
- After making the changes, I scanned the directory again using the `gitleaks dir -v --redact` command to check the results.

<img width="1920" height="1080" alt="Screenshot (208)" src="https://github.com/user-attachments/assets/e9c9a71a-9796-4065-9a34-7ebff231fe1a" />

<img width="1920" height="1080" alt="Screenshot (211)" src="https://github.com/user-attachments/assets/d4576330-430f-4197-af05-117d16699bf4" />


### Step 6:

<img width="1920" height="1080" alt="Screenshot (209)" src="https://github.com/user-attachments/assets/5a74df39-bece-468e-ae0b-2a562ab7cf11" />

<img width="1920" height="1080" alt="Screenshot (202)" src="https://github.com/user-attachments/assets/b36072c0-76a1-4579-bdc8-eae23437b69b" />


<img width="1920" height="1080" alt="Screenshot (203)" src="https://github.com/user-attachments/assets/a5ad19b0-d6aa-45a9-a081-2fffc658d959" />


## Conclusion

Through this practical implementation, I learned how to install and use GitLeaks to detect secret leaks in a GitHub repository. I scanned the `hackathon-app` project, identified sensitive information, and fixed the detected leaks in the configuration and Java files. I also performed rescanning using GitLeaks to verify the changes. This practical helped me understand the importance of protecting API keys, payment details and other sensitive information in DevSecOps.






