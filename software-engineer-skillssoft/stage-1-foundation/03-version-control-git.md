# Version Control with Git

> **Mục tiêu:** Thành thạo Git để quản lý source code, làm việc nhóm hiệu quả, và áp dụng các workflow chuyên nghiệp.

---

## 1. Git Fundamentals

### 1.1 Git là gì?

Git là **Distributed Version Control System** (DVCS) giúp:
- Theo dõi thay đổi trong source code
- Phối hợp làm việc nhóm
- Quản lý các phiên bản (versions/releases)
- Backup và restore code

### So sánh Version Control Systems

| Type | Examples | Pros | Cons |
|------|----------|------|------|
| **Centralized (CVCS)** | SVN, CVS | Single source of truth, simple | Single point of failure, slower |
| **Distributed (DVCS)** | Git, Mercurial | Fast, offline work, branching | Steeper learning curve |

### 1.2 Git Architecture

```
Working Directory → Staging Area → Local Repository → Remote Repository
       ↓                  ↓                ↓                  ↓
   Your files        git add          git commit         git push
   (modified)       (staged)        (committed)        (published)
```

### 1.3 Cài đặt & Cấu hình

```bash
# Install Git
# Ubuntu/Debian
sudo apt-get install git

# macOS
brew install git

# Windows
# Download from https://git-scm.com/download/win

# Configure user
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Check configuration
git config --list

# Set default branch name
git config --global init.defaultBranch main

# Enable color output
git config --global color.ui true
```

---

## 2. Git Commands Cơ Bản

### 2.1 Khởi tạo Repository

```bash
# Initialize new repository
git init

# Clone existing repository
git clone https://github.com/username/repo.git

# Clone with specific branch
git clone -b develop https://github.com/username/repo.git

# Clone to specific directory
git clone https://github.com/username/repo.git my-folder
```

### 2.2 Kiểm tra Trạng thái

```bash
# Show working tree status
git status

# Show commit history
git log
git log --oneline           # Compact view
git log --graph             # With branch graph
git log --author="Name"     # Filter by author
git log --since="2 weeks ago"

# Show changes (before staging)
git diff

# Show staged changes
git diff --staged

# Show specific file diff
git diff filename.txt
```

### 2.3 Thêm & Commit Changes

```bash
# Add single file to staging
git add filename.txt

# Add all changes
git add .

# Add all changes (including deleted files)
git add -A

# Interactive add
git add -p    # Review and select chunks
git add -i    # Interactive mode

# Commit staged changes
git commit -m "Descriptive commit message"

# Commit with extended message
git commit -m "Short summary" -m "Detailed description"

# Amend last commit (change message or add files)
git commit --amend -m "New commit message"

# Commit skipping staging
git commit -a -m "Commit message"
```

### 2.4 Best Practices cho Commit Messages

```
# Good commit message format
<type>(<scope>): <subject>

<body>

<footer>

# Examples:
feat(auth): add JWT token authentication

- Implement JWT token generation
- Add token validation middleware
- Update login endpoint

Closes #123

# Types:
feat:     New feature
fix:      Bug fix
docs:     Documentation changes
style:    Code style changes (formatting)
refactor: Code refactoring (no behavior change)
test:     Add/update tests
chore:    Maintenance tasks
```

---

## 3. Branching & Merging

### 3.1 Branch Operations

```bash
# List branches
git branch              # Local branches
git branch -r           # Remote branches
git branch -a           # All branches

# Create new branch
git branch feature-name

# Create and switch to new branch
git checkout -b feature-name
# Or (Git 2.23+)
git switch -c feature-name

# Switch between branches
git checkout branch-name
git switch branch-name

# Delete branch
git branch -d feature-name      # Safe delete (merged)
git branch -D feature-name      # Force delete (not merged)

# Rename branch
git branch -m old-name new-name

# View branch info
git branch -v                   # Last commit on each branch
```

### 3.2 Merging

```bash
# Merge branch into current branch
git checkout main
git merge feature-branch

# Merge with no fast-forward (creates merge commit)
git merge --no-ff feature-branch

# Abort merge if conflicts
git merge --abort

# Continue merge after resolving conflicts
git merge --continue
```

### 3.3 Rebase

