# 🔧 Git & GitHub

> **CodeForge: Python Backend Engineering Bootcamp — Module 1**
> 📦 1 Class | 🎯 Beginner Friendly | ⏱️ No Prior Experience Required

---

# 🎯 What Is This Class About?

Before becoming a software developer, you need to learn one very important thing:

> **How do I safely manage my code?**

Imagine you are writing a Python project.

Today your code works.

Tomorrow you add something and it breaks.

Then you think:

> "I wish I could go back to yesterday's working version."

This is exactly one of the problems **Git** solves.

Git allows you to:

* Save different versions of your code
* See what changed
* Go back to older versions
* Work on new features without damaging the main code
* Work with other developers
* Keep a complete history of your project

And **GitHub** allows you to store Git repositories online and collaborate with other developers.

---

# 📚 What You'll Learn

By the end of this class, you should understand:

* What Version Control is
* What Git is
* What GitHub is
* The difference between Git and GitHub
* How Git tracks files
* How to create a Git repository
* How to stage and commit changes
* How to view your Git history
* How branches work
* How merging works
* How to resolve merge conflicts
* How to connect Git to GitHub
* How to push and pull code
* How to clone repositories
* How GitHub Issues work
* How Pull Requests work
* How teams use Git and GitHub

---

# 1️⃣ Version Control — The Foundation

---

## 1.1 What Is Version Control?

### Definition

**Version Control** is a system that records changes made to files over time so that you can see, manage, and restore different versions of your project.

In simple words:

> **Version Control = A history system for your code.**

---

## 🧠 Real-Life Analogy

Imagine you are writing an important document.

You save:

```text
assignment.docx
assignment-final.docx
assignment-final-2.docx
assignment-final-really-final.docx
assignment-final-really-final-new.docx
```

Very soon, you don't know which file is actually the correct one.

😵

Version control solves this problem.

Instead of creating hundreds of files:

```text
project-v1
project-v2
project-v3
project-v4
```

Git keeps the history inside the same project.

You can have:

```text
Project
 ├── Current code
 └── Complete history of changes
```

---

## 1.2 Why Do We Need Version Control?

Without version control, several problems occur.

### Problem 1 — You can lose working code

You make a change:

```text
Before:
Login works

After:
Login is broken
```

Without Git, recovering the old code can be difficult.

With Git, you can inspect previous versions.

---

### Problem 2 — You don't know what changed

Suppose yesterday you had:

```python
print("Hello")
```

Today you have:

```python
print("Hello World")
```

Git can show you exactly what changed.

---

### Problem 3 — Multiple developers can overwrite each other's work

Developer A changes:

```text
login.py
```

Developer B also changes:

```text
login.py
```

Without a proper version-control workflow, their changes can easily conflict.

Git provides tools for managing this.

---

### Problem 4 — Experimenting becomes dangerous

Suppose your application works perfectly.

You want to try a completely new feature.

Without Git, you might be afraid to change the existing code.

With Git branches, you can create:

```text
main
   \
    feature/new-login
```

and experiment safely.

---

## 1.3 Types of Version Control Systems

There are three common concepts you should know.

### 1. Local Version Control

The history exists only on your own computer.

```text
Your Computer
     │
     └── Version History
```

---

### 2. Centralized Version Control

There is one central server.

```text
          Server
         /      \
      Dev A    Dev B
```

Examples include older systems such as:

* SVN
* Perforce

---

### 3. Distributed Version Control

Every developer has a complete repository.

```text
          GitHub
         /  |  \
       /    |    \
    Dev A Dev B Dev C
```

Each developer can have the project's history locally.

**Git is a Distributed Version Control System (DVCS).**

---

# 1.4 Git vs GitHub

This is one of the most important concepts in this class.

## Git

**Git is a version control system.**

It is software that runs on your computer.

It tracks changes in your project.

Example:

```bash
git add .
git commit -m "Add login feature"
```

---

## GitHub

**GitHub is an online platform for hosting Git repositories and collaborating with other developers.**

GitHub provides features such as:

* Repository hosting
* Pull Requests
* Issues
* Code Reviews
* Team collaboration
* Project management
* GitHub Actions
* Discussions

---

## 🧠 Easy Analogy

Think about:

### Git = Camera

Git records snapshots/history of your project.

### GitHub = Google Drive + collaboration platform for Git repositories

GitHub gives you an online place to store and collaborate around that Git repository.

---

### Important

Git and GitHub are **not the same thing**.

```text
Git
 ↓
Version Control System

GitHub
 ↓
Online platform built around Git
```

Other platforms also work with Git:

* GitLab
* Bitbucket
* Azure Repos

You can use Git without GitHub.

---

# 1.5 What Is Distributed Version Control?

In Git, your repository exists locally on your computer.

For example:

```text
Your Laptop
└── my-project/
    └── .git/
```

Git stores the project's history locally.

You can work without internet.

For example:

```bash
git add .
git commit -m "Add user registration"
```

does not require GitHub.

Later, you can send your changes to GitHub.

---

# 1.6 The Git Workflow

A simplified Git workflow looks like this:

```text
Write Code
    ↓
Git sees changes
    ↓
git add
    ↓
Staging Area
    ↓
git commit
    ↓
Git History
    ↓
git push
    ↓
GitHub
```

We will understand every step throughout this class.

---

