# Git and GitHub – Complete Practical Guide

## Beginner to Intermediate | Git Bash | GitHub | Branching | Pull Requests | Collaboration

---

## 1. What Is Git?

**Git** is a distributed version control system (VCS) used to track changes in source code and project files during software development.

Git helps developers:

- Track changes made to files.
- Maintain a history of project modifications.
- Restore previous versions when necessary.
- Work on separate features using branches.
- Collaborate with other developers.
- Share code through platforms such as GitHub, GitLab, and Bitbucket.

Git was created by **Linus Torvalds**, the creator of Linux, in 2005.

### Why Do We Use Git?

Imagine that three developers are working on the same application:

- Developer 1 works on the frontend.
- Developer 2 works on the backend.
- Developer 3 works on database integration.

Without version control, developers may overwrite each other's work. Git helps manage these changes and supports collaboration.

### Important Benefits

| Benefit | Explanation |
|---|---|
| Version Control | Tracks changes made to project files. |
| History | Maintains a record of commits. |
| Branching | Allows developers to work on separate features. |
| Collaboration | Multiple developers can contribute to one project. |
| Recovery | Helps restore previous versions of files. |
| Distributed | Developers can work with a local repository without an internet connection. |
| Integration | Works with GitHub, GitLab, and Bitbucket. |

---

## 2. Understanding Git Architecture

Git mainly works with three areas.

| Area | Description |
|---|---|
| Working Directory | The local project files where developers create and modify content. |
| Staging Area (Index) | The area where developers prepare changes before committing. |
| Local Repository (`.git`) | Stores committed project history and Git metadata. |

### Git Workflow

```text
        Working Directory
        (Create / Modify Files)
                 |
                 | git add
                 v
          Staging Area
          (Prepare Changes)
                 |
                 | git commit
                 v
         Local Repository
          (Commit History)
                 |
                 | git push
                 v
          Remote Repository
               GitHub
```

### Important Git Commands

| Command | Purpose |
|---|---|
| `git status` | Displays the current working tree status. |
| `git add` | Moves changes into the staging area. |
| `git commit` | Saves staged changes in local Git history. |
| `git push` | Uploads local commits to a remote repository. |
| `git pull` | Downloads and integrates remote changes. |
| `git fetch` | Downloads remote updates without integrating them. |
| `git clone` | Downloads an existing repository. |
| `git branch` | Displays or creates branches. |
| `git checkout` | Switches branches or restores files. |
| `git log` | Displays commit history. |

---

# PART 1: INSTALLATION AND FIRST-TIME CONFIGURATION

## 3. Install Git on Windows

Git can be installed on Windows using the official Git website.

### Installation Steps

1. Open the official website: https://git-scm.com/downloads
2. Download the Windows installer.
3. Run the installer.
4. During installation, select the option to use Git from Git Bash and the command line.
5. Complete the installation.
6. Open **Git Bash**.

### Verify Git Installation

```bash
git --version

# Purpose:
# Displays the installed Git version.
#
# Sample Output:
git version 2.45.1
```

<text color="secondary" size="sm">The version shown above is an example. Your installed version may be different.</text>

## 4. Configure Git for the First Time

Before creating commits, configure your Git username and email address.

Git uses these details to identify the author of each commit.

### Configure Global Username and Email

```bash
git config --global user.name "Your Name"

# Purpose:
# Sets the username used for Git commits.
#
# No output if successful.
```

```bash
git config --global user.email "your-email@example.com"

# Purpose:
# Sets the email address used for Git commits.
#
# No output if successful.
```

### Display All Global Configuration

```bash
git config --global --list

# Purpose:
# Displays all global Git configuration settings.
#
# Sample Output:
user.name=Your Name
user.email=your-email@example.com
```

### Verify Username

```bash
git config --global user.name

# Purpose:
# Displays the configured Git username.
#
# Sample Output:
Your Name
```

### Verify Email

```bash
git config --global user.email

# Purpose:
# Displays the configured Git email address.
#
# Sample Output:
your-email@example.com
```

### Important Configuration Options

| Option | Description |
|---|---|
| `--global` | Applies configuration to the current operating-system user. |
| `--local` | Applies configuration only to the current repository. |
| `--system` | Applies configuration system-wide. |

<text color="secondary" size="sm">Configure your own Git identity. The Git commit identity does not automatically authenticate you to GitHub.</text>

---

# PART 2: CREATE A REPOSITORY ON GITHUB

## 5. Create a New Repository on GitHub

GitHub is a cloud-based platform for hosting Git repositories and collaborating on software projects.

### Steps

1. Open https://github.com
2. Sign in to your GitHub account.
3. Click the **+** icon in the top-right corner.
4. Select **New repository**.
5. Enter the repository name:

   `devops-course-first-repo`

6. Select Public or Private.
7. Select **Add a README file**.
8. Click **Create repository**.
9. Click the green **Code** button.
10. Copy the HTTPS repository URL.

Example repository URL:

```text
https://github.com/harathi-mutyam/devops-course-first-repo.git
```

### Important GitHub Terms

| Term | Explanation |
|---|---|
| Repository | A location where project files and Git history are stored. |
| Public Repository | A repository that anyone can view. |
| Private Repository | A repository accessible only to authorized users. |
| README.md | A Markdown file used to describe a project. |
| Remote Repository | A repository hosted on a platform such as GitHub. |

---

## 6. Clone a GitHub Repository to Your Laptop

**Cloning** means downloading an existing remote repository to your local computer.

### Clone the Repository

```bash
git clone https://github.com/harathi-mutyam/devops-course-first-repo.git

# Purpose:
# Downloads the GitHub repository to the current local directory.
#
# Sample Output:
Cloning into 'devops-course-first-repo'...
remote: Enumerating objects: 3, done.
Receiving objects: 100% (3/3), done.
```

### List Files and Directories