```bash
# Rebase current branch onto another
git checkout feature-branch
git rebase main

# Interactive rebase (edit commits)
git rebase -i HEAD~3    # Last 3 commits

# Rebase options in interactive mode:
# p, pick   = use commit
# r, reword = use commit, edit message
# e, edit   = use commit, stop for amending
# s, squash = use commit, meld into previous
# f, fixup  = like squash, discard message
# d, drop   = remove commit

# Abort rebase
git rebase --abort

# Continue rebase after resolving conflicts
git rebase --continue
```

### 3.4 Merge vs Rebase

| Aspect | Merge | Rebase |
|--------|-------|--------|
| History | Preserves complete history | Linear history |
| Safety | Non-destructive | Rewrites history |
| Use Case | Public branches, feature completion | Private branches, cleanup |
| Conflicts | One conflict resolution | May have multiple conflicts |

**Rule of Thumb:** 
- ✅ Rebase private/local branches before merging
- ❌ Never rebase public/shared branches

---

## 4. Remote Repositories

### 4.1 Remote Operations

```bash
# List remotes
git remote
git remote -v

# Add remote
git remote add origin https://github.com/username/repo.git

# Remove remote
git remote remove origin

# Rename remote
git remote rename old-name new-name

# Fetch changes (download without merging)
git fetch origin
git fetch origin branch-name

# Pull changes (fetch + merge)
git pull origin main
git pull --rebase origin main  # Fetch + rebase

# Push changes
git push origin main
git push -u origin main        # Set upstream
git push --force               # Force push (use carefully!)
git push --force-with-lease    # Safer force push

# Push tags
git push --tags

# Push all branches
git push --all origin
```

### 4.2 Working with Remotes

```bash
# Track remote branch
git checkout -b local-branch origin/remote-branch
git branch -u origin/remote-branch

# View remote tracking branches
git branch -vv

# Prune deleted remote branches
git fetch --prune
git remote prune origin

# Compare with remote
git diff main origin/main
```

---

## 5. Handling Conflicts

### 5.1 Conflict Resolution Process

```bash
# When conflict occurs during merge/rebase:
# 1. Check conflicted files
git status

# 2. Open files and resolve conflicts
# Look for markers:
<<<<<<< HEAD
// Your changes
=======
// Their changes
>>>>>>> branch-name

# 3. After resolving, mark as resolved
git add resolved-file.txt

# 4. Complete the operation
git commit              # For merge
git rebase --continue   # For rebase
```

### 5.2 Tools for Conflict Resolution

```bash
# Configure merge tool
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd "code --wait $MERGED"

# Launch merge tool
git mergetool

# Popular merge tools:
# - VS Code (built-in)
# - Meld
# - KDiff3
# - P4Merge
# - Beyond Compare
```

### 5.3 Avoiding Conflicts

- ✅ Pull/fetch frequently
- ✅ Communicate with team about file changes
- ✅ Work on separate features/branches
- ✅ Keep branches short-lived
- ✅ Rebase before merging to get latest changes

---

## 6. Git Workflows

### 6.1 Git Flow

```
main (production)
  ↑
develop (integration)
  ↑
feature/*  release/*  hotfix/*
```

**Workflow:**
1. `develop` branch for ongoing development
2. `feature/*` branches from `develop` for new features
3. Merge `feature/*` → `develop` when complete
4. Create `release/*` from `develop` for preparation
5. Merge `release/*` → `main` (tag) and back to `develop`
6. `hotfix/*` from `main` for urgent fixes

```bash
# Start feature
git checkout develop
git checkout -b feature/new-feature

# Finish feature
git checkout develop
git merge --no-ff feature/new-feature
git branch -d feature/new-feature

# Start release
git checkout develop
git checkout -b release/v1.0

# Finish release
git checkout main
git merge --no-ff release/v1.0
git tag v1.0
git checkout develop
git merge --no-ff release/v1.0
git branch -d release/v1.0

# Hotfix
git checkout main
git checkout -b hotfix/fix-critical-bug
# Fix bug
git checkout main
git merge --no-ff hotfix/fix-critical-bug
git tag v1.0.1
git checkout develop
git merge --no-ff hotfix/fix-critical-bug
git branch -d hotfix/fix-critical-bug
```

### 6.2 GitHub Flow

```
main (always deployable)
  ↑
feature/* branches
```

