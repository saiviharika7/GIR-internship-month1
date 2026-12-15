# Day 5 – Git Fundamentals: Four Stages and Version Control
**Name:** Chitneni Sai Viharika
**ID:** STU-00058
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** Git, Version Control and Git Workflow

## 1. Introduction to Version Control

Version Control is a system used to track and manage changes made to files in a project. It helps developers maintain different versions of their code and keeps a record of modifications.

It is especially useful when multiple developers work on the same project.

### Why is Version Control Important?

- **Change Tracking:** Keeps track of modifications made to files.
- **Version History:** Allows developers to view previous versions.
- **Collaboration:** Helps multiple developers work on the same project.
- **Recovery:** Makes it possible to restore earlier versions when required.
- **Team Management:** Helps organize and manage project updates.

## 2. Types of Version Control Systems

There are three major types of version control systems.
<img width="1553" height="1302" alt="image" src="https://github.com/user-attachments/assets/8f520353-ebd1-47bd-81fd-146f0f2d24e8" />


### 2.1 Local Version Control System (LVCS)

In a Local Version Control System, different versions of files are maintained on the same computer.

- Version history is stored locally.
- It is simple to use for individual projects.
- Collaboration with other developers is difficult.

**Example:** A local version tracking system that stores file revisions on one computer.

### 2.2 Centralized Version Control System (CVCS)

A Centralized Version Control System uses a central server to store project files and their history.

- All developers connect to one central server.
- Developers can access and update shared files.
- A central server is required for collaboration.
- If the central server becomes unavailable, access to the repository may be affected.

**Examples:** Apache Subversion (SVN), CVS.

### 2.3 Distributed Version Control System (DVCS)

A Distributed Version Control System gives every developer a local copy of the complete repository, including its history.

- Developers can work independently.
- Changes can be committed locally.
- Developers can exchange changes with remote repositories.
- It supports flexible collaboration.

**Examples:** Git, Mercurial.

## 3. What is Git?

Git is a free and open-source Distributed Version Control System used to track changes in source code.

It helps developers manage project versions, maintain code history and collaborate with other team members.
<img width="1393" height="1131" alt="image" src="https://github.com/user-attachments/assets/42002065-a324-4ae3-98d7-6b1d20366e76" />


### Features of Git

- Tracks changes made to project files.
- Maintains the history of commits.
- Supports branching and merging.
- Allows offline work using a local repository.
- Supports collaboration through remote repositories.
- Helps manage different versions of a project.

### Git vs GitHub

| Git | GitHub |
|---|---|
| A version control system | A platform for hosting Git repositories |
| Works on a local computer | Provides online repository hosting |
| Tracks project changes | Helps developers share and collaborate |
| Uses commands to manage versions | Provides a web interface for repositories |

## 4. Understanding the Four Stages of Git

The Git workflow can be understood through four main stages.
<img width="480" height="360" alt="image" src="https://github.com/user-attachments/assets/5716cd71-24af-4d9d-8e49-e0ffc3f44107" />


### Stage 1 – Working Directory

The Working Directory is the project folder where files are created, edited or deleted.

- All initial file modifications happen here.
- Git detects changes made to tracked files.
- New files may appear as untracked.

**Command:**

`git status`

This command displays the current state of the repository.

### Stage 2 – Staging Area

The Staging Area is where we select the changes that should be included in the next commit.

- Selected files are prepared for committing.
- We can stage individual files or all changes.
- Changes can be reviewed before committing.

**Commands:**

`git add filename`

`git add .`

### Stage 3 – Local Repository

The Local Repository stores the committed changes along with their history.

- A commit acts like a saved checkpoint.
- Each commit has a unique identification.
- Commit messages help explain what was changed.

**Commands:**

`git commit -m "Initial commit"`

`git log --oneline`

### Stage 4 – Remote Repository

The Remote Repository is an online copy of the project hosted on platforms such as GitHub.

- It allows developers to share their commits.
- Team members can access the project.
- Changes from the local repository can be uploaded.

**Command:**

`git push origin main`

## 5. Important Git Commands

| Command | Description |
|---|---|
| `git init` | Creates a new Git repository |
| `git status` | Displays the current repository status |
| `git add` | Moves changes into the staging area |
| `git commit` | Saves staged changes locally |
| `git log` | Displays commit history |
| `git remote -v` | Displays connected remote repositories |
| `git push` | Uploads commits to a remote repository |
| `git pull` | Fetches and integrates remote changes |

## 6. Practical Implementation – Creating a Git Repository

### Activity 1 – Creating a Project Folder

**Step 1:** Opened Git Bash on the system.

**Step 2:** Created a new folder named `git-demo`.

`mkdir git-demo`

**Step 3:** Entered the project directory.

`cd git-demo`
<img width="1000" height="1022" alt="Screenshot 2026-12-15 194537" src="https://github.com/user-attachments/assets/4e1bbae1-96bf-4e4f-a043-919978ec0dbd" />


### Activity 2 – Initializing Git

**Step 4:** Initialized the folder as a Git repository.

`git init`

**Step 5:** Checked the repository status.

`git status`
<img width="878" height="1012" alt="Screenshot 2026-12-15 194605" src="https://github.com/user-attachments/assets/9e17fb3e-d17f-468f-b646-1aba6efe80ea" />


### Activity 3 – Creating and Adding Files

**Step 6:** Created a sample file named `dash.html` inside the project folder.

**Step 7:** Added the file to the staging area.

`git add dash.html`

**Step 8:** Checked the status to verify that the file was staged.

`git status`

### Activity 4 – Committing Changes

**Step 9:** Saved the staged changes using a commit.

`git commit -m "Added dash.html"`

**Step 10:** Checked the commit history.

`git log --oneline`
<img width="1041" height="1011" alt="Screenshot 2026-12-15 194625" src="https://github.com/user-attachments/assets/5bcd0591-c43d-432e-ab83-d5a917674631" />


### Activity 5 – Connecting to GitHub

**Step 11:** Created a repository on GitHub.

**Step 12:** Connected the local repository with the GitHub remote repository.

`git remote add origin <repository-url>`

**Step 13:** Verified the remote connection.

`git remote -v`
<img width="782" height="618" alt="Screenshot 2026-12-15 194641" src="https://github.com/user-attachments/assets/42994455-f56d-4744-b147-d65a70a90d17" />


### Activity 6 – Pushing Changes

**Step 14:** Uploaded the committed changes to the remote repository.

`git push -u origin main`

**Step 15:** Opened the GitHub repository and verified that the project files were uploaded successfully.
<img width="1873" height="887" alt="Screenshot 2026-12-15 194716" src="https://github.com/user-attachments/assets/58d6968c-b855-4e9f-9350-fdf124370d36" />


## 7. What I Learned

- Understood the meaning and importance of version control.
- Learned the three types of version control systems.
- Understood Git and its role in software development.
- Explored the four stages of the Git workflow.
- Practiced initializing a repository and tracking file changes.
- Learned how to stage, commit and push changes.
- Understood how Git works with GitHub.

## Conclusion

The Day 5 session helped me understand the importance of version control in software development. I learned about local, centralized and distributed version control systems and explored how Git manages project changes through its four stages. Through the practical session, I gained experience in creating a repository, adding files, committing changes and pushing them to GitHub. This gave me a better understanding of how developers manage and maintain their projects using Git.