```bash
ls -lart

# Purpose:
# Displays files and directories in long format,
# including hidden entries, sorted by modification time.
#
# Sample Output:
drwxr-xr-x  devops-course-first-repo
```

### Enter the Cloned Repository

```bash
cd devops-course-first-repo

# Purpose:
# Changes the current directory to the cloned repository.
#
# No output if successful.
```

### Display the Current Working Directory

```bash
pwd

# Purpose:
# Displays the full path of the current directory.
#
# Sample Output:
/c/Users/Student/devops-course-first-repo
```

### List Repository Contents

```bash
ls

# Purpose:
# Displays files and directories in the repository.
#
# Sample Output:
README.md
```

**You are now inside your cloned Git repository.**

---

# PART 3: MODIFY FILES AND PUSH CHANGES

## 7. Edit README.md Using Visual Studio Code

### Steps

1. Open Visual Studio Code.
2. Select **File → Open Folder**.
3. Select the `devops-course-first-repo` directory.
4. Open `README.md`.
5. Add the following content:

```markdown
# I am trying to add some content

This is my first GitHub repository.

I am learning Git and GitHub.
```

6. Save the file using `Ctrl + S`.

## 8. Check the Git Status

```bash
git status

# Purpose:
# Displays the current status of the working directory.
# It identifies modified, untracked, and staged files.
#
# Sample Output:
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  modified: README.md
```

**Explanation:**

- Red file names generally indicate changes that are not staged in the standard Git Bash color configuration.
- The file has been modified, but it has not yet been added to the staging area.

## 9. Add Files to the Staging Area

```bash
git add README.md

# Purpose:
# Adds README.md to the staging area.
#
# No output if successful.
```

### Verify the Staging Area

```bash
git status

# Purpose:
# Checks whether the file has been staged.
#
# Sample Output:
On branch main

Changes to be committed:
  modified: README.md
```

**Explanation:**

The file is now staged and ready to be committed.

## 10. Commit the Changes

```bash
git commit -m "feat: first changes happened in the file"

# Purpose:
# Creates a commit containing the staged changes.
# The -m option provides a commit message.
#
# Sample Output:
[main 1a2b3c4] feat: first changes happened in the file
 1 file changed, 3 insertions(+)
```

### What Is a Commit?

A commit is a saved snapshot of staged changes in the local Git repository.

A good commit message explains what was changed.

Examples:

```bash
git commit -m "Initial commit"

git commit -m "Add student registration feature"

git commit -m "Fix login validation"
```

## 11. Push Changes to GitHub

```bash
git push

# Purpose:
# Uploads local commits to the configured remote branch.
#
# Sample Output:
Enumerating objects: 5, done.
Writing objects: 100% (3/3), done.
To https://github.com/harathi-mutyam/devops-course-first-repo.git
   123abcd..1a2b3c4  main -> main
```

If the local branch does not have an upstream branch configured, use:

```bash
git push -u origin main

# Purpose:
# Pushes the main branch to the remote named origin
# and configures upstream tracking.
#
# No output if successful.
```

### Verify on GitHub

1. Open your GitHub repository.
2. Refresh the browser.
3. Open `README.md`.
4. Verify that your latest changes are visible.

---

# PART 4: VIEW COMMIT HISTORY

## 12. Display Commit History

```bash
git log --oneline

# Purpose:
# Displays a short summary of the commit history.
#
# Sample Output:
1a2b3c4 (HEAD -> main, origin/main) feat: first changes happened in the file
8d7e6f5 Initial commit
```

### Display Complete Commit Information

```bash
git log

# Purpose:
# Displays detailed commit history, including:
# - Commit ID
# - Author
# - Date
# - Commit message
#
# Sample Output:
commit 1a2b3c4
Author: Your Name <your-email@example.com>
Date:   Tue Dec 29 10:00:00 2026 +0100

    feat: first changes happened in the file
```

### Important Terms

| Term | Description |
|---|---|
| Commit ID | Unique identifier for a commit. |
| HEAD | Points to the currently checked-out commit. |
| Author | Person identified as the commit author. |
| Commit Message | Description of the changes. |
| History | Sequence of commits in the repository. |

---

# PART 5: BRANCHING IN GIT

## 13. What Is a Git Branch?

A branch is an independent line of development within a Git repository.

Developers use branches to work on new features or fixes without directly changing the main development branch.

### Example

```text
                  main
                   |
             Initial Commit
                   |
              Second Commit
                   |
          -------------------
          |                 |
       main             feature1
          |                 |
     Main Work          New Feature
```

### Common Branch Names

| Branch | Purpose |
|---|---|
| `main` | Main development or production branch. |
| `develop` | Integration branch for development work. |
| `feature/login` | New login feature. |
| `feature/payment` | New payment functionality. |
| `bugfix/login-error` | Fixes a login-related issue. |

## 14. Create a Branch on GitHub

### Steps

1. Open your GitHub repository.
2. Select the branch selector.
3. Enter the new branch name:

   `custom_branch`

4. Create the branch from `main`.

The branch is now available on GitHub, but your local Git repository may not know about it yet.

## 15. List Local and Remote Branches

```bash
git branch -a

# Purpose:
# Displays local branches and remote-tracking branches.
#
# Sample Output:
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/main
```

**Explanation:**

The new branch may not appear immediately because the local repository has not fetched the latest remote branch information.

## 16. Fetch Remote Branch Information

```bash
git fetch

# Purpose:
# Downloads remote repository updates and branch information.
# It does not automatically merge those changes into your current branch.
#
# Sample Output:
From https://github.com/harathi-mutyam/devops-course-first-repo
 * [new branch]      custom_branch -> origin/custom_branch
```

### Verify Branches Again

```bash
git branch -a

# Purpose:
# Displays the available local and remote-tracking branches.
#
# Sample Output:
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/main
  remotes/origin/custom_branch
```

## 17. Switch to the Remote Branch