# 1.7 What Is a Git Repository?

A **repository**, often called a **repo**, is a project tracked by Git.

For example:

```text
my-python-project/
│
├── app.py
├── requirements.txt
└── .git/
```

The `.git` directory contains Git's internal information and history.

When you run:

```bash
git init
```

Git creates this repository information.

---

# 1.8 Local Repository vs Remote Repository

## Local Repository

The repository on your computer.

```text
Your Laptop
└── my-project
```

---

## Remote Repository

A repository stored somewhere else, usually on a server.

For example:

```text
GitHub
└── my-project
```

---

### Complete Picture

```text
┌─────────────────────┐
│     Your Computer   │
│                     │
│  Local Repository   │
└──────────┬──────────┘
           │
       git push
           ↓
┌─────────────────────┐
│       GitHub        │
│                     │
│ Remote Repository   │
└─────────────────────┘
```

---

# 2️⃣ Git Installation & Configuration

---

# 2.1 Installing Git

Git must be installed on your computer before using Git commands.

Download Git from the official Git website:

**https://git-scm.com/**

After installing it, open:

* Terminal
* Command Prompt
* PowerShell
* Git Bash
* VS Code Terminal

---

# 2.2 Checking Git Installation

Run:

```bash
git --version
```

You should see something similar to:

```text
git version 2.x.x
```

The exact version may be different.

---

# 2.3 What Is Git Configuration?

Git needs to know who is making commits.

We configure:

```text
Name
Email
```

Think of this like signing your work.

---

# 2.4 Configure Your Name

Run:

```bash
git config --global user.name "Your Name"
```

Example:

```bash
git config --global user.name "Rahim Ahmed"
```

---

# 2.5 Configure Your Email

Run:

```bash
git config --global user.email "your@email.com"
```

Example:

```bash
git config --global user.email "rahim@example.com"
```

Use an email associated with your GitHub account when appropriate.

---

# 2.6 What Does `--global` Mean?

This:

```bash
git config --global
```

means:

> Apply this configuration to Git repositories for this user on this computer.

So you normally configure your name and email once.

---

# 2.7 Global vs Local Configuration

### Global

Applies broadly to your Git repositories.

```bash
git config --global user.name "Your Name"
```

### Local

Applies only to the current repository.

```bash
git config user.name "Different Name"
```

Local configuration can override the global configuration for that repository.

---

# 2.8 Checking Configuration

Run:

```bash
git config --list
```

Or:

```bash
git config user.name
```

and:

```bash
git config user.email
```

---

# 2.9 Getting Help

Git has built-in documentation.

```bash
git help
```

You can also use:

```bash
git help commit
```

or:

```bash
git commit --help
```

For quick command help:

```bash
git commit -h
```

---

# 3️⃣ Git Basics — Your First Repository

Now we will create our first Git repository.

---

# 3.1 Create a Project

Create a folder:

```text
hello-git
```

Open the folder in VS Code.

Create:

```text
hello.py
```

Put this inside:

```python
print("Hello Git!")
```

---

# 3.2 Initialize Git

Open the terminal inside the project.

Run:

```bash
git init
```

You have now told Git:

> "Start tracking this project."

Git creates a hidden `.git` directory.

Your project becomes:

```text
hello-git/
│
├── hello.py
└── .git/
```

---

# 3.3 What Is the Working Directory?

The **Working Directory** is the actual project files you are currently working on.

Example:

```text
hello-git/
│
├── hello.py
└── README.md
```

When you edit these files, you are changing the working directory.

---

# 3.4 What Is the Staging Area?

This is one of the most important Git concepts.

Git has an intermediate area called the **Staging Area**.

Think of it like packing a bag.

You have many things in your room:

```text
👕 Shirt
📕 Book
💻 Laptop
🎧 Headphones
```

You decide what to put into your bag.

The bag is like the **staging area**.

---

## Git's Three Important Areas

```text
Working Directory
       ↓
   git add
       ↓
Staging Area
       ↓
  git commit
       ↓
Git Repository
```

---

# 3.5 Check Repository Status

Run:

```bash
git status
```

You might see:

```text
Untracked files:
    hello.py
```

This means:

> Git knows the file exists, but it is not tracking it yet.

---

# 3.6 Add a File

Run:

```bash
git add hello.py
```

Now check:

```bash
git status
```

You should see something like:

```text
Changes to be committed:
    new file: hello.py
```

The file is now staged.

---

# 3.7 Add All Files

Instead of:

```bash
git add hello.py
```

you can use:

```bash
git add .
```

The `.` means:

> Current directory and its relevant contents.

This stages changes in the project.

---

# 3.8 What Is a Commit?

A **commit** is a saved point in Git history.

Run:

```bash
git commit -m "Add hello world program"
```

The `-m` means message.

The text inside quotes describes the change.

---

## 🧠 Analogy

Think of a commit as a checkpoint in a video game.

```text
Game Start
   ↓
Checkpoint 1
   ↓
Checkpoint 2
   ↓
Checkpoint 3
```

Git commits are similar:

```text
Commit 1
   ↓
Commit 2
   ↓
Commit 3
```

You can inspect these historical checkpoints.

---

# 3.9 The Complete Basic Flow

```bash
git status
```

```bash
git add .
```

```bash
git commit -m "Initial commit"
```

This is one of the most important Git workflows to remember.

---

