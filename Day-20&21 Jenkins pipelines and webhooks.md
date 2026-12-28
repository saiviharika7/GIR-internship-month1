**Name:** Chitneni Sai Viharika  
**ID:** STU-00058  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** Jenkins Pipeline & GitHub Webhooks

# Day 20 & 21 – Jenkins Pipeline and Webhooks

## 1. Introduction

Jenkins Pipeline and GitHub Webhooks are important concepts used in CI/CD automation. Jenkins Pipeline helps automate the software development process through different stages such as building, testing, and deployment.

GitHub Webhooks help connect GitHub repositories with Jenkins. Whenever a developer pushes new changes to a repository, GitHub can notify Jenkins and automatically trigger a build.

Together, these concepts help reduce manual work and make the software development process faster and more efficient.

## 2. Jenkins Pipeline

A Jenkins Pipeline is a sequence of automated steps used to build, test, and deploy an application.

It allows developers to define the entire automation workflow in a single file called a **Jenkinsfile**.

### Important Pipeline Concepts

- **Jenkinsfile:** A text file that defines the pipeline configuration and instructions.
- **Groovy:** The scripting language used by Jenkins Pipeline.
- **Pipeline:** The complete automation workflow.
- **Stages:** Major phases of a pipeline, such as Build, Test, and Deploy.
- **Steps:** Individual tasks performed inside each stage.
- **Build Logs:** Records that show the execution details and results of a pipeline.

### Basic Pipeline Structure

A Jenkins Pipeline generally contains the following stages:

1. Build
2. Test
3. Deploy

