# Ostad Module 1 Assignment

## Topic

**Version Control using Git and GitHub: Commit, Branching, Merging, and Pull Requests**

## Assignment Overview

This repository demonstrates the basic workflow of Git and GitHub, including creating a local repository, making commits, creating branches, pushing changes to GitHub, creating pull requests, and merging changes into the main branch.

---

## Repository Information

**Repository Name:** `ostad-module-1-assignment`

**GitHub Repository Link:**

```text
https://github.com/raad9114/ostad-module-1-assignment
```

**Remote Repository SSH URL:**

```bash
git@github.com:raad9114/ostad-module-1-assignment.git
```

---

## Step 1: Set Up a Local Git Repository

First, a new local Git repository was initialized.

```bash
git init
```

Then, a `README.md` file was created with the project description and assignment details.

The file was staged and committed using the following commands:

```bash
git add README.md
git commit -m "Initial commit: added README.md"
```

---

## Step 2: Create a New GitHub Repository

A new public repository was created on GitHub with the name:

```text
ostad-module-1-assignment
```

The local repository was linked to the GitHub repository using:

```bash
git remote add origin git@github.com:raad9114/ostad-module-1-assignment.git
```

Then the local commits were pushed to GitHub:

```bash
git branch -M main
git push -u origin main
```

---

## Step 3: Branching

A new branch named `dev` was created.

```bash
git checkout -b dev
```

Inside the `dev` branch, a new file named `hello.txt` was created.

Example content of `hello.txt`:

```text
Hello from the dev branch!
```

The changes were staged and committed:

```bash
git add hello.txt
git commit -m "Added hello.txt in dev branch"
```

---

## Step 4: Push the New Branch

The `dev` branch was pushed to GitHub using:

```bash
git push -u origin dev
```

After pushing, the `dev` branch became visible in the GitHub repository.

---

## Step 5: Create a Pull Request

A pull request was created on GitHub to merge the `dev` branch into the `main` branch.

### Pull Request Title

```text
Add hello.txt from dev branch
```

### Pull Request Description

```text
This pull request adds a new file named hello.txt to the repository.

Changes made:
- Created a new branch named dev.
- Added hello.txt file.
- Committed the changes to the dev branch.
- Pushed the dev branch to GitHub.

Purpose:
To demonstrate Git branching, pushing branches, creating pull requests, and merging changes into the main branch.
```

---

## Step 6: Merge the Pull Request

After reviewing the pull request, it was merged into the `main` branch.

After merging, the local `main` branch was updated using:

```bash
git checkout main
git pull origin main
```

---

## Final Repository Structure

```text
ostad-module-1-assignment/
│
├── README.md
└── hello.txt
```

---

## Git Commands Used

```bash
git init

git add README.md
git commit -m "Initial commit: added README.md"

git remote add origin git@github.com:raad9114/ostad-module-1-assignment.git

git branch -M main
git push -u origin main

git checkout -b dev

git add hello.txt
git commit -m "Added hello.txt in dev branch"

git push -u origin dev

git checkout main
git pull origin main
```

---

## Deliverables

* Public GitHub repository created.
* Initial commit added with `README.md`.
* New branch `dev` created.
* New file `hello.txt` added in the `dev` branch.
* Pull request created from `dev` to `main`.
* Pull request merged successfully.
* Local `main` branch updated after merge.

---

## Submission Link

```text
https://github.com/raad9114/ostad-module-1-assignment
```

---

## Author

**Name:** Zaoyad Khan Raad
**Assignment:** Version Control using Git and GitHub
**Module:** Ostad Module 1 Assignment