# 3.10 Writing Good Commit Messages

Bad:

```bash
git commit -m "changes"
```

Bad:

```bash
git commit -m "update"
```

Bad:

```bash
git commit -m "stuff"
```

Better:

```bash
git commit -m "Add user registration"
```

Better:

```bash
git commit -m "Fix login validation"
```

Better:

```bash
git commit -m "Add PostgreSQL database connection"
```

A commit message should tell another developer:

> **What changed?**

---

# 3.11 Viewing Commit History

Run:

```bash
git log
```

You will see information about previous commits.

For a compact version:

```bash
git log --oneline
```

Example:

```text
a12bc34 Add login validation
8de1234 Add registration
45ab678 Initial commit
```

---

# 3.12 What Is `git diff`?

`git diff` shows changes that have not been staged.

Suppose you had:

```python
print("Hello")
```

and changed it to:

```python
print("Hello Git!")
```

Run:

```bash
git diff
```

Git can show the difference.

This is extremely useful before committing.

---

# 4️⃣ Files & Commits — Managing Your Code

A file can move through different Git states.

---

# 4.1 The File Lifecycle

A simplified lifecycle is:

```text
Untracked
   ↓
git add
   ↓
Staged
   ↓
git commit
   ↓
Committed
```

After modifying a committed file:

```text
Committed
   ↓
Modify file
   ↓
Modified
   ↓
git add
   ↓
Staged
   ↓
git commit
   ↓
Committed again
```

---

# 4.2 Untracked Files

An **untracked file** is a file Git knows exists but is not currently tracking.

Example:

```text
hello.py
```

After:

```bash
git init
```

Git may show:

```text
Untracked files:
    hello.py
```

---

# 4.3 Modified Files

Suppose `hello.py` was already committed.

You change:

```python
print("Hello Git!")
```

to:

```python
print("Hello Git and GitHub!")
```

Now Git recognizes that the file has changed.

Its state becomes:

```text
Modified
```

---

# 4.4 Staged Files

Run:

```bash
git add hello.py
```

Now the changes are staged.

```text
Modified
   ↓
git add
   ↓
Staged
```

The staged version is what will be included in the next commit.

---

# 4.5 Committed Files

After:

```bash
git commit -m "Update greeting"
```

the change becomes part of Git's history.

---

# 4.6 `.gitignore`

Sometimes there are files you **do not want Git to track**.

For example:

```text
node_modules/
.env
__pycache__/
*.log
```

These may contain:

* Dependencies
* Secrets
* Temporary files
* Generated files
* Logs

Create a file:

```text
.gitignore
```

Example:

```gitignore
.env
__pycache__/
*.log
```

Now Git can ignore those files.

---

# 4.7 Why Should We Never Commit Secrets?

Suppose you have:

```env
DATABASE_PASSWORD=secret123
API_KEY=abc123
```

You should not normally put this into a public repository.

Instead:

```text
.env
```

should usually be in `.gitignore`.

Example:

```gitignore
.env
```

Then create an example file such as:

```text
.env.example
```

containing safe placeholders:

```env
DATABASE_PASSWORD=
API_KEY=
```

---

# 4.8 Important: `.gitignore` Is Not a Magic Eraser

If you already committed a secret, simply adding it to `.gitignore` does **not** remove it from Git history.

You must treat the secret as exposed and rotate/revoke it.

For example:

```text
API Key leaked
       ↓
Revoke old key
       ↓
Generate new key
       ↓
Fix repository/history if necessary
```

---

# 4.9 Commit Best Practices

A good commit should generally be:

### Small

Avoid putting unrelated changes into one commit.

Instead of:

```text
"Build entire application"
```

you might have:

```text
Add user model
Add authentication endpoint
Add login validation
Fix password validation
```

---

### Clear

Write what changed.

Good:

```bash
git commit -m "Add user registration endpoint"
```

---

### Meaningful

The commit should represent a logical change.

---

# 4.10 Reviewing Previous Commits

Useful commands:

```bash
git log
```

```bash
git log --oneline
```

```bash
git show <commit-id>
```

Example:

```bash
git show a12bc34
```

This lets you inspect a specific commit.

---

# 5️⃣ Branching — Working Without Fear

Branches are one of Git's most powerful features.

---

# 5.1 What Is a Branch?

A **branch** is an independent line of development in a Git repository.

In simple language:

> **A branch lets you work on something separately from another line of development.**

---

# 5.2 Real-Life Analogy

Imagine you have a working restaurant.

You want to test a new menu.

You don't want to replace the existing menu immediately.

So you make a copy:

```text
Current Menu
     ↓
Test Menu
```

You experiment with the test menu.

If it works:

```text
Test Menu
     ↓
Approved
     ↓
Main Menu
```

A Git branch works similarly.

---

# 5.3 Why Do We Use Branches?

Suppose your main application is working:

```text
main
```

You want to add:

```text
Payment System
```

Instead of directly changing `main`:

```text
main
 ↓
Huge payment changes
```

create:

```text
main
  \
   feature/payment
```

You can work safely.

---

# 5.4 What Is `main`?

`main` is commonly used as the default branch name.

It usually represents the primary line of development.

Important:

> `main` is not magically special inside Git. It is simply a commonly used branch name and is often configured as the default branch.

---

# 5.5 View Branches

Run:

```bash
git branch
```

