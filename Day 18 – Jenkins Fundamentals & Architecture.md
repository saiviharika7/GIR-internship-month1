**Name:** Chitneni Sai Viharika  
**ID:** STU-00058  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** Jenkins Fundamentals & Architecture

# Day 18 – Jenkins Fundamentals & Architecture

## 1. Introduction to Jenkins

Jenkins is an open-source automation server that is widely used in software development. It helps automate different stages of the software development process, such as building, testing, and deploying applications.

In a normal development process, developers write code, build the application, test it, and finally deploy it. Performing these activities manually every time can take a lot of time and effort. Jenkins makes this process easier by automating repetitive tasks.

Jenkins is commonly used in DevOps to create and manage CI/CD pipelines. It can also connect with tools such as GitHub, Maven, Docker, and SonarQube.

## 2. Why Do We Need Jenkins?

DevOps already follows an automated approach, but we still need tools to manage and coordinate the different activities involved in software development.

For example, whenever a developer makes changes to the source code, those changes need to be built and tested before they are released. If every step is performed manually, it may cause delays and human errors.

Jenkins helps automate this complete workflow. It can detect code changes, start a build, run tests, perform code quality checks, and continue with deployment.

A basic software development workflow looks like this:

**Source Code → Build → Test → Deploy**

By using Jenkins, these stages can be connected and executed automatically.

## 3. What is CI/CD?

CI/CD is an important concept in DevOps. It helps developers deliver software more frequently and reliably by automating different stages of development.

CI/CD mainly includes Continuous Integration, Continuous Delivery, and Continuous Deployment.

### Continuous Integration (CI)

Continuous Integration is the practice of regularly adding or combining code changes made by different developers into a shared repository.

Whenever developers add new features or make changes to the code, those changes are integrated into the main project. The application can then be built and tested to identify errors early.

For example, when a developer pushes new code to GitHub, Jenkins can detect the changes and automatically trigger a build and test process.

The main purpose of CI is to identify problems early and make sure that new code changes work properly with the existing code.

### Continuous Delivery (CD)

Continuous Delivery is the process of preparing an application for release after it has passed the required build and testing stages.

The application is made ready for deployment, but releasing it to the production environment may still require manual approval.

It usually involves different environments, such as:

- **Testing:** To check whether the application works correctly.
- **Staging:** To verify the application in an environment similar to production.
- **Production:** The final environment where users access the application.

### Continuous Deployment (CD)

Continuous Deployment takes automation one step further. Once the code passes all the required checks and tests, it is automatically deployed to the production environment without requiring manual approval.

**Difference between Continuous Delivery and Continuous Deployment:**

| Continuous Delivery | Continuous Deployment |
|---|---|
| Application is prepared for release. | Application is automatically released. |
| Production deployment may require manual approval. | Production deployment happens automatically after successful checks. |
| Release decision can be manual. | Deployment is automated. |

## 4. Jenkins in the CI/CD Pipeline

Jenkins connects different stages of software development into one automated workflow.

A typical pipeline can contain the following stages:

1. **Code:** Developers write and update the source code.
2. **Build:** The source code is compiled and converted into an application or build artifact.
3. **Test:** Automated tests are executed to check the application.
4. **SAST:** Static Application Security Testing is performed to identify possible security vulnerabilities in the source code.
5. **Image Creation:** A Docker image can be created for the application.
6. **Image Scanning:** The image is checked for known vulnerabilities.
7. **Deploy:** The application is deployed to the required environment.

Tools such as Maven can be used for building applications, SonarQube for code quality analysis, and Docker for creating container images.

Jenkins helps connect these tools and automate the overall process.

### CI/CD Pipeline Flow

```mermaid
flowchart LR
    A[Source Code] --> B[Build]
    B --> C[Test]
    C --> D[SAST / Code Analysis]
    D --> E[Docker Image]
    E --> F[Image Scanning]
    F --> G[Deployment]
```

## 5. Jenkins Architecture

Jenkins follows a distributed architecture in which work can be managed by a central server and executed by separate machines.

The main components include:

- Jenkins Controller
- Jenkins Agents
- Jobs
- Plugins
- Pipelines