**Workflow:**
1. Create branch from `main`
2. Make changes and commit
3. Open Pull Request
4. Discuss and review
5. Deploy and test
6. Merge to `main`

```bash
# Create branch
git checkout main
git checkout -b feature/new-feature

# Push and create PR
git push -u origin feature/new-feature
# Then create PR on GitHub/GitLab

# After approval, merge via UI or:
git checkout main
git pull origin main
git merge feature/new-feature
git push origin main
```

### 6.3 Trunk-Based Development

```
main/trunk (continuously deployed)
  ↑
Short-lived feature branches (< 1 day)
OR
Feature flags in code
```

**Best for:** CI/CD, continuous deployment, mature teams

---

## 7. Advanced Git Features

### 7.1 Stashing

```bash
# Save uncommitted changes
git stash
git stash save "Work in progress"

# List stashes
git stash list

# Apply stash (keep in list)
git stash apply stash@{0}

# Pop stash (apply and remove)
git stash pop

# Drop stash
git stash drop stash@{0}

# Clear all stashes
git stash clear

# Create branch from stash
git stash branch new-branch stash@{0}
```

### 7.2 Cherry-picking

```bash
# Apply specific commit to current branch
git cherry-pick commit-hash

# Cherry-pick range of commits
git cherry-pick start-hash^..end-hash

# Cherry-pick without committing
git cherry-pick -n commit-hash

# Abort cherry-pick
git cherry-pick --abort
```

### 7.3 Tags

```bash
# List tags
git tag
git tag -l "v1.*"

# Create lightweight tag
git tag v1.0

# Create annotated tag
git tag -a v1.0 -m "Version 1.0 release"

# Push tags
git push origin v1.0
git push --tags

# Checkout tag
git checkout v1.0

# Delete tag
git tag -d v1.0
git push origin :refs/tags/v1.0
```

### 7.4 Reset & Revert

```bash
# Soft reset (keep changes staged)
git reset --soft HEAD~1

# Mixed reset (keep changes unstaged) - DEFAULT
git reset HEAD~1

# Hard reset (discard all changes) ⚠️
git reset --hard HEAD~1

# Revert commit (create new commit that undoes changes)
git revert commit-hash

# Revert multiple commits
git revert start-hash^..end-hash
```

