# Git and GitHub – Hands-on Practical Notes

---

## GitHub Username and Password

| Detail | Information |
|---|---|
| Username | youremail@gmail.com |
| Password | xxxxxxxx |
| Git account name | harathi-mutyam or Harathi-mutyam |

---

# Part 1: Create a GitHub Repository and Work with Git

## Step 1: Install Git

1. Go to 👉 https://git-scm.com/downloads
2. Download and install Git for your Windows laptop.
3. Open Command Prompt or Git Bash and check if Git is installed.

```bash
git --version
```

<text color="success" weight="medium">You should see something like:</text>

```bash
git version 2.45.1
```

---

## Step 2: Configure Git (First-Time Setup)

Run the following commands in Git Bash:

```bash
git config --global user.name "harathi-mutyam"

git config --global user.email "ehmutyam@gmail.com"

git config --global --list
```

This sets your global Git identity (you only do this once per system).

### To Verify

```bash
git config --global user.name

git config --global user.email
```

---

## Step 3: Create a Repository on GitHub

1. Go to https://github.com
2. Log in to your GitHub account.
3. Click **New Repository**.
4. Repository name → `devops-course-first-repo`
5. Check **Add a README file**.
6. Click **Create repository**.
7. Copy the repository URL (green Code button → HTTPS link).

```text
https://github.com/harathi-mutyam/devops-course-first-repo.git
```

---

## Step 4: Clone the Repository to Your Laptop

In Git Bash:

```bash
git clone https://github.com/harathi-mutyam/devops-course-first-repo.git

ls -lart

cd devops-course-first-repo

pwd

ls
```

Now you’re inside your cloned project folder.

---

## Step 5: Edit Files in VS Code

1. Open VS Code.
2. Go to **File → Open Folder**, select your folder `devops-course-first-repo`.
3. Open `README.md`.
4. Add some text, for example:

```markdown
# I am trying to add some content
```

5. Save the file (`Ctrl + S`).

---

## Step 6: Stage, Commit, and Push Changes

Back in Git Bash:

```bash
git status
# Shows modified files in red

git add README.md

git status
# Now README.md should appear in green

git commit -m "feat: first changes happened in the file"

git push
```

<text color="success" weight="medium">Go to your GitHub repo and refresh — you’ll see your updated README file.</text>

---

## Step 7: View Commit History

```bash
git log --oneline
```

This shows a short summary of all commits.

---

## Step 8: Create and Work on a New Branch

1. Go to GitHub → Your repo → Branches tab → Create new branch `custom_branch`.
2. Back in Git Bash:

```bash
git branch -a
# Shows all branches (new one not visible yet)

git fetch
# Updates branch list

git branch -a

git checkout custom_branch

git branch -a
# custom_branch now highlighted in green
```

---

## Step 9: Add a New File in the Branch

```bash
touch custom-file-under-branch.txt

ls

git status

git add custom-file-under-branch.txt

git status

git commit -m "feat: this is my file in the branch"

git push

# Or

git push origin custom_branch
```

Go to GitHub and observe the changes.

---

## Step 10: Create a Pull Request (PR)

1. Go to your GitHub repository. After pushing some changes only u will see the compare and pull request option.
2. You’ll see a message: **Compare & pull request** — click it.
3. Fill in:

   - **Title:** e.g. Added a new file in custom branch
   - **Description:** e.g. This pull request adds a new file to demonstrate branching and commits.

4. Review base branch (`main`) and compare branch (`custom_branch`).
5. Click **Create Pull Request**.
6. Go to Pull Requests tab → your new PR.
7. Add a reviewer (gear icon ⚙️ → type reviewer name).
8. Once reviewed, click **Merge pull request → Confirm merge**.
9. <text color="success" weight="medium">Changes are now merged into the main branch!</text>

---

# Part 2: Create a Local Git Repository and Upload to GitHub

## Step 1: Install Git

If you haven’t yet: (optional)

- Download and install Git from https://git-scm.com/downloads
- During installation, choose **Use Git from Git Bash** (recommended).

---

## Step 2: Create a Local Project Folder

Open Git Bash and run:

```bash
mkdir myproject

cd myproject
```

This makes a folder named `myproject` and opens it.

---

## Step 3: Initialize a Git Repository

Turn that folder into a Git repository:

```bash
git init
```

Now Git will start tracking changes in this folder.

---

## Step 4: Add Files to Your Project

You can create a file using:

```bash
echo "# My First Project" > README.md

touch file1.txt
```

Then check the status:

```bash
git status
```

---

## Step 5: Add and Commit Your Files

Tell Git to track the files:

```bash
git add .

git status
```

Then save (commit) your changes:

```bash
git commit -m "Initial commit"
```

---

## Step 6: Create a New Repository on GitHub