A reliable way to create a local branch that tracks the remote branch is:

```bash
git switch --track origin/custom_branch

# Purpose:
# Creates a local custom_branch and connects it
# to the remote-tracking branch origin/custom_branch.
#
# Sample Output:
branch 'custom_branch' set up to track 'origin/custom_branch'.
Switched to a new branch 'custom_branch'
```

Alternatively, if the branch already exists locally:

```bash
git checkout custom_branch

# Purpose:
# Switches to the existing local custom_branch.
#
# Sample Output:
Switched to branch 'custom_branch'
```

### Verify the Current Branch

```bash
git branch

# Purpose:
# Displays local branches.
# The asterisk (*) identifies the current branch.
#
# Sample Output:
* custom_branch
  main
```

---

## 18. Create a New File in the Branch

```bash
touch custom-file-under-branch.txt

# Purpose:
# Creates an empty file in the current directory.
#
# No output if successful.
```

### List Files

```bash
ls

# Purpose:
# Displays the files in the current directory.
#
# Sample Output:
README.md
custom-file-under-branch.txt
```

### Check Git Status

```bash
git status

# Purpose:
# Displays the untracked file.
#
# Sample Output:
On branch custom_branch

Untracked files:
  custom-file-under-branch.txt
```

### Stage the New File

```bash
git add custom-file-under-branch.txt

# Purpose:
# Adds the new file to the staging area.
#
# No output if successful.
```

### Verify Staging

```bash
git status

# Purpose:
# Checks whether the new file is staged.
#
# Sample Output:
Changes to be committed:
  new file: custom-file-under-branch.txt
```

### Commit the File

```bash
git commit -m "feat: this is my file in the branch"

# Purpose:
# Saves the staged file in the current branch.
#
# Sample Output:
[custom_branch 2b3c4d5] feat: this is my file in the branch
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 custom-file-under-branch.txt
```

### Push the Branch

```bash
git push origin custom_branch

# Purpose:
# Pushes the custom_branch to the remote repository.
#
# No output if successful.
```

For the first push, configure upstream tracking:

```bash
git push -u origin custom_branch

# Purpose:
# Pushes the branch and sets origin/custom_branch
# as its upstream tracking branch.
#
# No output if successful.
```

After pushing, open GitHub and select `custom_branch` to view the new file.

---

# PART 6: PULL REQUESTS

## 19. What Is a Pull Request?

A **Pull Request (PR)** is a request to merge changes from one branch into another branch.

For example:

```text
main
 |
 |---------------------------
                             |
                       custom_branch
                             |
                      New File Added
                             |
                       Push to GitHub
                             |
                       Pull Request
                             |
                        Code Review
                             |
                           Merge
                             |
                            main
```

### Why Do We Use Pull Requests?

- Review code before merging.
- Allow team members to discuss changes.
- Identify problems before integration.
- Maintain code quality.
- Keep a record of the review and merge process.

## 20. Create a Pull Request on GitHub

### Steps

1. Push your branch to GitHub.
2. Open the repository on GitHub.
3. Select **Compare & pull request**, if shown.
4. If the option is not visible, open the **Pull Requests** tab and click **New pull request**.
5. Select the branches:

| Field | Branch |
|---|---|
| Base | `main` |
| Compare | `custom_branch` |

6. Enter a title:

   `Added a new file in custom branch`

7. Enter a description:

   `This pull request adds a new file to demonstrate branching and commits.`

8. Click **Create Pull Request**.
9. Open the Pull Request.
10. Add a reviewer if required by the repository's settings.
11. Review the changes.
12. Resolve any requested changes.
13. Click **Merge pull request** when approved.
14. Confirm the merge.

### Result

The changes from `custom_branch` are now merged into `main`.

**Important:** Creating a Pull Request does not automatically merge the code. The merge happens only after an authorized user completes the merge operation.

---

# PART 7: CREATE A LOCAL GIT REPOSITORY AND UPLOAD IT TO GITHUB

## 21. Create a Local Project Folder

In Git Bash:

```bash
mkdir myproject

# Purpose:
# Creates a new directory named myproject.
#
# No output if successful.
```

```bash
cd myproject

# Purpose:
# Enters the myproject directory.
#
# No output if successful.
```

## 22. Initialize a Git Repository

```bash
git init

# Purpose:
# Initializes a new local Git repository.
# Creates the hidden .git directory.
#
# Sample Output:
Initialized empty Git repository in /c/Users/Student/myproject/.git/
```

### What Does `git init` Do?

It converts the current directory into a Git repository.

Git can now track changes in the directory.

## 23. Create Project Files

### Create README.md

```bash
echo "# My First Project" > README.md

# Purpose:
# Creates README.md and writes the heading into it.
# The > operator creates or overwrites the file.
#
# No output if successful.
```

### Create Another File

```bash
touch file1.txt

# Purpose:
# Creates an empty file named file1.txt.
#
# No output if successful.
```

### Check Repository Status

```bash
git status

# Purpose:
# Displays the newly created untracked files.
#
# Sample Output:
On branch main

No commits yet

Untracked files:
  README.md
  file1.txt
```

## 24. Stage All Files

```bash
git add .

# Purpose:
# Stages all new and modified files in the current directory
# and its subdirectories.
#
# No output if successful.
```

### Verify the Staging Area

```bash
git status

# Purpose:
# Displays files that are staged for commit.
#
# Sample Output:
Changes to be committed:
  new file: README.md
  new file: file1.txt
```

## 25. Commit the Files

```bash
git commit -m "Initial commit"

# Purpose:
# Creates the first commit in the local repository.
#
# Sample Output:
[main (root-commit) 4a5b6c7] Initial commit
 2 files changed, 1 insertion(+)
 create mode 100644 README.md
 create mode 100644 file1.txt
```

## 26. Create a New GitHub Repository

1. Open GitHub.
2. Click **+ → New repository**.
3. Enter the repository name:

   `myproject`