Example Jenkinsfile:

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building Application'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Application'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Application'
            }
        }
    }
}
```

## 3. GitHub Webhooks

A Webhook is a mechanism that allows one application to send automatic notifications to another application when a particular event occurs.

In DevOps, GitHub Webhooks are commonly used to connect GitHub repositories with Jenkins.

For example, whenever a developer pushes new code to GitHub, a webhook sends a notification to Jenkins. Jenkins receives the event and triggers the configured build automatically.

### How GitHub Webhooks Work

1. A developer makes changes to the source code.
2. The changes are pushed to a GitHub repository.
3. GitHub sends a webhook notification to Jenkins.
4. Jenkins receives the notification.
5. The configured pipeline or job is triggered.
6. Jenkins executes the build process.

### Benefits of Webhooks

- Automates build triggering.
- Reduces manual intervention.
- Provides faster feedback on code changes.
- Connects GitHub with Jenkins.
- Supports continuous integration.

## 4. Jenkins Pipeline vs Webhooks

| Jenkins Pipeline | GitHub Webhooks |
|---|---|
| Defines the automation workflow. | Triggers automation based on events. |
| Uses Jenkinsfile. | Uses event notifications. |
| Contains stages and steps. | Connects GitHub with Jenkins. |
| Handles build, test, and deployment tasks. | Helps automatically start configured jobs. |

## 5. Practical Implementation

### Part A – Jenkins Pipeline

**Step 1:** 

-Open the Jenkins Dashboard go to the before built item.  
-now to run a application we will write a pipeline.  
-click on configure and edit the jenkins pipeline. 
-In pipeline syntax we can get the syntax for the pipeline.  
```groovy
pipeline {
    agent any
    stages {
        stage("Git checkout") {
            steps {
                git branch: 'main', url: 'https://github.com/saiviharika7/workshop_app.git'
            }
        } //stage1 Git

        stage("Test") {
            steps {
                sh "mvn clean test"
            }
        } //stage2 Git

        stage("Build"){
            steps {
                sh "mvn clean package -DskipTests"
            }
        } //stage3 Git

        stage("Docker image") {
            steps {
                sh "docker build -t workshop-app:v1 ."
            }
        } //stage4 Git
    } //stages
} //pipeline
```

<img width="1877" height="901" alt="image" src="https://github.com/user-attachments/assets/21bb090b-f207-4ba9-8770-a2c652514a6f" />


**Step 2:** 

Click on save and then click Build Now.  

<img width="1902" height="875" alt="image" src="https://github.com/user-attachments/assets/27a13d93-3430-4510-bf2a-579f5304ec26" />

**Step 3:** 

-If we click logs we can see the errors.    
-error for test phase👇  

<img width="1917" height="893" alt="image" src="https://github.com/user-attachments/assets/5cf4bc8d-b938-44de-b84c-9d782133440a" />


**Step 4:** 

-To clear that test phase error install maven and the update.

<img width="1557" height="182" alt="image" src="https://github.com/user-attachments/assets/7b348467-42dd-4ffe-a059-36c562eea116" />

-Then install jdk version 25

<img width="1871" height="877" alt="image" src="https://github.com/user-attachments/assets/7e941cb1-73d8-43b5-8129-e2b68a7d978e" />

-then click Build Now

<img width="1911" height="945" alt="image" src="https://github.com/user-attachments/assets/0c83808e-497f-407e-ac80-28ab60fda4bd" />


**Step 5:** 

-error docker image phase. Docker is not installed

<img width="1901" height="875" alt="image" src="https://github.com/user-attachments/assets/957928a8-c295-4f13-88b7-b1ee0cc2d631" />


**Step 6:** 

-Install docker 

<img width="747" height="97" alt="image" src="https://github.com/user-attachments/assets/2a3f546b-bd52-4086-aa4c-79d3e04007a9" />

-click Build Now we will again get error permission is denied.

<img width="1917" height="856" alt="image" src="https://github.com/user-attachments/assets/4d0d02b3-e16c-43df-a25f-2958bdfe2625" />

-add docker to jenkins group and restart the jenkins

<img width="1776" height="337" alt="image" src="https://github.com/user-attachments/assets/b438ba6a-f9cb-4171-86cc-9202c56a8d00" />
<img width="885" height="61" alt="image" src="https://github.com/user-attachments/assets/92771478-9887-4681-abb5-97148b981c58" />

-click Build Now

<img width="1895" height="912" alt="image" src="https://github.com/user-attachments/assets/1a121804-98d1-45f0-9e23-e3bf9b03a79b" />

**Step 7:** 

<img width="1917" height="497" alt="image" src="https://github.com/user-attachments/assets/e07aa9da-22e3-4ce1-b0f4-a668f47fff7c" />


### Part B – GitHub Webhooks

**Step 14:** 

-Open the required GitHub repository.  
-go settings click webhooks and click add webhooks

<img width="1897" height="790" alt="image" src="https://github.com/user-attachments/assets/2accd795-f891-43df-95b8-41419296aa3e" />

<img width="1916" height="957" alt="image" src="https://github.com/user-attachments/assets/93d54a7e-f0c5-4118-a4ee-1ea813e922b2" />



**Step 15:** 

webhook is added

<img width="1157" height="297" alt="image" src="https://github.com/user-attachments/assets/abe2c1e1-7887-486b-a2f2-b19507e988aa" />


**Step 16:** 

-In configure make the changes then click apply then save.   
-github hook log will be added.

<img width="1870" height="825" alt="image" src="https://github.com/user-attachments/assets/e7f004a4-ebe2-440c-9593-78976d4b7f89" />

<img width="1415" height="661" alt="image" src="https://github.com/user-attachments/assets/6018a719-d30f-4222-a892-80d60bd143c4" />

**Step 17:** 

-remove the existing image in gitbash and click Build Now.

<img width="1856" height="957" alt="image" src="https://github.com/user-attachments/assets/98acd710-e81b-495d-a262-c5aa4d921d34" />


**Step 18:** 

-To access the port 8081 we need to add it to inbound rules for the intance.  
-Then we can access the registration portal.

<img width="1887" height="612" alt="image" src="https://github.com/user-attachments/assets/dc05217b-4619-404d-bc77-4b4c32a2a937" />


**Step 19:** 

-make some changes in the repo code.       
-remove the container.     
-now the commit the change.  
-the build will be automatically triggered with clicking the Build Now and commit will also be shown.    

<img width="1917" height="886" alt="image" src="https://github.com/user-attachments/assets/a5fe2716-d6ef-4cfc-81c6-31932d60c006" />

## 6. Conclusion

In these sessions, I learned how Jenkins Pipelines automate different stages of software development using Jenkinsfiles, stages, and steps. I also understood how GitHub Webhooks connect repositories with Jenkins and trigger builds automatically whenever code changes occur.

These concepts are important in CI/CD because they help automate repetitive tasks, reduce manual effort, and improve the overall software delivery process.