1. Go to https://github.com
2. Click the **+** icon (top-right) → **New repository**.
3. Name it, e.g., `myproject`.
4. Don’t select **Initialize with a README** (you already have one).
5. Click **Create repository**.

---

## Step 7: Connect Local Repo to GitHub

After creating, GitHub will show you a page with a URL like:

```text
https://github.com/your-username/myproject.git
```

Copy it and in Git Bash, run:

```bash
git remote add origin https://github.com/your-username/myproject.git

git branch -M main

git push -u origin main
```

---

## Step 8: Check Your GitHub

Go to your new GitHub repository page — your files should be there now.

---

## Quick Summary

| Step | Command | Description |
|---:|---|---|
| 1 | `git init` | Create a local repo |
| 2 | `git add .` | Stage files |
| 3 | `git commit -m "message"` | Commit changes |
| 4 | `git remote add origin <URL>` | Connect to GitHub |
| 5 | `git push -u origin main` | Upload files |

---

# Part 3: Sample Git Project Practice – Full Walkthrough from RUPA

Let’s create a small project called `git-practice-project`, and use it to apply all your Git commands.

## Step 1: Create Local Repository

Open Git Bash and run:

```bash
mkdir git-practice-project

cd git-practice-project

git init
```

<text color="success" weight="medium">This initializes an empty Git repository in your folder.</text>

---

## Step 2: Configure Git Properties (User Info)

This setup is done only once per computer.

```bash
git config --global user.name "Harathi"

git config --global user.email "Harathi@gmail.com"
```

<text color="success" weight="medium">This tells Git who you are, so your commits have the right name and email.</text>

---

## Step 3: Create Files and Commit Them

```bash
echo "# My Git Practice Project" > README.md

echo "print('Hello, Git')" > file1.py

git status

git add .

git commit -m "initial commit"
```

<text color="success" weight="medium">Files are now tracked and saved in your first commit.</text>

---

## Step 4: Create Repository on GitHub

1. Go to GitHub.
2. Click ➕ → New repository.
3. Name it `git-practice-project`.
4. Don’t check **Initialize with README**.
5. Click **Create repository**.

Copy the URL (e.g.):

```text
https://github.com/harathi-mutyam/git-practice-project.git
```

---

## Step 5: Connect Local Repo to GitHub and Push

```bash
git remote add origin https://github.com/harathi-mutyam/git-practice-project.git

git branch -M main

git push -u origin main
```

<text color="success" weight="medium">Your project is now visible on GitHub.</text>

---

## Step 6: Create and Work with Branches

### Create a New Branch

```bash
git branch feature1
```

### Switch to It

```bash
git checkout feature1
```

### Add a New File in That Branch

```bash
touch feature1.txt

echo "This is content from feature1 branch" > feature1.txt

git add feature1.txt

git commit -m "Added feature1.txt file"
```

### View Branches

```bash
git branch
```

### Switch Back to main

```bash
git checkout main
```

---

## Step 7: Delete a Branch

```bash
git branch -D feature1
```

<text color="success" weight="medium">Deletes the feature1 branch locally.</text>

---

## Step 8: Restore and Remove Files

### Create and Delete File

```bash
touch sample.txt

git add sample.txt

git commit -m "Added sample.txt"

rm sample.txt

ls
```

### Check and Restore

```bash
git restore --staged sample.txt
```

<text color="success" weight="medium">This restores the deleted file (if it was committed earlier).</text>

---

## Step 9: Check History and Logs

```bash
git log --oneline

git reflog

git show <commit-id>
```

```bash
git push --set-upstream origin feature1
```

<text color="success" weight="medium">Use these commands to view commit history, see what changed, or go back to a specific commit.</text>

---

## Step 10: Clone and Fetch

If someone else’s repo is on GitHub, you can copy it to your system:

```bash
git clone https://github.com/someone/example-repo.git
```

To get the latest updates without merging:

```bash
git fetch origin
```

To get and merge the latest code:

```bash
git pull origin main
```

---

## Step 11: Using Git Stash (Temporary Save)

When you have uncommitted changes:

```bash
git stash
```

<text color="success" weight="medium">Saves your work temporarily and gives a clean working state.</text>

### See Stashed Changes

```bash
git stash list
```

### Bring Them Back

```bash
git stash pop
```

### Delete All Stashes

```bash
git stash clear
```

---

## Step 12: Push with Personal Access Token (PAT)

If you’re asked for a password:

1. Go to GitHub → Settings → Developer settings → Personal Access Tokens → Tokens (classic).
2. Click **Generate new token**.
3. Select scopes → Copy token.
4. When Git asks for password, paste the token instead.

### Example

```bash
git push origin main
```

Then enter:

| Field | Value |
|---|---|
| Username | Your GitHub username |
| Password | The token you generated |

---

## Step 13: Forking a Repository

### What is Forking?