4. Choose Public or Private.
5. Do not initialize with a README because one already exists locally.
6. Click **Create repository**.
7. Copy the HTTPS repository URL.

Example:

```text
https://github.com/your-username/myproject.git
```

## 27. Connect the Local Repository to GitHub

### Add a Remote Repository

```bash
git remote add origin https://github.com/your-username/myproject.git

# Purpose:
# Adds the GitHub repository as a remote named origin.
#
# No output if successful.
```

### Rename the Current Branch to main

```bash
git branch -M main

# Purpose:
# Renames the current branch to main.
# The -M option forces the rename if necessary.
#
# No output if successful.
```

### Push the Local Repository

```bash
git push -u origin main

# Purpose:
# Uploads the local main branch to GitHub.
# Sets upstream tracking for future pushes.
#
# Sample Output:
Enumerating objects: 4, done.
Writing objects: 100% (4/4), done.
To https://github.com/your-username/myproject.git
 * [new branch]      main -> main
```

### Verify the Remote

```bash
git remote -v

# Purpose:
# Displays configured remote repository URLs.
#
# Sample Output:
origin  https://github.com/your-username/myproject.git (fetch)
origin  https://github.com/your-username/myproject.git (push)
```

### Verify on GitHub

Open the GitHub repository and confirm that `README.md` and `file1.txt` are visible.

---

# PART 8: COMPLETE GIT PROJECT PRACTICE

## 28. Create a Git Practice Project

In this exercise, create a project named `git-practice-project`.

### Create the Directory

```bash
mkdir git-practice-project

# Purpose:
# Creates the project directory.
#
# No output if successful.
```

```bash
cd git-practice-project

# Purpose:
# Enters the project directory.
#
# No output if successful.
```

### Initialize Git

```bash
git init

# Purpose:
# Initializes the local Git repository.
#
# Sample Output:
Initialized empty Git repository in .../git-practice-project/.git/
```

## 29. Configure Git Properties

```bash
git config --global user.name "Harathi"

# Purpose:
# Sets the global Git commit username.
#
# No output if successful.
```

```bash
git config --global user.email "your-email@example.com"

# Purpose:
# Sets the global Git commit email.
#
# No output if successful.
```

<text color="secondary" size="sm">If you have already configured your global Git identity, you do not need to repeat these commands for every repository.</text>

## 30. Create Project Files

### Create README.md

```bash
echo "# My Git Practice Project" > README.md

# Purpose:
# Creates README.md with a project heading.
#
# No output if successful.
```

### Create a Python File

```bash
echo "print('Hello, Git')" > file1.py

# Purpose:
# Creates file1.py and writes a Python print statement.
#
# No output if successful.
```

### Check Git Status

```bash
git status

# Purpose:
# Displays the untracked files.
#
# Sample Output:
Untracked files:
  README.md
  file1.py
```

## 31. Add and Commit the Files

```bash
git add .

# Purpose:
# Stages all new and modified files.
#
# No output if successful.
```

```bash
git commit -m "initial commit"

# Purpose:
# Creates a commit containing the staged files.
#
# Sample Output:
[main (root-commit) 5a6b7c8] initial commit
 2 files changed, 2 insertions(+)
 create mode 100644 README.md
 create mode 100644 file1.py
```

## 32. Create the GitHub Repository

1. Open GitHub.
2. Click **+ → New repository**.
3. Enter the name `git-practice-project`.
4. Do not initialize with a README.
5. Click **Create repository**.
6. Copy the HTTPS URL.

Example:

```text
https://github.com/harathi-mutyam/git-practice-project.git
```

## 33. Connect and Push the Local Repository

```bash
git remote add origin https://github.com/harathi-mutyam/git-practice-project.git

# Purpose:
# Connects the local repository to GitHub using the remote name origin.
#
# No output if successful.
```

```bash
git branch -M main

# Purpose:
# Ensures that the current branch is named main.
#
# No output if successful.
```

```bash
git push -u origin main

# Purpose:
# Pushes the main branch to GitHub and configures upstream tracking.
#
# No output if successful.
```

---

# PART 9: BRANCH CREATION AND MANAGEMENT

## 34. Create a New Branch

```bash
git branch feature1

# Purpose:
# Creates a new local branch named feature1.
# It does not switch to that branch.
#
# No output if successful.
```

### Switch to the New Branch

```bash
git checkout feature1

# Purpose:
# Switches the current working branch to feature1.
#
# Sample Output:
Switched to branch 'feature1'
```

You can also create and switch in one command:

```bash
git checkout -b feature1

# Purpose:
# Creates feature1 and immediately switches to it.
#
# Sample Output:
Switched to a new branch 'feature1'
```

## 35. Create a File in feature1

```bash
touch feature1.txt

# Purpose:
# Creates an empty file in the current branch's working directory.
#
# No output if successful.
```

### Add Content

```bash
echo "This is content from feature1 branch" > feature1.txt

# Purpose:
# Writes text into feature1.txt.
#
# No output if successful.
```

### Stage the File

```bash
git add feature1.txt

# Purpose:
# Stages the new file.
#
# No output if successful.
```

### Commit the File

```bash
git commit -m "Added feature1.txt file"

# Purpose:
# Creates a commit in feature1.
#
# Sample Output:
[feature1 7c8d9e0] Added feature1.txt file
 1 file changed, 1 insertion(+)
 create mode 100644 feature1.txt
```

## 36. List Branches

```bash
git branch

# Purpose:
# Displays all local branches.
#
# Sample Output:
* feature1
  main
```

## 37. Switch Back to main

```bash
git checkout main

# Purpose:
# Switches the working branch back to main.
#
# Sample Output:
Switched to branch 'main'
```

**Important:** The file `feature1.txt` was created and committed in `feature1`. It will not normally appear in `main` until the branch is merged or the file is independently added to `main`.

## 38. Delete a Local Branch