Example:

```text
* main
```

The `*` indicates the branch you are currently on.

---

# 5.6 Create a Branch

Run:

```bash
git branch feature/login
```

Now:

```text
main
feature/login
```

But creating a branch does not automatically switch you to it.

---

# 5.7 Switch Branches

Modern Git recommends:

```bash
git switch feature/login
```

Now you are working on:

```text
feature/login
```

---

# 5.8 Create and Switch in One Command

You can use:

```bash
git switch -c feature/login
```

This means:

> Create the branch and switch to it.

---

# 5.9 Older `checkout` Command

You may also see:

```bash
git checkout feature/login
```

or:

```bash
git checkout -b feature/login
```

These still exist, but `git switch` is easier for beginners because it is specifically designed for branch switching.

---

# 5.10 Renaming a Branch

Rename the current branch:

```bash
git branch -M main
```

Or:

```bash
git branch -m old-name new-name
```

---

# 5.11 Deleting a Branch

After merging a feature branch:

```bash
git branch -d feature/login
```

If Git refuses because the branch contains unmerged changes, you can force deletion with:

```bash
git branch -D feature/login
```

Be careful with `-D`.

---

# 5.12 Branch Naming Convention

Good:

```text
feature/login
feature/payment
feature/user-profile
fix/login-error
fix/password-validation
docs/update-readme
refactor/auth-service
```

Avoid:

```text
test
abc
mybranch
new
final
final2
final-final
```

A branch name should communicate its purpose.

---

# 6️⃣ Merging — Bringing Work Together

---

# 6.1 What Is a Merge?

A **merge** combines changes from one branch into another branch.

Example:

```text
main
  \
   feature/login
```

After finishing the feature:

```text
main
  \
   feature/login
          \
           merge
```

The feature becomes part of `main`.

---

# 6.2 Important Rule

Suppose you are on:

```text
feature/login
```

and want to merge it into:

```text
main
```

You normally switch to `main` first:

```bash
git switch main
```

Then:

```bash
git merge feature/login
```

Think:

> **Switch to the branch that should receive the changes, then merge the source branch.**

---

# 6.3 Example

Start:

```text
main
```

Create:

```bash
git switch -c feature/login
```

Make changes.

Commit:

```bash
git add .
git commit -m "Add login feature"
```

Switch back:

```bash
git switch main
```

Merge:

```bash
git merge feature/login
```

---

# 6.4 Fast-Forward Merge

Sometimes `main` has not changed since the feature branch was created.

Example:

```text
A---B---C
        ↑
      feature
```

`main` points to:

```text
A
```

Git can simply move `main` forward:

```text
A---B---C
        ↑
      main
      feature
```

This is called a **Fast-Forward Merge**.

---

# 6.5 Three-Way Merge

Suppose both branches have developed independently.

```text
      B---C
     /
A---D
     \
      E---F
```

Now Git needs to combine different histories.

Git can perform a **three-way merge** using:

1. Common ancestor
2. First branch
3. Second branch

A merge commit may be created.

Conceptually:

```text
      B---C
     /     \
A---D       M
     \     /
      E---F
```

---

# 6.6 What Is a Merge Conflict?

A **merge conflict** happens when Git cannot automatically decide which change should be kept.

Example:

Developer A changes:

```text
Hello World
```

to:

```text
Hello Python
```

Developer B changes the same line to:

```text
Hello Git
```

Git cannot automatically decide:

```text
Python?
or
Git?
```

So Git asks a human to resolve it.

---

# 6.7 What Does a Conflict Look Like?

Git may place markers in the file:

```text
<<<<<<< HEAD
Hello Python
=======
Hello Git
>>>>>>> feature/git
```

Meaning:

```text
<<<<<<< HEAD
Your current branch's version

=======
Other branch's version

>>>>>>> feature/git
```

---

# 6.8 Resolving a Conflict

Suppose you decide the correct version is:

```text
Hello Python and Git
```

Edit the file so it contains:

```text
Hello Python and Git
```

Remove the conflict markers.

Then:

```bash
git add .
```

and:

```bash
git commit
```

The merge is now completed.

---

# 6.9 Aborting a Merge

If you started a merge and decide:

> "I don't want to deal with this right now."

You can often run:

```bash
git merge --abort
```

This attempts to return the repository to the state before the merge began.

---

# 7️⃣ Remote Repositories — Connecting to the Cloud

Now we connect our local Git repository to GitHub.

---

# 7.1 What Is a Remote Repository?

A **remote repository** is another copy of your Git repository stored somewhere else.

Usually:

```text
GitHub
```

is used as the remote.

---

# 7.2 Local vs Remote

```text
YOUR COMPUTER
┌────────────────────┐
│ Local Repository   │
└─────────┬──────────┘
          │
          │ push
          ↓
┌────────────────────┐
│ GitHub Repository  │
│ Remote Repository  │
└────────────────────┘
```

---

# 7.3 What Is `origin`?

When you connect a local repository to GitHub, the remote is commonly named:

```text
origin
```

For example:

```text
origin → https://github.com/username/project.git
```

`origin` is simply a nickname.

It is not a special server.

---

# 7.4 Add a Remote

Suppose you created a GitHub repository.

GitHub gives you a repository URL.

You can connect it:

```bash
git remote add origin https://github.com/username/project.git
```

---

# 7.5 View Remotes

