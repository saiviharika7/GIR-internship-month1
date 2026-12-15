# Day 5 – Git Fundamentals: Four Stages and Version Control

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

### Activity 2 – Initializing Git

**Step 4:** Initialized the folder as a Git repository.

`git init`

**Step 5:** Checked the repository status.

`git status`

### Activity 3 – Creating and Adding Files

**Step 6:** Created a sample file named `greetings.txt` inside the project folder.

**Step 7:** Added the file to the staging area.

`git add greetings.txt`

**Step 8:** Checked the status to verify that the file was staged.

`git status`

### Activity 4 – Committing Changes

**Step 9:** Saved the staged changes using a commit.

`git commit -m "Added greetings file"`

**Step 10:** Checked the commit history.

`git log --oneline`

### Activity 5 – Connecting to GitHub

**Step 11:** Created a repository on GitHub.

**Step 12:** Connected the local repository with the GitHub remote repository.

`git remote add origin <repository-url>`

**Step 13:** Verified the remote connection.

`git remote -v`

### Activity 6 – Pushing Changes

**Step 14:** Uploaded the committed changes to the remote repository.

`git push -u origin main`

**Step 15:** Opened the GitHub repository and verified that the project files were uploaded successfully.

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
