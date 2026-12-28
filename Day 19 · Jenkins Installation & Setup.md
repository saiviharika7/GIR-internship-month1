**Name:** Chitneni Sai Viharika  
**ID:** STU-00058  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** Jenkins Installation & Setup

# Day 19 – Jenkins Installation & Setup

## Practical Implementation – Jenkins Installation & Setup

### Step 1

-we need launch a new instance.  
-While creating in network setting, in inbound security groups rule add a new rule with port no 8080 as jenkins ran on port 8080.

<img width="1482" height="882" alt="Screenshot 2026-12-27 113027" src="https://github.com/user-attachments/assets/e47c44e4-28d4-4c44-abba-bf6e429676d4" />

<img width="1852" height="818" alt="image" src="https://github.com/user-attachments/assets/7ac62fb1-1702-4b93-a4f9-94eaf2d7462d" />


### Step 2

-Change the EC2 Hostname. 

<img width="955" height="752" alt="image" src="https://github.com/user-attachments/assets/28e466f1-b0e1-47d0-8f79-29002e876c36" />


### Step 3
## Installation Steps
1. **Update the System**:
    ```bash
    sudo apt update && sudo apt upgrade -y
    ```

2. **Install Java**:
    ```bash
    sudo apt install openjdk-25-jdk -y
    ```

3. **Add Jenkins Repository**:
```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
```

4. **Install Jenkins**:
    ```bash
    sudo apt update
    sudo apt install jenkins -y
    ```
5. **After installing check jenkins status**
```bash 
sudo systemctl status jenkins
```

<img width="1717" height="516" alt="Screenshot 2026-12-27 115908" src="https://github.com/user-attachments/assets/f61daa5f-9295-48e8-8472-a076912fb791" />


### Step 4

-Access jenkins dashboard with public ipv4 and 8080.

<img width="1862" height="931" alt="image" src="https://github.com/user-attachments/assets/2da8a85a-69e8-45ec-b0be-9f5651eacadc" />


### Step 5

-Unlocking Jenkins using the initial administrator password.

<img width="1912" height="955" alt="image" src="https://github.com/user-attachments/assets/d675be7a-0d66-4fdf-a97e-7daa8f582a88" />


### Step 6

-Installing the suggested plugins.

-All the required plugins will be installed.

<img width="1535" height="627" alt="image" src="https://github.com/user-attachments/assets/75de14a3-0f3f-44fd-9701-9f59fe2e3b05" />


### Step 7

-Create credentials.

<img width="1908" height="881" alt="image" src="https://github.com/user-attachments/assets/e06e539d-0f35-418f-81ed-6438d2ba3213" />

-jenkins URL

<img width="1443" height="872" alt="image" src="https://github.com/user-attachments/assets/63c7db8f-4bc6-47d7-9af7-44c1f64a52ff" />
<img width="1322" height="538" alt="image" src="https://github.com/user-attachments/assets/b1295755-0086-4d08-bbb1-e3dde0b9b94f" />


### Step 8

-Opens the Jenkins Dashboard.

-Click on new item.

<img width="1917" height="932" alt="Screenshot 2026-12-27 123232" src="https://github.com/user-attachments/assets/1d4d6dfa-97c2-49a5-bc47-7ed75821e2a1" />

### Step 9

-Name the item and select pipeline as we are building a pipeline and click ok.

<img width="1917" height="892" alt="image" src="https://github.com/user-attachments/assets/10de50fe-f521-4562-b192-8091497d55e4" />


### Step 10

-In pipeline script add the script and save

<img width="1742" height="786" alt="image" src="https://github.com/user-attachments/assets/28f368c5-74a5-405b-945f-b4b62ac346dd" />


### Step 11

-After that click we need the build so click on Build Now the build will be shown in green marks.

<img width="1515" height="737" alt="image" src="https://github.com/user-attachments/assets/90aaf852-8738-44d7-b1fe-68a07d8dcf4c" />


### Step 12

-click on that build and then open console output.

-console output is result of the pipeline.

<img width="1886" height="901" alt="image" src="https://github.com/user-attachments/assets/c772ad4c-d3d3-4467-ac59-c8e8421fef1a" />


### Step 13

-To get the stage view(boxes) we need to install stage view plugin.

-go the  settings on top right corner click on plugins and in available plugins install stage view.

<img width="1917" height="576" alt="image" src="https://github.com/user-attachments/assets/98ad2ca6-1519-4073-9c68-cff088e6c53a" />


### Step 14

-Jenkins job

<img width="1908" height="512" alt="image" src="https://github.com/user-attachments/assets/475a27a9-6261-420d-8f5f-2432054c6e33" />


### Step 15

-open the jenkins job we can see the stage view.

-Jenkins is successfully installed and configured.

<img width="1877" height="882" alt="image" src="https://github.com/user-attachments/assets/c65a2f50-ccc0-4c4b-965c-5b4568d9273f" />
