**Name:** Chitneni Sai Viharika  
**ID:** STU-00058  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  
**Topic:** Git Collaboration: Fetch, Pull, Push & pull Requests  

# Day 7 – Git Collaboration: Fetch, Pull, Push & Pull Requests

## 1. Introduction to Git Collaboration

Git Collaboration allows multiple developers to work on the same project using a shared remote repository. Developers can make changes independently and share their work with others using Git and GitHub.

### What is a Remote Repository?

A remote repository is a version of a project hosted on a platform such as GitHub. It allows developers to share code, access updates and collaborate with team members.

## 2. Git Remote

Git Remote is used to manage connections between a local Git repository and remote repositories.

Some commonly used commands:

```bash
git remote
git remote -v
git remote add origin <repository-url>
```

- `git remote` – Displays remote repository names.
- `git remote -v` – Displays remote repository URLs.
- `git remote add` – Connects a local repository to a remote repository.

## 3. Git Fetch

Git Fetch downloads the latest updates from a remote repository without automatically merging them into the current working branch.

```bash
git fetch
```

It allows developers to check remote changes before integrating them into their local branch.

## 4. Git Pull

Git Pull downloads the latest changes from a remote repository and integrates them into the current local branch.

```bash
git pull
```

### Difference Between Git Fetch and Git Pull

| Git Fetch | Git Pull |
|---|---|
| Downloads remote changes. | Downloads and integrates remote changes. |
| Does not automatically merge changes into the current branch. | Integrates changes into the current branch. |
| Allows inspection before integration. | Updates the current working branch. |

## 5. Git Push

Git Push is used to upload local commits to a remote repository such as GitHub.

```bash
git push origin main
```

It helps share local changes with other developers.

## 6. Pull Requests (PR)

A Pull Request is a feature in GitHub that allows developers to propose changes from one branch to another branch.

### Steps to Create a Pull Request

1. Create a new branch.
2. Make changes to the project.
3. Commit the changes.
4. Push the branch to GitHub.
5. Open the GitHub repository.
6. Select the Pull Requests option.
7. Click on New Pull Request.
8. Select the source and target branches.
9. Review the changes and create the Pull Request.
10. After approval, merge the Pull Request.

## 7. Git Merge

Git Merge is used to combine changes from one branch into another branch.

### Types of Merge Strategies

**1. Fast-Forward Merge**

- Happens when the target branch has not received any new commits since the feature branch was created.
- Git moves the branch pointer forward.
- No separate merge commit is created.

**2. ORT Merge Strategy**

- ORT stands for *Ostensibly Recursive's Twin*.
- It is the default merge strategy in modern Git.
- It combines changes from different branches.
- When branches have diverged, Git generally creates a merge commit.

## 8. Git Branch Deletion

After completing and merging a branch, it can be deleted if it is no longer required.

```bash
git branch -d dev
```

This command deletes the local `dev` branch after its changes have been merged.

## 9. Git Merge Conflicts

A Git Merge Conflict occurs when Git cannot automatically combine changes from different branches.

### Why Do Merge Conflicts Occur?

- When two branches modify the same part of a file.
- When developers make different changes to the same lines.
- When Git cannot determine which changes should be retained.

### Conflict Markers

During a merge conflict, Git displays special markers inside the affected file:

- `<<<<<<<` – Marks the beginning of the current branch changes.
- `=======` – Separates the two sets of changes.
- `>>>>>>>` – Marks the end of the incoming branch changes.

## 10. Resolving Merge Conflicts

Merge conflicts can be resolved manually using Visual Studio Code.

Steps to resolve a conflict:

1. Open the conflicted file in VS Code.
2. Identify the conflicting sections.
3. Review the changes from both branches.
4. Choose the required changes or combine both changes.
5. Remove the conflict markers.
6. Save the file.
7. Stage the resolved file using `git add`.
8. Commit the resolved changes.

```bash
git add greetings.txt
git commit -m "Resolve merge conflict"
```

## 11. Practical Implementation

### Step 1: Perform Fast-Forward Merge

- Switched to the `main` branch.
- Merged the `dev` branch into the `main` branch.
- Observed the Fast-Forward merge result.

