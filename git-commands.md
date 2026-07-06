# Git Commands Reference Guide

A quick reference for commonly used Git commands for day-to-day development.

---

## 1. Setup & Configuration

```bash
# Set your username and email
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# View all configuration
git config --list
```

---

## 2. Initialize & Clone

```bash
# Initialize a new repository
git init

# Clone an existing repository
git clone https://github.com/username/repo.git

# Clone a specific branch
git clone -b <branch-name> https://github.com/username/repo.git
```

---

## 3. Staging & Committing

```bash
# Check repository status
git status

# Add a specific file to staging
git add <filename>

# Add all changed files to staging
git add .

# Commit staged changes with a message
git commit -m "Your commit message"

# Add and commit in one step (tracked files only)
git commit -am "Your commit message"

# View commit history
git log --oneline
```

---

## 4. Push & Pull

```bash
# --- PUSH ---

# Push local commits to the remote repository
git push origin <branch-name>

# Push to main branch
git push origin main

# Push and set upstream tracking (first time)
git push -u origin <branch-name>

# Force push (use with caution)
git push --force origin <branch-name>

# --- PULL ---

# Fetch and merge remote changes into current branch
git pull origin <branch-name>

# Pull from main branch
git pull origin main

# Pull with rebase (avoids merge commits)
git pull --rebase origin <branch-name>

# Fetch only (no merge)
git fetch origin
```

---

## 5. Branching

```bash
# List all local branches
git branch

# List all remote branches
git branch -r

# Create a new branch
git branch <branch-name>

# Switch to a branch
git checkout <branch-name>

# Create and switch in one command
git checkout -b <branch-name>

# Delete a branch
git branch -d <branch-name>
```

---

## 6. Merge & Rebase

```bash
# Merge a branch into the current branch
git merge <branch-name>

# Rebase current branch onto another
git rebase <branch-name>
```

---

## 7. Undo & Reset

```bash
# Unstage a file
git reset HEAD <filename>

# Discard local changes in a file
git checkout -- <filename>

# Revert a specific commit (creates a new revert commit)
git revert <commit-hash>

# Reset to a previous commit (preserves changes)
git reset --soft HEAD~1

# Reset and discard changes (use with caution)
git reset --hard HEAD~1
```

---

## 8. Stash

```bash
# Stash current uncommitted changes
git stash

# List all stashes
git stash list

# Apply the most recent stash
git stash pop

# Apply a specific stash
git stash apply stash@{0}
```

---

## 9. Remotes

```bash
# View remote URLs
git remote -v

# Add a remote
git remote add origin https://github.com/username/repo.git

# Change remote URL
git remote set-url origin https://github.com/username/new-repo.git
```

---

## 10. Typical Workflow Example

```bash
# 1. Clone the repo
git clone https://github.com/ragputta/AITraining.git
cd AITraining

# 2. Pull latest changes
git pull origin main

# 3. Create a feature branch
git checkout -b feature/my-feature

# 4. Make your changes then stage them
git add .

# 5. Commit the changes
git commit -m "feat: add my-feature"

# 6. Push to remote
git push -u origin feature/my-feature

# 7. Open a Pull Request on GitHub and merge after review
```

---

> **Tip:** Always `git pull` before you start working to avoid merge conflicts.
