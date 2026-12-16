# Day 6 – Git Branching & Merging

## 1. Introduction to Git Branching

Git Branching is a feature in Git that allows developers to create separate branches to work on different features or changes without affecting the main project.

Each branch represents an independent line of development. Developers can make changes, commit them and later combine their work with another branch.

### Why is Branching Used?

- To work on multiple features simultaneously.
- To avoid affecting the main branch.
- To test new changes safely.
- To support teamwork and parallel development.

### Common Types of Branches

- **Main Branch:** Contains the stable version of the project.
- **Feature Branch:** Used to develop new features.
- **Development Branch:** Used for ongoing development and testing.

## 2. Introduction to Git Merging

Git Merging is the process of combining changes from one branch into another branch.

For example, after completing work in a `dev` branch, we can merge those changes into the `main` branch.

### Types of Git Merge

**1. Fast-Forward Merge**

- Occurs when the target branch has no new commits since the feature branch was created.
- Git simply moves the target branch pointer forward.
- No separate merge commit is created.

**2. ORT Merge Strategy**

- ORT stands for *Ostensibly Recursive's Twin*.
- It is Git's default merge strategy for merging two branches.
- It combines changes from both branches.
- It creates a merge commit when branches have diverged and may report conflicts if changes cannot be combined automatically.

## 3. Difference Between Branching and Merging

| Branching | Merging |
|---|---|
| Creates a separate line of development. | Combines changes from different branches. |
| Allows independent work. | Integrates completed work. |
| Does not combine changes. | Brings changes together. |
| Used while developing features. | Used after completing development. |

## 4. Practical Implementation

### Step 1: Create a Repository on GitHub

- Opened GitHub and created a new repository named `git-demo`.
- Viewed the repository setup instructions provided by GitHub.

<img width="940" height="423" alt="image" src="https://github.com/user-attachments/assets/ee23b718-1b8c-4730-aa45-3d38e92ac316" />


### Step 2: Initialize the Local Repository

- Opened Git Bash.
- Executed Git commands to initialize and prepare the local repository.
- Checked the repository files and performed the initial Git operations.
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/d92a125c-5ac0-4733-9a81-442441f68f50" />


### Step 3: Connect the Local Repository with GitHub

- Viewed the commands provided by GitHub for connecting an existing local repository.
- Used the remote repository URL to connect the local repository with GitHub.

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/8909a7dc-99b2-44d4-b112-7cd7bff8be81" />


### Step 4: Push the Local Repository to GitHub

- Executed the Git commands in Git Bash to connect and push the local repository.
- Verified the remote repository operations.

<img width="940" height="213" alt="image" src="https://github.com/user-attachments/assets/5ede577b-1285-42e6-99bb-07f96ab62816" />


### Step 5: Explore Branches on GitHub

- Opened the branch selection option in the GitHub repository.
- Viewed the available branches.
- Understood how branches can be selected and accessed from GitHub.

**Screenshot 5 – GitHub Branch Selection**

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/1be193c8-65ca-432a-a3d7-e5f8ae94c7b9" />


### Step 6: Verify Repository Files on GitHub

- Checked the files available in the GitHub repository.
- Verified that the repository contents were uploaded successfully.

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/7d7d674a-127a-4fbe-81b2-43eb3778b08e" />


### Step 7: Edit and Commit Changes on GitHub

- Opened the README file in the GitHub repository.
- Edited the file content.
- Added a commit message and saved the changes using the Commit Changes option.

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/4e03a5d1-d89c-4f7b-adf5-0e836c179d5d" />


### Step 8: Switch Branches and Pull Changes

Used the following commands in Git Bash:

```bash
git switch main
git switch dev
git pull
```

- Switched between the `main` and `dev` branches.
- Pulled the latest changes from the remote repository.
- Checked the updated repository files.


<img width="940" height="1193" alt="image" src="https://github.com/user-attachments/assets/7c1df815-c1ec-4192-ab5c-64377440c263" />



### Step 9: Verify Updated Files on GitHub

- Opened the GitHub repository again.
- Checked the updated repository contents after performing the Git operations.


<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/47b5d7e7-d2ff-4fee-bba1-586296618ab9" />


### Step 10: Perform Branching and Check Commit History

Used Git commands to work with branches and inspect the commit history.

```bash
git branch
git log --oneline
```

- Checked the available branches.
- Viewed the commit history in a compact format.
- Observed the branch and commit information.


<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/f00299fd-275e-492c-9d00-3ec9d7ada166" />


### Step 11: Perform and Verify Merge Operations

- Continued working with Git branches in Git Bash.
- Practised combining branch changes using Git merge operations.
- Checked the repository and commit history to understand the changes after merging.

```bash
git merge dev
git log --oneline
```


<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/099a0a79-28e0-4923-ba9e-56e38380ad8d" />


## 5. Conclusion

Through this practical session, I learned how to create and switch between Git branches, work with remote repositories, push and pull changes, and understand the process of merging branches. I also learned about Fast-Forward merging and the ORT merge strategy. This session helped me understand how Git branching and merging are useful in collaborative software development.