**Reset vs Revert:**
- `reset`: Rewrites history (don't use on public branches)
- `revert`: Safe, creates new commit (use on public branches)

### 7.5 Bisect (Debugging)

```bash
# Start bisect session
git bisect start

# Mark current commit as bad
git bisect bad

# Mark known good commit
git bisect good v1.0

# Git will checkout commits for testing
# After testing each:
git bisect good   # or
git bisect bad

# End bisect session
git bisect reset
```

### 7.6 Reflog (Safety Net)

```bash
# View reflog (all actions)
git reflog

# Recover lost commit
git reset --hard HEAD@{2}

# See reflog for specific branch
git reflog show main

# Clean reflog
git reflog expire --expire=now --all
git gc --prune=now
```

---

## 8. Git Hooks

### 8.1 Common Hooks

```bash
# Client-side hooks (.git/hooks/)
pre-commit        # Before commit (linting, tests)
prepare-commit-msg  # Before commit message editor opens
commit-msg        # After commit message entered
post-commit       # After commit
pre-push          # Before push (run tests)

# Server-side hooks
pre-receive       # Before accepting push
update            # Like pre-receive, per branch
post-receive      # After accepting push (deploy)
```

### 8.2 Example: Pre-commit Hook

```bash
#!/bin/bash
# .git/hooks/pre-commit

echo "Running pre-commit checks..."

# Run linter
npm run lint
if [ $? -ne 0 ]; then
    echo "Linting failed!"
    exit 1
fi

# Run tests
npm test
if [ $? -ne 0 ]; then
    echo "Tests failed!"
    exit 1
fi

echo "All checks passed!"
exit 0
```

Make executable:
```bash
chmod +x .git/hooks/pre-commit
```

---

## 9. Best Practices

### Commit Practices
- ✅ Write clear, descriptive commit messages
- ✅ Commit small, logical changes
- ✅ Don't commit sensitive data (passwords, keys)
- ✅ Use `.gitignore` properly
- ✅ Review changes before committing (`git diff`)

### Branch Practices
- ✅ Use descriptive branch names (`feature/add-login`, `fix/typo`)
- ✅ Keep branches short-lived
- ✅ Delete merged branches
- ✅ Rebase before merging to keep history clean
- ✅ Never force push to shared branches

### Collaboration Practices
- ✅ Pull/fetch before starting work
- ✅ Push frequently
- ✅ Use Pull Requests for code review
- ✅ Resolve conflicts promptly
- ✅ Communicate with team about breaking changes

### Security Practices
- ✅ Never commit secrets (use environment variables)
- ✅ Use `.gitignore` for sensitive files
- ✅ Enable branch protection rules
- ✅ Require code reviews
- ✅ Use signed commits for critical projects

```bash
# Create comprehensive .gitignore
cat > .gitignore << EOF
# Dependencies
node_modules/
__pycache__/
vendor/

# Environment
.env
.env.local
*.env

# Build outputs
dist/
build/
*.exe
*.dll

# IDE
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db

# Logs
*.log
logs/

# Test coverage
coverage/
.nyc_output/
EOF
```

---

## 10. Checklist: Git Mastery

### Basic Level
- [ ] Initialize and clone repositories
- [ ] Add, commit, and push changes
- [ ] Check status and view logs
- [ ] Create and switch branches
- [ ] Merge branches
- [ ] Resolve simple conflicts
- [ ] Use `.gitignore`

### Intermediate Level
- [ ] Rebase branches
- [ ] Use stash for temporary changes
- [ ] Cherry-pick commits
- [ ] Create and manage tags
- [ ] Use reset and revert appropriately
- [ ] Understand merge vs rebase
- [ ] Work with remote repositories
- [ ] Follow a git workflow (Git Flow, GitHub Flow)

### Advanced Level
- [ ] Perform interactive rebase
- [ ] Use git bisect for debugging
- [ ] Create and use git hooks
- [ ] Recover lost commits with reflog
- [ ] Optimize repository size
- [ ] Set up branch protection rules
- [ ] Implement signed commits
- [ ] Mentor others on Git best practices

---

## 11. Common Scenarios & Solutions

### Undo Last Commit (Not Pushed)
```bash
git reset --soft HEAD~1    # Keep changes staged
git reset HEAD~1           # Keep changes unstaged
git reset --hard HEAD~1    # Discard changes ⚠️
```

### Undo Last Push
```bash
git reset --hard HEAD~1
git push --force-with-lease
```

### Recover Deleted Branch
```bash
git reflog
git checkout -b recovered-branch HEAD@{n}
```

### Change Last Commit Message
```bash
git commit --amend -m "New message"
git push --force-with-lease  # If already pushed
```

### Squash Multiple Commits
```bash
git rebase -i HEAD~3
# Change 'pick' to 'squash' for commits to combine
```

### Move to Different Branch Mid-work
```bash
git stash
git checkout target-branch
git stash pop
```

### Find Which Commit Broke Something
```bash
git bisect start
git bisect bad
git bisect good <old-working-commit>
# Test and mark good/bad until found
```

---

## 12. Learning Resources

### Documentation
- [Official Git Documentation](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com/)
- [Atlassian Git Tutorial](https://www.atlassian.com/git)

### Books
- "Pro Git" by Scott Chacon (free online)
- "Git Book" (official, free)
- "Version Control with Git" by Jon Loeliger

### Interactive Tutorials
- [Learn Git Branching](https://learngitbranching.js.org/)
- [Git Immersion](http://gitimmersion.com/)
- [Codecademy Git Course](https://www.codecademy.com/learn/learn-git)

### Tools
- **GUI Clients:** GitKraken, Sourcetree, GitHub Desktop
- **IDE Integration:** VS Code, IntelliJ, Eclipse
- **Online:** GitHub, GitLab, Bitbucket

### Practice
- Create personal projects
- Contribute to open source
- Practice conflict resolution intentionally
- Experiment with advanced commands in test repos

---

## 13. Next Steps

Sau khi thành thạo Git:
1. Học về CI/CD pipelines (GitHub Actions, GitLab CI)
2. Tìm hiểu về Git internals (objects, refs, packfiles)
3. Thực hành với monorepos
4. Học về Git submodules và subtrees
5. Đóng góp vào open-source projects với proper workflow

> **Remember:** Git is a tool. Mastery comes from using it daily and learning from mistakes. Don't be afraid to experiment in safe environments!