```bash
git branch -D feature1

# Purpose:
# Force-deletes the local feature1 branch.
# The -D option can delete an unmerged branch.
#
# Sample Output:
Deleted branch feature1 (was 7c8d9e0).
```

**Important:** `-D` can discard an unmerged branch reference. Prefer `git branch -d feature1` when the branch has already been merged.

If you delete `feature1` locally, you must recreate or fetch the branch before attempting to push it again.

---

# PART 10: RESTORE AND REMOVE FILES

## 39. Create and Commit a Sample File

```bash
touch sample.txt

# Purpose:
# Creates an empty sample.txt file.
#
# No output if successful.
```

```bash
git add sample.txt

# Purpose:
# Stages sample.txt.
#
# No output if successful.
```

```bash
git commit -m "Added sample.txt"

# Purpose:
# Saves sample.txt in the local repository history.
#
# Sample Output:
[main 8a9b0c1] Added sample.txt
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 sample.txt
```

## 40. Delete the File from the Working Directory

```bash
rm sample.txt

# Purpose:
# Removes sample.txt from the working directory.
# The previous commit still contains the file.
#
# No output if successful.
```

### Verify the Directory

```bash
ls

# Purpose:
# Displays the remaining files.
#
# Sample Output:
README.md
file1.py
```

## 41. Restore a Deleted File

```bash
git restore sample.txt

# Purpose:
# Restores sample.txt from the current index or commit
# into the working directory.
#
# No output if successful.
```

### Understand `git restore` Options

| Command | Purpose |
|---|---|
| `git restore filename` | Restores a working-tree file from the index. |
| `git restore --staged filename` | Removes a file's staged changes by restoring the index from HEAD. |
| `git restore --source=HEAD filename` | Restores the file from the latest commit. |

**Important correction:** If a file was committed, then deleted using `rm`, `git restore --staged sample.txt` alone does not restore the deleted working-tree file. Use `git restore sample.txt` to restore it.

### Restore a Staged Deletion

If you staged a deletion using `git add` or `git rm`, you can restore the index first:

```bash
git restore --staged sample.txt

# Purpose:
# Unstages the deletion and restores the index entry.
#
# No output if successful.
```

Then restore the working-tree file:

```bash
git restore sample.txt

# Purpose:
# Restores the file in the working directory.
#
# No output if successful.
```

---

# PART 11: GIT HISTORY AND COMMIT DETAILS

## 42. Display Short Commit History

```bash
git log --oneline

# Purpose:
# Displays a compact list of commits.
#
# Sample Output:
8a9b0c1 Added sample.txt
5a6b7c8 initial commit
```

## 43. Display Reference History

```bash
git reflog

# Purpose:
# Displays recent movements of HEAD and local reference updates.
# Useful for finding previous branch positions and commits.
#
# Sample Output:
8a9b0c1 HEAD@{0}: commit: Added sample.txt
5a6b7c8 HEAD@{1}: commit (initial): initial commit
```

## 44. Display a Specific Commit

```bash
git show <commit-id>

# Purpose:
# Displays details of a specific commit, including its metadata
# and the changes introduced by it.
#
# Example:
git show 8a9b0c1
```

<text color="secondary" size="sm">Replace `<commit-id>` with the actual commit hash. Do not type the angle-bracket placeholder literally.</text>

## 45. Push a Feature Branch

If `feature1` exists locally and has commits to upload:

```bash
git push --set-upstream origin feature1

# Purpose:
# Pushes feature1 to GitHub and configures upstream tracking.
#
# No output if successful.
```

If you previously deleted the local branch, recreate or retrieve it first. For example, if it exists remotely:

```bash
git fetch origin

# Purpose:
# Downloads the latest remote branch information.
#
# No output if successful.
```

```bash
git switch --track origin/feature1

# Purpose:
# Creates a local feature1 branch that tracks origin/feature1.
#
# No output if successful.
```

---

# PART 12: CLONE, FETCH AND PULL

## 46. Clone Another Developer's Repository

```bash
git clone https://github.com/someone/example-repo.git

# Purpose:
# Downloads another developer's repository to your computer.
#
# Sample Output:
Cloning into 'example-repo'...
```

## 47. Fetch Latest Remote Changes

```bash
git fetch origin

# Purpose:
# Downloads updates from the remote named origin.
# It updates remote-tracking branches without merging them.
#
# No output if successful.
```

## 48. Pull Latest Changes

```bash
git pull origin main

# Purpose:
# Fetches and integrates the latest changes from origin/main
# into the current branch.
#
# Sample Output:
From https://github.com/someone/example-repo
 * branch            main       -> FETCH_HEAD
Updating 123abcd..456efgh
Fast-forward
 README.md | 2 ++
```

### Difference Between Fetch and Pull

| Command | What It Does | Automatically Integrates Changes? |
|---|---|---|
| `git fetch origin` | Downloads remote updates. | No |
| `git pull origin main` | Fetches and integrates main into the current branch. | Yes |

---

# PART 13: GIT STASH

## 49. What Is Git Stash?

`git stash` temporarily saves eligible uncommitted changes so that you can work on another task without creating a commit.

### Example Scenario

You are working on a new feature, but your team asks you to fix a production bug immediately.

Instead of committing incomplete work, you can stash it, switch branches, fix the bug, and return to your original work.

## 50. Save Changes Temporarily

```bash
git stash

# Purpose:
# Saves eligible tracked working-tree and staged changes
# temporarily and restores a clean working state.
#
# Sample Output:
Saved working directory and index state WIP on main: 8a9b0c1 Added sample.txt
```

For new untracked files, use:

```bash
git stash -u

# Purpose:
# Includes untracked files in the stash.
#
# No output if successful.
```

## 51. View Stashed Changes

```bash
git stash list

# Purpose:
# Displays all saved stashes.
#
# Sample Output:
stash@{0}: WIP on main: 8a9b0c1 Added sample.txt
stash@{1}: WIP on feature1: 7c8d9e0 Added feature1.txt
```