<img width="1031" height="990" alt="Screenshot 2026-12-16 120748" src="https://github.com/user-attachments/assets/dc8b241a-89ba-4b5f-9b5a-77c33ab403c6" />


### Step 2: Delete the Dev Branch

- After merging, deleted the `dev` branch.
- Checked the GitHub repository to verify that the branch was deleted.

**Screenshot 2 – Dev Branch Deletion on GitHub**

<img width="1323" height="702" alt="Screenshot 2026-12-16 120813" src="https://github.com/user-attachments/assets/25d535eb-0d4c-4e8f-9147-13404de3fbe2" />


### Step 3: Create a Feature Branch

- Created a new branch named `feature`.
- Added two new files named `feat1.txt` and `feat2.txt`.
- Added and committed the changes in the feature branch.

<img width="1920" height="1080" alt="Screenshot (129)" src="https://github.com/user-attachments/assets/c7a318a3-83d1-4216-936b-88c200344da5" />


### Step 4: Commit Changes Using Vim Editor

- During the commit operation, Git opened the Vim editor to enter an additional commit message.
- Entered the commit message in Vim.
- Saved the message and exited the editor.
- The commit was successfully completed.

<img width="1920" height="1080" alt="Screenshot (130)" src="https://github.com/user-attachments/assets/0be99337-966b-4908-877d-05d1e53c3a01" />


### Step 5: Perform ORT Merge

- Merged the feature branch changes into the target branch.
- Observed the ORT merge strategy in the Git Bash output.
- Verified that the changes were successfully merged.

<img width="1920" height="1080" alt="Screenshot (131)" src="https://github.com/user-attachments/assets/a27adf7f-f0cb-4048-b02d-4dd8fc59f02f" />


### Step 6: Create Branch A and Branch B

- Created two separate branches named `branch-A` and `branch-B`.
- These branches were used to demonstrate Git merge conflicts.
- Prepared to make different changes in the same file from both branches.

<img width="1920" height="1080" alt="Screenshot (132)" src="https://github.com/user-attachments/assets/97bd1791-7a30-4a45-9c55-99dbf27bdd6e" />


### Step 7: Verify Repository Files on GitHub

- Opened the GitHub repository.
- Checked the available files, including `develop.txt`, `feat1.txt`, `feat2.txt`, `file.txt` and `greetings.txt`.
- Verified the repository contents after the previous branch operations.

<img width="1920" height="1080" alt="Screenshot (133)" src="https://github.com/user-attachments/assets/d1df4171-cfba-4fa7-b628-5c58a26b41f4" />


### Step 8: Make Changes in VS Code

- Opened the Git demo project in Visual Studio Code.
- Switched between `branch-A` and `branch-B`.
- Made different changes to the `greetings.txt` file in both branches.
- Prepared the changes to demonstrate a merge conflict.

<img width="1920" height="1080" alt="Screenshot (134)" src="https://github.com/user-attachments/assets/2a1de7d8-be1b-4ac9-a87f-a49be09296e7" />


### Step 9: Generate a Merge Conflict

- Attempted to merge the branches after making different changes to the same file.
- Git identified conflicting changes in `greetings.txt`.
- Opened the file in VS Code to examine the conflict.

<img width="1920" height="1080" alt="Screenshot (135)" src="https://github.com/user-attachments/assets/07f1f5d8-cb51-4ad0-81ee-f7201f29c6f7" />


### Step 10: Resolve the Merge Conflict

- Examined the conflicting changes from both branches.
- Selected and combined the required changes in VS Code.
- Removed the conflict markers.
- Saved the resolved file and completed the merge operation.



### Step 11: Verify the Resolved Changes on GitHub

- Opened the GitHub repository after resolving the conflict.
- Checked the updated repository contents.
- Verified that the final changes were reflected in the repository.

<img width="1920" height="1080" alt="Screenshot (137)" src="https://github.com/user-attachments/assets/c2389a8d-8add-426e-b509-bc0ccbbff164" />


## 12. Conclusion

Through this practical session, I learned about Git collaboration and remote repository operations. I practised Fast-Forward and ORT merging, branch creation and deletion, and committing changes using the Vim editor. I also understood how merge conflicts occur when different branches modify the same file and how to resolve them using Visual Studio Code. This session helped me understand the importance of Git collaboration and conflict resolution in team-based development.