- A fork is your own copy of someone else’s repository on GitHub.
- It lets you:
  - Experiment safely.
  - Propose changes via Pull Requests.

### Example Workflow

1. Find a public project → Click **Fork**.
2. It creates a copy under your GitHub account.
3. Clone it:

```bash
git clone https://github.com/yourusername/forked-repo.git
```

4. Make changes → Commit → Push → Create Pull Request to contribute.

---

## Step 14: Complete Command Summary

| Command | Purpose |
|---|---|
| `git init` | Initialize local repo |
| `git config` | Configure user info |
| `git add .` | Stage all files |
| `git commit -m "msg"` | Commit staged files |
| `git remote add origin <url>` | Link to GitHub |
| `git push origin main` | Push to GitHub |
| `git branch` | List branches |
| `git branch <name>` | Create branch |
| `git checkout <name>` | Switch branch |
| `git branch -D <name>` | Delete branch |
| `git pull origin main` | Pull latest code |
| `git fetch origin` | Fetch updates (no merge) |
| `git stash` | Save work temporarily |
| `git stash pop` | Restore stashed work |
| `git reflog` | View command history |
| `git show <commit>` | Show commit details |
| `git clone <url>` | Clone remote repo |
| `git fork (via GitHub)` | Copy someone’s repo |
| `git push --set-upstream origin feature1` | It pushes your local feature1 branch to GitHub |

---

## Summary

In this practice, you learned to:

- Initialize, commit, and push a local repo.
- Configure Git user details.
- Create, switch, and delete branches.
- Restore, remove, and view files.
- Use git fetch, pull, and stash.
- Generate tokens for authentication.
- Fork and contribute to other repositories.

---

# Part 4: Scenario – To-Do App Mini Project

You’ll build a simple project folder called `todo-app`, initialize Git, create a few branches (like `feature/ui` and `feature/api`), and push it to GitHub.

## Step 1: Create a Local Project Folder

```bash
mkdir todo-app

cd todo-app
```

Create a simple file for demonstration:

```bash
echo "# To-Do App" > README.md
```

---

## Step 2: Initialize a Local Git Repository

```bash
git init
```

### Add and Commit the First File

```bash
git add README.md

git commit -m "Initial commit - add README"
```

---

## Step 3: Create a New GitHub Repository

1. Go to GitHub → New Repository.
2. Name it `todo-app`.
3. Do NOT initialize with a README (you already have one locally).
4. Copy the repository URL (e.g. `https://github.com/yourusername/todo-app.git`).

---

## Step 4: Link Local Repo with GitHub Remote

```bash
git remote add origin https://github.com/yourusername/todo-app.git
```

Push your local main branch to GitHub:

```bash
git branch -M main

git push -u origin main
```

<text color="success" weight="medium">Now your main branch is live on GitHub.</text>

---

## Step 5: Create a New Feature Branch

Let’s say you want to add UI files.

```bash
git checkout -b feature/ui
```

### Add a New File

```bash
echo "<h1>My To-Do App</h1>" > index.html
```

### Commit It

```bash
git add index.html

git commit -m "Add basic UI structure"
```

### Push It to GitHub and Set Upstream

```bash
git push --set-upstream origin feature/ui
```

<text color="success" weight="medium">Now GitHub has a new branch feature/ui.</text>

---

## Step 6: Create Another Branch for Backend/API

```bash
git checkout main

git checkout -b feature/api
```

### Add a Simple File

```bash
echo "console.log('API connected');" > app.js
```

### Commit and Push

```bash
git add app.js

git commit -m "Add simple API file"

git push --set-upstream origin feature/api
```

---

## Step 7: Merging Branches

When a feature is ready, merge it into main.

```bash
git checkout main

git merge feature/ui
```

### Push the Updated main Branch

```bash
git push origin main
```

You can also open a Pull Request on GitHub to merge instead of doing it locally — this is more typical for team projects.

---

## Final Structure

Your repository on GitHub will now have:

```text
main
feature/ui
feature/api
```

Each branch has its own commits and changes.

---

# Part 5: Git Theory and Structure

## What Is Git?

Git is a distributed version control system (VCS) used to track changes in source code during software development.

It helps developers:

- Collaborate on code.
- Keep track of changes (history).
- Revert to previous versions if needed.

It was created by Linus Torvalds (the creator of Linux) in 2005.

---

## Why Use Git?

Git allows multiple developers to work on the same project without overwriting each other’s changes.

### Key Benefits

- Tracks every change made to files.
- Allows reverting to older versions.
- Enables collaboration using branches.
- Works offline (local repository).
- Integrates with online platforms like GitHub, GitLab, and Bitbucket.

---

## Git Structure

Git has three main areas:

| Area | Description |
|---|---|
| Working Directory | Your local files and code on disk |
| Staging Area (Index) | Where you prepare files to commit |
| Repository (`.git` folder) | Where Git stores committed history |