## 52. Restore and Remove the Latest Stash

```bash
git stash pop

# Purpose:
# Applies the latest stash and removes it from the stash list.
#
# Sample Output:
On branch main
Changes not staged for commit:
  modified: README.md
Dropped refs/stash@{0}
```

### Difference Between `git stash pop` and `git stash apply`

| Command | Purpose |
|---|---|
| `git stash pop` | Applies the stash and removes it if successfully applied. |
| `git stash apply` | Applies the stash but keeps it in the stash list. |
| `git stash list` | Displays available stashes. |
| `git stash clear` | Removes all stash entries. |

## 53. Delete All Stashes

```bash
git stash clear

# Purpose:
# Removes all saved stash entries.
# This operation is destructive.
#
# No output if successful.
```

---

# PART 14: GITHUB AUTHENTICATION USING A PERSONAL ACCESS TOKEN

## 54. What Is a Personal Access Token (PAT)?

A Personal Access Token is a credential used to authenticate certain GitHub operations over HTTPS.

GitHub no longer accepts ordinary account passwords for Git operations over HTTPS.

When Git prompts for credentials:

- Username: your GitHub username.
- Password: the Personal Access Token (PAT), not your normal GitHub account password.

### Create a Personal Access Token

1. Sign in to GitHub.
2. Open **Settings**.
3. Select **Developer settings**.
4. Open **Personal access tokens**.
5. Choose the appropriate token type.
6. Generate a token with only the permissions needed for your task.
7. Copy the token and store it securely.

For a classic token, repository access may require the `repo` scope when working with private repositories. Fine-grained tokens use repository selection and more specific permissions.

### Push Changes

```bash
git push origin main

# Purpose:
# Pushes the local main branch to the remote repository.
#
# When Git prompts for credentials:
# Username: Your GitHub username
# Password: Paste your Personal Access Token
```

**Security precautions:**

- Never put a real password or PAT in `README.md`.
- Never commit tokens to Git repositories.
- Do not share tokens in screenshots, messages, or source code.
- Use the minimum required token permissions.
- Revoke a token immediately if it is exposed.

---

# PART 15: FORKING A REPOSITORY

## 55. What Is Forking?

A **fork** is a copy of another user's repository under your own GitHub account.

Forking allows developers to experiment with a project without directly changing the original repository.

### Why Do We Use Forking?

- Contribute to open-source projects.
- Create an independent copy of an existing project.
- Experiment safely.
- Propose changes through Pull Requests.

### Example Workflow

```text
Original Repository
        |
        | Fork
        v
Your GitHub Account
        |
        | Clone
        v
Local Computer
        |
        | Modify Files
        v
Commit Changes
        |
        | Push
        v
Your Fork on GitHub
        |
        | Pull Request
        v
Original Repository
```

## 56. Fork a Repository on GitHub

1. Find a public GitHub repository.
2. Click **Fork**.
3. Select your GitHub account as the destination.
4. GitHub creates a copy under your account.

## 57. Clone Your Fork

```bash
git clone https://github.com/yourusername/forked-repo.git

# Purpose:
# Downloads your forked repository to your local computer.
#
# Sample Output:
Cloning into 'forked-repo'...
```

### Enter the Repository

```bash
cd forked-repo

# Purpose:
# Enters the cloned forked repository.
#
# No output if successful.
```

### Contribute Changes

```bash
git status

# Purpose:
# Checks the current repository status.
#
# Sample Output:
On branch main
nothing to commit, working tree clean
```

After making changes, stage, commit, and push:

```bash
git add .

# Purpose:
# Stages the changes.
#
# No output if successful.
```

```bash
git commit -m "Add my contribution"

# Purpose:
# Saves the staged changes in a local commit.
#
# No output if successful.
```

```bash
git push origin main

# Purpose:
# Uploads the changes to your fork.
#
# No output if successful.
```

Finally, open a Pull Request from your fork to the original repository.

---

# PART 16: TO-DO APP – MINI PROJECT

## 58. Project Scenario

**Scenario:** Build a simple project called `todo-app`.

In this exercise, you will:

- Create a local project.
- Initialize Git.
- Push the project to GitHub.
- Create feature branches.
- Add frontend and backend example files.
- Push feature branches.
- Merge a feature branch into main.

### Project Structure

```text
todo-app/
│
├── README.md
├── index.html
└── app.js
```

## 59. Create the Local Project Folder

```bash
mkdir todo-app

# Purpose:
# Creates a directory named todo-app.
#
# No output if successful.
```

```bash
cd todo-app

# Purpose:
# Enters the todo-app directory.
#
# No output if successful.
```

### Create README.md

```bash
echo "# To-Do App" > README.md

# Purpose:
# Creates README.md with the project heading.
#
# No output if successful.
```

## 60. Initialize the Local Git Repository

```bash
git init

# Purpose:
# Initializes the Git repository.
#
# Sample Output:
Initialized empty Git repository in .../todo-app/.git/
```

### Stage the README

```bash
git add README.md

# Purpose:
# Adds README.md to the staging area.
#
# No output if successful.
```

### Commit the Initial File

```bash
git commit -m "Initial commit - add README"

# Purpose:
# Creates the initial project commit.
#
# Sample Output:
[main (root-commit) 1a2b3c4] Initial commit - add README
 1 file changed, 1 insertion(+)
 create mode 100644 README.md
```

## 61. Create the GitHub Repository

1. Open GitHub.
2. Select **New Repository**.
3. Enter the name `todo-app`.
4. Do not initialize it with another README.
5. Click **Create repository**.
6. Copy the HTTPS URL.

Example:

```text
https://github.com/yourusername/todo-app.git
```

## 62. Connect the Local Repository to GitHub