Run:

```bash
git remote -v
```

Example:

```text
origin  https://github.com/username/project.git (fetch)
origin  https://github.com/username/project.git (push)
```

---

# 7.6 What Is `git clone`?

`git clone` downloads a Git repository from a remote location to your computer.

Example:

```bash
git clone https://github.com/username/project.git
```

Git creates a local copy.

```text
GitHub
   ↓
git clone
   ↓
Your Computer
```

---

# 7.7 Clone vs Init

This difference is important.

## `git init`

You already have a project.

```text
Existing folder
      ↓
   git init
      ↓
Git repository
```

---

## `git clone`

A repository already exists somewhere else.

```text
GitHub repository
      ↓
   git clone
      ↓
Local repository
```

---

# 7.8 What Is `git push`?

`git push` sends your local commits to a remote repository.

```bash
git push
```

Conceptually:

```text
Local commits
     ↓
git push
     ↓
GitHub
```

---

# 7.9 First Push

You may use:

```bash
git push -u origin main
```

The `-u` sets an upstream relationship between the local branch and the remote branch.

After that, you can often simply use:

```bash
git push
```

---

# 7.10 What Is `git pull`?

`git pull` gets changes from a remote repository and integrates them into your current local branch.

Conceptually:

```text
GitHub
   ↓
git pull
   ↓
Your local branch
```

---

# 7.11 What Is `git fetch`?

`git fetch` downloads information and commits from the remote without automatically integrating those changes into your current branch.

```bash
git fetch
```

Think:

```text
fetch = "Tell me what changed."

pull = "Get the changes and integrate them."
```

---

# 7.12 Pull vs Fetch

### `git fetch`

```text
Remote
  ↓
Local remote-tracking information
```

Your current working branch is not automatically changed.

### `git pull`

Conceptually:

```text
git fetch
+
integration
```

The exact integration method can depend on configuration and repository state.

---

# 7.13 Local Branch vs Remote-Tracking Branch

You might see:

```text
main
origin/main
```

These are different concepts.

```text
main
```

is your local branch.

```text
origin/main
```

is your local reference to the `main` branch on the remote named `origin`.

---

# 8️⃣ GitHub — Your Code's New Home

---

# 8.1 What Is GitHub?

GitHub is a platform where developers can:

* Host Git repositories
* Share code
* Collaborate
* Review code
* Track issues
* Manage projects
* Create Pull Requests
* Build a developer portfolio

Official website:

**https://github.com/**

---

# 8.2 Create a GitHub Account

Go to:

```text
https://github.com/
```

Create an account.

Choose a professional username because your GitHub profile can become part of your developer portfolio.

---

# 8.3 Create Your First Repository

On GitHub:

1. Click **New repository**
2. Enter repository name
3. Add a description if desired
4. Choose Public or Private
5. Create the repository

Example:

```text
hello-git
```

---

# 8.4 Public vs Private Repository

## Public

Anyone can generally view the repository.

Useful for:

* Portfolio projects
* Open-source projects
* Learning projects
* Public documentation

---

## Private

Only authorized people can access it.

Useful for:

* Private company projects
* Personal projects
* Sensitive source code
* Work-in-progress projects

---

# 8.5 Repository Description

A good description quickly explains the project.

Bad:

```text
My project
```

Better:

```text
A beginner-friendly Python backend API built with FastAPI.
```

---

# 8.6 README

A `README.md` file explains your project.

A good README may contain:

```text
Project Name
Description
Features
Technologies
Installation
Environment Variables
How to Run
API Documentation
Project Structure
Screenshots
Contributing
License
```

---

# 8.7 Example README Structure

````markdown
# Todo API

A simple backend API for managing todo tasks.

## Features

- Create todo
- Update todo
- Delete todo
- List todos

## Technologies

- Python
- FastAPI
- PostgreSQL

## Installation

```bash
pip install -r requirements.txt
````

## Run

```bash
uvicorn main:app --reload
```

````

---

# 8.8 Repository Topics

GitHub allows repositories to have topics.

Example:

```text
python
fastapi
postgresql
backend
rest-api
````

Topics help people understand what technologies the project uses.

---

# 8.9 Building Your GitHub Profile

Your GitHub profile can show:

* Your repositories
* Contributions
* Projects
* Open-source work
* Profile README
* Developer activity

Think of GitHub as part of your public developer presence.

---

# 8.10 Repository Structure

A typical project might look like:

```text
my-project/
│
├── src/
├── tests/
├── .gitignore
├── README.md
├── requirements.txt
└── LICENSE
```

Different technologies will have different structures.

---

# 9️⃣ GitHub Collaboration — Working With Others

Git is powerful locally.

GitHub makes team collaboration much easier.

---

# 9.1 What Is an Issue?

A **GitHub Issue** is a place to track a task, bug, question, or improvement.

Example:

```text
Issue #12
Title:
Fix login validation

Description:
Users can submit empty passwords.
```

---

# 9.2 Why Use Issues?

Instead of saying in a group chat:

> "Someone fix the login."

Create:

```text
Issue #12
Fix login validation
```

Now the team can track:

* What needs to be done
* Who is working on it
* Status
* Discussion
* Related Pull Requests

---

# 9.3 Creating an Issue

A typical Issue contains:

```text
Title
Description
Labels
Assignee
Milestone
```

Example:

```text
Title:
Add user registration

Description:
Create an API endpoint for registering new users.

Assignee:
Rahim

Label:
feature
```

---

# 9.4 Issue Labels

Labels categorize issues.

Examples:

```text
bug
feature
documentation
enhancement
help wanted
good first issue
```

You can also create project-specific labels.

---

# 9.5 Assigning Issues

You can assign an issue to a team member.

Example:

```text
Issue:
Create login API

Assigned to:
Developer A
```

This makes responsibility clear.

---

# 9.6 Milestones

A **milestone** groups issues toward a larger goal.

Example:

```text
Milestone:
Version 1.0

Issues:
✓ User registration
✓ Login
✓ Logout
□ Password reset
□ Email verification
```

---

# 9.7 What Is a Pull Request?

A **Pull Request (PR)** is a request to merge changes from one branch into another branch.

Example:

```text
feature/login
      ↓
Pull Request
      ↓
main
```

A developer is essentially saying:

> "I finished this change. Please review it and consider merging it."

---

# 9.8 Why Use Pull Requests?

Pull Requests allow teams to:

* Review code
* Discuss changes
* Find bugs
* Suggest improvements
* Run automated tests
* Approve changes
* Merge safely

---

# 9.9 Creating a Pull Request

Typical process:

### Step 1

Create a branch:

```bash
git switch -c feature/login
```

### Step 2

Write code.

### Step 3

Stage:

```bash
git add .
```

### Step 4

Commit:

```bash
git commit -m "Add login endpoint"
```

### Step 5

Push:

```bash
git push -u origin feature/login
```

### Step 6

Open GitHub.

GitHub will usually provide an option to create a Pull Request for the pushed branch.

---

# 9.10 Pull Request Structure

A good PR should explain:

```text
Title:
Add login endpoint

Description:
- Added login API
- Added password validation
- Added authentication error handling

Testing:
- Tested valid login
- Tested invalid password
- Tested missing email
```

---

# 9.11 Code Review

A teammate reviews your Pull Request.

They may:

```text
Comment
Suggest changes
Approve
Request changes
```

---

# 9.12 Approving a Pull Request

If the reviewer thinks the changes are ready, they can approve the PR.

Conceptually:

```text
Developer
   ↓
Pull Request
   ↓
Code Review
   ↓
Approval
   ↓
Merge
```

---

# 9.13 Requesting Changes

A reviewer may say:

> "Please add validation for empty passwords."

The developer then changes the code, commits, and pushes again.

The same Pull Request updates automatically.

---

# 9.14 Merging a Pull Request

Once the required review/checks are complete, an authorized team member can merge the PR.

Conceptually:

```text
feature/login
      ↓
Pull Request
      ↓
Review
      ↓
Approval
      ↓
Merge
      ↓
main
```

---

# 🔟 Team Git Workflow — Simulating a Real Project

Now we combine everything.

This is the workflow you should practice as a team.

---

# 10.1 Forking a Repository

A **fork** is your GitHub-side copy of another user's repository under your own GitHub account.

Example:

```text
Original Repository
        ↓
      Fork
        ↓
Your GitHub Account
```

Forking is commonly used when you don't have direct write access to the original repository.

---

# 10.2 Clone Your Fork

After forking:

```bash
git clone https://github.com/YOUR-USERNAME/project.git
```

Then:

```bash
cd project
```

---

# 10.3 Create a Feature Branch

Never directly work on `main` when the team workflow requires feature branches.

Create:

```bash
git switch -c feature/add-login
```

Now:

```text
main
  \
   feature/add-login
```

---

# 10.4 Write Your Code

Make your changes.

Example:

```text
src/
├── auth/
│   ├── login.py
│   └── register.py
```

---

# 10.5 Check Your Changes

Run:

```bash
git status
```

Review the difference:

```bash
git diff
```

---

# 10.6 Stage Your Changes

```bash
git add .
```

Check:

```bash
git status
```

---

# 10.7 Commit Your Changes

```bash
git commit -m "Add login endpoint"
```

---

# 10.8 Push Your Feature Branch

```bash
git push -u origin feature/add-login
```

Now your branch exists on GitHub.

---

# 10.9 Open a Pull Request

Go to GitHub.

Create:

```text
feature/add-login
        ↓
Pull Request
        ↓
main
```

Explain what you changed.

---

# 10.10 Code Review

Your teammate reviews the code.

They might say:

```text
Looks good.
```

or:

```text
Please improve password validation.
```

---

# 10.11 Make Requested Changes

Modify the code.

Then:

```bash
git add .
```

```bash
git commit -m "Improve password validation"
```

```bash
git push
```

The existing Pull Request updates automatically.

---

# 10.12 Merge

After the review is complete:

```text
Pull Request
     ↓
Approved
     ↓
Merged
```

The feature becomes part of the target branch.

---

# 10.13 Keep Your Local Repository Updated

After your team merges new work, update your local branch.

For example:

```bash
git switch main
```

Then:

```bash
git pull
```

Now your local `main` contains the latest changes.

---

# 10.14 Updating Your Feature Branch

Suppose you are still working on:

```text
feature/payment
```

while other developers merged changes into:

```text
main
```

You may need to update your feature branch according to your team's workflow.

One straightforward approach is:

```bash
git switch main
git pull
git switch feature/payment
git merge main
```

