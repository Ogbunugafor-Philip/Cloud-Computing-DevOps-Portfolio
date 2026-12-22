# Module 4: GitHub Workflow – From Repository to Merge

## Introduction

In collaborative software development, it is important to have a clear workflow that prevents code conflicts, ensures quality, and makes teamwork smoother. GitHub provides an industry-standard process where developers create repositories, document them with a README file, work on separate branches, and submit Pull Requests (PRs) for review before merging changes into the main branch. This project introduces students to this fundamental GitHub workflow, which is the backbone of modern DevOps and software engineering practices.

## Statement of Problem
Without a structured workflow, developers often overwrite each other’s work, lose track of changes, and introduce errors into the main codebase. Many projects fail because there is no documentation, no process for reviewing code, and no method to keep the project history clean. To solve this, teams need a process where:

- The repository serves as the single source of truth,
- Documentation provides guidance to all contributors,
- New features and fixes are developed in isolated branches, and
- Pull Requests enforce reviews before changes are accepted.

This project addresses these problems by teaching a step-by-step GitHub workflow from repository creation to merging contributions.

## Objectives
i.	To create a GitHub repository with a structured README that describes the project.

ii.	To practice using branches for feature development without affecting the main branch.

iii.	To use Pull Requests (PRs) as a mechanism for reviewing and approving code changes.

iv.	To merge approved changes into the main branch, ensuring a clean and professional workflow.

## Project Steps
Step 1: Register to Github and Create a Repository

Step 2: Create a Branch

Step 3: Make Changes

Step 4: Open a Pull Request (PR)

Step 5: Review and Merge

Step 6: Understanding Git Commands in the Terminal


## Project Implementation 

### Step 1: Register to GitHub and Create a Repository

Before we can collaborate on code, we need a central place to store it. A GitHub repository serves as the single source of truth where all files, commits, and history are tracked. Creating a repo also gives every contributor a starting point with shared documentation.

- Go to https://github.com and sign up for a free account
  

 
-Create your free account and then log in into your github



- Once logged in, click the “+” button → New repository
  

 
- Give your repository a name (e.g., github-workflow-demo)
  

 
- Add a description (optional, but recommended)
  

 
- Check “Add a README file” so the repository has an initial document
 


- Click Create repository
  

  
 


### Step 2: Create a Branch

Branches allow us to work on new features without touching the main codebase. This prevents mistakes from breaking the main branch and makes it easier to isolate, test, and review changes before merging.

- In your repository, open the branch dropdown (default is main)
  

 

- Type the name of a new branch, e.g., feature-update-readme
  

 
- Click Create branch.
  

 


## Step 3: Make Changes
Now that we’re on a branch, we can safely edit files or add new ones without affecting the main project. This keeps experiments and new features separate until they’re ready.

- On your new branch, open the README.md file.
  
 
- Click the pencil ✏️ icon to edit the file
  

 
- Add a line such as: “This is an update made from the feature branch”
  

 

- Write a commit message (e.g., Updated README with feature branch note)
  

 
- Make sure Commit directly to the feature-update-readme branch is selected. Click Commit changes.
  


 

### Step 4: Open a Pull Request (PR)

Pull Requests are a way to propose changes and get feedback before merging them into the main branch. This step allows for review, discussion, and quality control, which are all standard practices in real-world teams.

- After committing, GitHub will suggest opening a Pull Request. Click Compare & pull request.
  



- Add a title (e.g., “Update README from feature branch”).
- 

 
- Write a short description of what you changed
 


- Review the differences between your branch and the main branch

- Click Create Pull Request
 

### Step 5: Review and Merge

Merging is the final step that brings your branch changes into the main codebase. Reviewing first ensures that mistakes are caught early, and merging keeps the history clean and traceable.

- Open your Pull Request
 


- Review the changes (or ask a teammate to review)

- Once satisfied, click Merge pull request
 

- Confirm by clicking Confirm merge
  

 

### Step 6: Understanding Git Commands in the Terminal

While GitHub’s web interface is useful, most DevOps engineers work directly in the terminal. These are the most important Git commands to practice and understand:

- git clone <repository-url> → Download a repository from GitHub to your computer.
- git branch → Show all branches in your project.
- git checkout -b <branch-name> → Create and switch to a new branch.
- git add <filename> → Stage a file for commit.
- git commit -m "message" → Save changes with a description.
- git push origin <branch-name> → Upload your branch and changes to GitHub.
- git checkout <main> → Switch back to the main branch.
- git merge <branch-name> → Merge a feature branch into the main branch.
- git pull origin <main> → Update your local project with the latest changes from GitHub.

## Conclusion
By completing this project, you’ve learned the end-to-end GitHub workflow that underpins modern collaborative development. You now understand how to create repositories, branch off for safe feature development, make commits that document your changes, and open Pull Requests that encourage peer review and maintain quality. Beyond the web interface, you also practiced essential Git commands in the terminal — the true language of DevOps engineers.
This workflow ensures that every project you work on is structured, traceable, and professional. Whether you are working alone or on a large team, following this process helps avoid conflicts, improves code quality, and keeps your history clean. Mastering it is a vital step toward becoming a confident DevOps practitioner ready for real-world projects.