```bash
git remote add origin https://github.com/yourusername/todo-app.git

# Purpose:
# Adds the GitHub repository as the remote named origin.
#
# No output if successful.
```

```bash
git branch -M main

# Purpose:
# Renames the current branch to main.
#
# No output if successful.
```

```bash
git push -u origin main

# Purpose:
# Pushes the local main branch to GitHub.
#
# No output if successful.
```

## 63. Create a Feature Branch for the UI

```bash
git checkout -b feature/ui

# Purpose:
# Creates feature/ui and switches to it.
#
# Sample Output:
Switched to a new branch 'feature/ui'
```

### Create an HTML File

```bash
echo "<h1>My To-Do App</h1>" > index.html

# Purpose:
# Creates index.html with a heading.
#
# No output if successful.
```

### Stage the File

```bash
git add index.html

# Purpose:
# Adds index.html to the staging area.
#
# No output if successful.
```

### Commit the UI File

```bash
git commit -m "Add basic UI structure"

# Purpose:
# Commits the UI file in feature/ui.
#
# Sample Output:
[feature/ui 2b3c4d5] Add basic UI structure
 1 file changed, 1 insertion(+)
 create mode 100644 index.html
```

### Push the Feature Branch

```bash
git push --set-upstream origin feature/ui

# Purpose:
# Uploads feature/ui to GitHub and sets its upstream.
#
# No output if successful.
```

## 64. Create a Feature Branch for the API

First, switch back to main:

```bash
git checkout main

# Purpose:
# Switches back to the main branch.
#
# Sample Output:
Switched to branch 'main'
```

Create the API branch:

```bash
git checkout -b feature/api

# Purpose:
# Creates and switches to feature/api.
#
# Sample Output:
Switched to a new branch 'feature/api'
```

### Create a JavaScript File

```bash
echo "console.log('API connected');" > app.js

# Purpose:
# Creates app.js with a sample JavaScript statement.
#
# No output if successful.
```

### Stage the File

```bash
git add app.js

# Purpose:
# Adds app.js to the staging area.
#
# No output if successful.
```

### Commit the API File

```bash
git commit -m "Add simple API file"

# Purpose:
# Creates a commit in feature/api.
#
# Sample Output:
[feature/api 3c4d5e6] Add simple API file
 1 file changed, 1 insertion(+)
 create mode 100644 app.js
```

### Push the API Branch

```bash
git push --set-upstream origin feature/api

# Purpose:
# Pushes feature/api to GitHub and sets its upstream.
#
# No output if successful.
```

## 65. Merge the UI Branch into main

Switch to main:

```bash
git checkout main

# Purpose:
# Switches to the main branch.
#
# No output if successful.
```

Merge the UI branch:

```bash
git merge feature/ui

# Purpose:
# Merges the changes from feature/ui into the current main branch.
#
# Sample Output:
Updating 1a2b3c4..2b3c4d5
Fast-forward
 index.html | 1 +
```

Push the updated main branch:

```bash
git push origin main

# Purpose:
# Uploads the updated main branch to GitHub.
#
# No output if successful.
```

**Team development recommendation:** In collaborative projects, it is common to create a Pull Request, review the code, and merge through GitHub rather than merging feature branches directly on a developer's local machine.

## 66. Final Project Branch Structure

After the exercise, GitHub should contain these branches:

```text
todo-app/
│
├── main
│   ├── README.md
│   └── index.html       # After feature/ui is merged
│
├── feature/ui
│   ├── README.md
│   └── index.html
│
└── feature/api
    ├── README.md
    └── app.js
```

**Note:** `app.js` remains in `feature/api` until that branch is merged into `main`.

---

# PART 17: COMPLETE GIT COMMAND REFERENCE

## 67. Git Command Summary

| No. | Command | Purpose |
|---:|---|---|
| 1 | `git --version` | Displays the Git version. |
| 2 | `git config --global user.name "Name"` | Configures the Git username. |
| 3 | `git config --global user.email "email"` | Configures the Git email. |
| 4 | `git config --global --list` | Displays global Git settings. |
| 5 | `git init` | Initializes a local repository. |
| 6 | `git clone <url>` | Clones a remote repository. |
| 7 | `git status` | Displays repository status. |
| 8 | `git add filename` | Stages a specific file. |
| 9 | `git add .` | Stages changes under the current directory. |
| 10 | `git commit -m "message"` | Creates a commit. |
| 11 | `git log` | Displays detailed commit history. |
| 12 | `git log --oneline` | Displays compact commit history. |
| 13 | `git reflog` | Displays local reference history. |
| 14 | `git show <commit>` | Displays a commit and its changes. |
| 15 | `git remote -v` | Displays remote URLs. |
| 16 | `git remote add origin <url>` | Adds a remote repository. |
| 17 | `git push origin main` | Pushes main to GitHub. |
| 18 | `git push -u origin main` | Pushes main and sets upstream tracking. |
| 19 | `git fetch origin` | Downloads remote updates. |
| 20 | `git pull origin main` | Fetches and integrates main. |
| 21 | `git branch` | Lists local branches. |
| 22 | `git branch -a` | Lists local and remote-tracking branches. |
| 23 | `git branch <name>` | Creates a branch. |
| 24 | `git checkout <name>` | Switches to a branch. |
| 25 | `git checkout -b <name>` | Creates and switches to a branch. |
| 26 | `git switch <name>` | Switches to an existing branch. |
| 27 | `git switch -c <name>` | Creates and switches to a branch. |
| 28 | `git branch -d <name>` | Deletes a merged local branch. |
| 29 | `git branch -D <name>` | Force-deletes a local branch. |
| 30 | `git merge <name>` | Merges another branch into the current branch. |
| 31 | `git restore <file>` | Restores a working-tree file. |
| 32 | `git restore --staged <file>` | Unstages a file. |
| 33 | `git stash` | Temporarily saves eligible changes. |
| 34 | `git stash -u` | Stashes changes including untracked files. |
| 35 | `git stash list` | Lists saved stashes. |
| 36 | `git stash pop` | Applies and removes the latest stash. |
| 37 | `git stash apply` | Applies a stash but keeps it. |
| 38 | `git stash clear` | Removes all stash entries. |