### Jenkins Controller

The Jenkins Controller is the central part of the Jenkins system. It manages the overall activities and coordinates the work.

Its responsibilities include:

- Managing Jenkins configuration.
- Creating and scheduling jobs.
- Managing agents.
- Monitoring build execution.
- Maintaining the Jenkins interface and build information.

The controller acts as the main point of management for Jenkins.

### Jenkins Agent

An Agent is a machine that is connected to the Jenkins Controller and is used to execute assigned tasks.

Instead of making the controller perform all the build and testing work, agents can handle those tasks separately.

When the workload increases, additional agents can be added to distribute the work. This helps improve performance and handle multiple builds.

### Master-Agent Architecture

Earlier, Jenkins commonly used the term Master-Slave Architecture. The current terminology is Controller-Agent Architecture.

In this architecture:

- The Controller manages and schedules the work.
- Agents execute the assigned jobs.
- Multiple agents can work under one controller.
- Work can be distributed among agents to handle increased workload.

This architecture is useful when multiple projects or builds need to run at the same time.

### Jenkins Architecture Diagram

```mermaid
flowchart TB
    A[Jenkins Controller] --> B[Job Scheduling]
    A --> C[Configuration and Management]
    B --> D[Jenkins Agent 1]
    B --> E[Jenkins Agent 2]
    D --> F[Build and Test]
    E --> G[Build and Test]
```

## 6. Jenkins Jobs

A Jenkins Job is a task or set of instructions that Jenkins executes.

Jobs are created to perform activities such as building source code, running tests, and deploying applications.

For example, a job can be configured to:

- Fetch source code from GitHub.
- Build the application using Maven.
- Execute test cases.
- Generate build artifacts.
- Deploy the application.

Jobs help organize and manage automation tasks in Jenkins.

## 7. Jenkins Plugins

Plugins are additional components that extend the functionality of Jenkins.

Jenkins supports many plugins that help it integrate with different tools and services. Instead of implementing every feature directly, we can install the required plugins based on project needs.

Some commonly used plugins include:

- **Git Plugin:** Helps Jenkins connect with Git repositories.
- **Pipeline Plugin:** Provides support for creating and managing pipelines.
- **Maven Integration Plugin:** Helps integrate Maven-based projects.
- **Docker Plugin:** Supports Docker-related integration.
- **SonarQube Scanner Plugin:** Helps connect Jenkins with SonarQube for code analysis.

Plugins make Jenkins flexible and allow it to work with different tools used in DevOps.

## 8. Jenkinsfile and Pipeline

A Jenkinsfile is a text file that contains the instructions for a Jenkins Pipeline.

It defines the stages and steps that Jenkins should execute during the automation process.

The Jenkinsfile is generally stored along with the project source code in a Git repository. This allows the pipeline configuration to be maintained and version-controlled along with the application.

A pipeline can include stages such as:

- Checkout
- Build
- Test
- Code Analysis
- Deployment

Using a Jenkinsfile makes pipeline management easier because the automation instructions are maintained as part of the project.

## 9. GitHub Webhooks and Jenkins

Jenkins can be connected to GitHub to automatically detect changes made to a repository.

A webhook is a mechanism through which GitHub sends a notification to Jenkins when a particular event occurs, such as a code push.

For example:

1. A developer makes changes to the source code.
2. The developer commits and pushes the changes to GitHub.
3. GitHub sends a webhook notification to Jenkins.
4. Jenkins receives the notification and triggers the configured job.
5. The build and testing process starts automatically.

This reduces the need to manually check the repository for new changes.

## 10. Conclusion

In this session, I learned about Jenkins and how it helps automate different stages of software development. I understood the importance of Continuous Integration, Continuous Delivery, and Continuous Deployment in the DevOps process.

I also learned about Jenkins architecture, including the Controller and Agent concepts, and how jobs and plugins are used to manage automation tasks. The session helped me understand how Jenkins connects with tools such as GitHub, Maven, Docker, and SonarQube to create an automated CI/CD workflow.

Overall, Jenkins plays an important role in reducing manual effort, improving development efficiency, and making software delivery more reliable.