Now your feature branch contains the latest `main` changes.

---

# 10.15 Team Workflow — Complete Picture

```text
                    GitHub
                       │
                       │
                  Main Repository
                       │
                  ┌────┴────┐
                  │         │
              Developer A Developer B
                  │         │
               Fork/Clone Fork/Clone
                  │         │
              Feature A   Feature B
                  │         │
                Commit     Commit
                  │         │
                 Push      Push
                  │         │
                  └────┬────┘
                       ↓
                 Pull Requests
                       ↓
                   Code Review
                       ↓
                    Approval
                       ↓
                     Merge
                       ↓
                    main
```

---

# 🔄 The Professional Git Workflow

This is the basic workflow you should memorize:

```text
1. Get the latest code
        ↓
2. Create a feature branch
        ↓
3. Write code
        ↓
4. Check changes
        ↓
5. git add
        ↓
6. git commit
        ↓
7. git push
        ↓
8. Open Pull Request
        ↓
9. Code Review
        ↓
10. Fix requested changes
        ↓
11. Merge
        ↓
12. Pull latest code
        ↓
13. Repeat
```

---

# 🧠 Git Commands You Must Know

| Command             | Purpose                                     |
| ------------------- | ------------------------------------------- |
| `git --version`     | Check Git version                           |
| `git config`        | Configure Git                               |
| `git init`          | Create a Git repository                     |
| `git status`        | Check current status                        |
| `git add`           | Stage changes                               |
| `git commit`        | Save changes to Git history                 |
| `git log`           | View commit history                         |
| `git diff`          | View unstaged changes                       |
| `git branch`        | View/manage branches                        |
| `git switch`        | Switch branches                             |
| `git merge`         | Merge branches                              |
| `git clone`         | Copy a remote repository                    |
| `git remote`        | Manage remote repositories                  |
| `git push`          | Send commits to remote                      |
| `git pull`          | Get and integrate remote changes            |
| `git fetch`         | Download remote updates without integrating |
| `git merge --abort` | Abort an ongoing merge                      |

---

# 🧩 The Most Important Git Concepts

Remember these five words:

```text
WORKING
   ↓
STAGE
   ↓
COMMIT
   ↓
PUSH
   ↓
GITHUB
```

### Working

You write or modify code.

### Stage

You select changes for the next commit.

```bash
git add .
```

### Commit

You save a checkpoint in Git history.

```bash
git commit -m "Add login"
```

### Push

You send your commits to the remote.

```bash
git push
```

### GitHub

Your remote repository and collaboration platform.

---

# ⚠️ Common Beginner Mistakes

---

## Mistake 1 — Forgetting `git add`

You modify a file and immediately run:

```bash
git commit -m "Update"
```

Git may tell you there is nothing staged.

Solution:

```bash
git add .
git commit -m "Update"
```

---

## Mistake 2 — Using meaningless commit messages

Avoid:

```bash
git commit -m "update"
```

Prefer:

```bash
git commit -m "Fix user authentication error"
```

---

## Mistake 3 — Working directly on `main`

For team projects, use feature branches when your team's workflow requires them.

```bash
git switch -c feature/my-feature
```

---

## Mistake 4 — Committing `.env`

Never casually commit secrets such as:

```text
API keys
Passwords
Database credentials
Private tokens
```

Use:

```text
.gitignore
```

---

## Mistake 5 — Thinking GitHub is Git

Remember:

```text
Git = Version Control

GitHub = Online Git platform
```

---

## Mistake 6 — Confusing `git pull` and `git push`

Think:

```text
push = My changes → Remote

pull = Remote changes → My local branch
```

---

# 🧪 Practical Exercise

Now let's practice everything.

---

# Exercise 1 — Create a Repository

Create:

```text
git-practice
```

Inside it create:

```text
hello.py
```

Add:

```python
print("Hello Git!")
```

Then run:

```bash
git init
```

---

# Exercise 2 — First Commit

Run:

```bash
git status
```

Then:

```bash
git add .
```

Then:

```bash
git commit -m "Add hello program"
```

Check:

```bash
git log --oneline
```

---

# Exercise 3 — Create a Feature Branch

Run:

```bash
git switch -c feature/greeting
```

Change:

```python
print("Hello Git!")
```

to:

```python
print("Hello Git and GitHub!")
```

Then:

```bash
git add .
git commit -m "Update greeting message"
```

---

# Exercise 4 — Merge

Switch back:

```bash
git switch main
```

Then:

```bash
git merge feature/greeting
```

Check:

```bash
git log --oneline
```

---

# Exercise 5 — GitHub

Create a GitHub repository.

Connect it:

```bash
git remote add origin YOUR_REPOSITORY_URL
```

Check:

```bash
git remote -v
```

Push:

```bash
git push -u origin main
```

Now open GitHub and verify your code.

---

# Exercise 6 — Team Challenge

Create teams of at least two people.

One person creates the repository.

The other person clones it.

Developer A:

```text
Create feature branch
Add a feature
Commit
Push
Open Pull Request
```

Developer B:

```text
Review Pull Request
Request changes or approve
Merge
```

Then switch roles.

---

# 🎯 Final Challenge

Build a small Python project:

```text
student-manager/
│
├── main.py
├── students.py
├── README.md
└── .gitignore
```

The project should support:

```text
Add student
List students
```

Use this workflow:

```text
Create repository
      ↓
git init
      ↓
First commit
      ↓
Create feature branch
      ↓
Write feature
      ↓
git add
      ↓
git commit
      ↓
git push
      ↓
Pull Request
      ↓
Review
      ↓
Merge
```

---

# 📝 Quick Revision

## What is Git?

Git is a distributed version control system used to track changes in files and manage project history.

---

## What is GitHub?

GitHub is an online platform for hosting Git repositories and collaborating on software projects.

---

## What is a repository?

A repository is a project managed by Git, including its tracked files and Git history.

---

## What is a commit?

A commit is a saved point in the project's Git history.

---

## What is a branch?

A branch is a separate line of development used to work on changes independently.

---

## What is a merge?

A merge combines changes from one branch into another.

---

## What is a remote?

A remote is a reference to another repository, commonly one hosted on GitHub.

---

## What is a Pull Request?

A Pull Request is a request to review and merge changes from one branch into another on a Git hosting platform such as GitHub.

---

# 🧠 Remember This Analogy

Imagine you are writing a book with a team.

```text
📖 Project
   │
   ├── Git
   │     ↓
   │   Keeps every version/history
   │
   ├── Branch
   │     ↓
   │   Separate draft
   │
   ├── Commit
   │     ↓
   │   Save a checkpoint
   │
   ├── GitHub
   │     ↓
   │   Online place for the project
   │
   └── Pull Request
         ↓
       "Please review my changes"
```

---

# 🚀 The Golden Rules of Git

### Rule 1

> **Commit often.**

### Rule 2

> **Write meaningful commit messages.**

### Rule 3

> **Use branches for separate features or fixes when working in a team.**

### Rule 4

> **Review your changes before committing.**

Use:

```bash
git diff
```

### Rule 5

> **Never commit secrets.**

### Rule 6

> **Pull/update before starting team work according to your team's workflow.**

### Rule 7

> **Don't be afraid of Git.**

Git becomes easy through practice.

---

# 🔄 One Final Visual

```text
                 💻 YOUR COMPUTER
                       │
                       │
                Working Directory
                       │
                    git add
                       ↓
                 📦 Staging Area
                       │
                  git commit
                       ↓
                🗃️ Git Repository
                       │
                   git push
                       ↓
                 ☁️ GitHub
                       │
                 Pull Request
                       ↓
                  👀 Code Review
                       │
                     Merge
                       ↓
                    🌿 main
                       │
                   git pull
                       ↓
                 💻 TEAM MEMBERS
```

---

# ✅ Module Checklist

Before finishing this module, make sure you can say **yes** to these:

* [ ] I understand what Version Control means.
* [ ] I understand what Git is.
* [ ] I understand what GitHub is.
* [ ] I understand the difference between Git and GitHub.
* [ ] I can install and check Git.
* [ ] I can configure my Git username and email.
* [ ] I can create a repository using `git init`.
* [ ] I understand the Working Directory.
* [ ] I understand the Staging Area.
* [ ] I can use `git status`.
* [ ] I can use `git add`.
* [ ] I can create commits.
* [ ] I can write meaningful commit messages.
* [ ] I can view commit history.
* [ ] I can use `git diff`.
* [ ] I understand untracked, modified, staged, and committed files.
* [ ] I know how `.gitignore` works.
* [ ] I understand branches.
* [ ] I can create a branch.
* [ ] I can switch branches.
* [ ] I can rename a branch.
* [ ] I can delete a branch.
* [ ] I understand merging.
* [ ] I understand merge conflicts.
* [ ] I know how to resolve a basic merge conflict.
* [ ] I know how to abort a merge.
* [ ] I understand local vs remote repositories.
* [ ] I can connect a repository to GitHub.
* [ ] I understand `origin`.
* [ ] I can clone a repository.
* [ ] I can push code to GitHub.
* [ ] I can pull changes.
* [ ] I understand `git fetch`.
* [ ] I understand local vs remote-tracking branches.
* [ ] I understand GitHub repositories.
* [ ] I know the difference between public and private repositories.
* [ ] I can create a basic README.
* [ ] I understand GitHub Issues.
* [ ] I understand Pull Requests.
* [ ] I understand code review.
* [ ] I can create a feature branch.
* [ ] I can push a feature branch.
* [ ] I can create a Pull Request.
* [ ] I can review a Pull Request.
* [ ] I understand how a team uses Git and GitHub.

---

# 🎉 Congratulations!

You now know the foundation of professional code collaboration.

The most important workflow to remember is:

```bash
git status
git add .
git commit -m "Meaningful message"
git push
```

And for team development:

```text
Pull Latest Code
      ↓
Create Branch
      ↓
Write Code
      ↓
Commit
      ↓
Push
      ↓
Pull Request
      ↓
Code Review
      ↓
Merge
```

> **Don't try to memorize every Git command today.**
>
> Understand the workflow first. The commands will become natural through practice.

---

# 🔗 Official References

* Git Documentation: https://git-scm.com/docs
* Git Book: https://git-scm.com/book/en/v2
* GitHub Docs: https://docs.github.com/
* GitHub: https://github.com/

---

# 🏁 Next Module

After Git & GitHub, we move to:

> 🐍 **Python Programming**

Now that we know how to safely create, track, manage, and collaborate on software projects, we are ready to start writing the actual code.