## 68. Important Git Terms

| Term | Meaning |
|---|---|
| Git | Distributed version control system. |
| GitHub | Cloud platform for hosting Git repositories. |
| Repository | Project files and their version history. |
| Local Repository | Git repository stored on your computer. |
| Remote Repository | Git repository hosted on a remote platform. |
| Commit | Saved snapshot of staged changes. |
| Branch | Independent line of development. |
| Merge | Combines changes from another branch. |
| Clone | Downloads a repository. |
| Fork | Creates a copy of another user's repository. |
| Push | Uploads local commits to a remote repository. |
| Pull | Fetches and integrates remote changes. |
| Fetch | Downloads remote updates without integrating them. |
| Staging Area | Area where changes are prepared for commit. |
| Pull Request | Request to merge changes into another branch. |
| PAT | Personal Access Token used for authentication. |
| HEAD | Reference to the currently checked-out commit. |
| Stash | Temporary storage for eligible uncommitted changes. |

---

# PART 18: IMPORTANT PRACTICAL DIFFERENCES

## 69. `git add` vs `git commit` vs `git push`

| Command | Action | Where Changes Are Stored |
|---|---|---|
| `git add` | Prepares changes. | Staging Area |
| `git commit` | Saves staged changes. | Local Repository |
| `git push` | Uploads commits. | Remote Repository |

### Workflow Example

```bash
git status

# Purpose:
# Check the current repository status.
```

```bash
git add .

# Purpose:
# Stage the changes.
```

```bash
git commit -m "Add new feature"

# Purpose:
# Save the staged changes in local Git history.
```

```bash
git push

# Purpose:
# Upload the committed changes to the remote repository.
```

## 70. `git clone` vs `git init`

| Command | Purpose | When to Use |
|---|---|---|
| `git init` | Creates a new local Git repository. | When starting a project locally. |
| `git clone` | Copies an existing remote repository. | When downloading an existing project. |

## 71. `git fetch` vs `git pull`

| Command | Description |
|---|---|
| `git fetch` | Downloads remote updates without integrating them into the current branch. |
| `git pull` | Fetches remote changes and integrates them into the current branch. |

## 72. `git branch` vs `git checkout`

| Command | Purpose |
|---|---|
| `git branch feature1` | Creates a branch but does not switch to it. |
| `git checkout feature1` | Switches to an existing branch. |
| `git checkout -b feature1` | Creates and switches to a branch. |
| `git switch feature1` | Switches to an existing branch. |
| `git switch -c feature1` | Creates and switches to a branch. |

---

# PART 19: PRACTICAL BEST PRACTICES

## 73. Recommended Git Workflow for Developers

```text
1. Clone the Repository
          |
          v
2. Create a Feature Branch
          |
          v
3. Modify Project Files
          |
          v
4. Check Git Status
          |
          v
5. Stage Changes
          |
          v
6. Commit Changes
          |
          v
7. Push Feature Branch
          |
          v
8. Create Pull Request
          |
          v
9. Review the Code
          |
          v
10. Merge into main
```

### Recommended Practices

- Use meaningful commit messages.
- Create separate branches for different features.
- Check `git status` before committing.
- Pull or fetch updates before starting work with a team.
- Review changes before merging.
- Avoid committing passwords, API keys, or tokens.
- Use `.gitignore` for files that should not be tracked.
- Do not force-push to shared branches unless the team explicitly agrees.
- Keep the `main` branch stable.
- Use Pull Requests for team code review.

---

# 74. Final Learning Outcomes

After completing this practical, students should be able to:

1. Install Git on Windows.
2. Configure Git username and email.
3. Understand Git architecture and the three main areas.
4. Create repositories on GitHub.
5. Clone remote repositories to a local computer.
6. Create and edit project files.
7. Stage, commit, and push changes.
8. View Git commit history.
9. Create and switch between branches.
10. Push feature branches to GitHub.
11. Create and merge Pull Requests.
12. Initialize a local repository using `git init`.
13. Connect local repositories to GitHub.
14. Restore deleted files.
15. Use `git fetch` and `git pull`.
16. Use Git stash to temporarily save work.
17. Authenticate GitHub HTTPS operations using a PAT.
18. Fork repositories and contribute changes.
19. Complete a small project using feature branches.

---

# 75. Practice Questions for Students

### Basic Questions

1. What is Git?
2. What is the difference between Git and GitHub?
3. What is a repository?
4. What is the purpose of `git init`?
5. What is the purpose of `git clone`?
6. What is the staging area?
7. What is a commit?
8. What is the purpose of `git status`?

### Intermediate Questions

1. What is the difference between `git add` and `git commit`?
2. What is the difference between `git push` and `git pull`?
3. What is the difference between `git fetch` and `git pull`?
4. Why do developers create branches?
5. What is a Pull Request?
6. What is the difference between merging locally and merging through GitHub?
7. What happens when you delete a local branch?
8. What is the purpose of `git stash`?

### Practical Tasks

1. Create a local directory named `student-project`.
2. Initialize it as a Git repository.
3. Create `README.md` and `index.html`.
4. Stage and commit both files.
5. Create a GitHub repository.
6. Connect the local repository to GitHub.
7. Push the `main` branch.
8. Create a branch named `feature/login`.
9. Add a `login.html` file.
10. Commit and push the feature branch.
11. Create a Pull Request from `feature/login` to `main`.
12. Review and merge the Pull Request.
13. Verify the merged file in `main`.

---

**End of Git and GitHub Practical Guide**

**Next Topic:** Git Branching Strategies, Merge Conflicts, Git Rebase, `.gitignore`, and GitHub Actions.
