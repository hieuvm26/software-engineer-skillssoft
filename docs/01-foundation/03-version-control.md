# 📦 Version Control với Git

*Hệ thống quản lý phiên bản phân tán - Kỹ năng bắt buộc cho mọi developer.*

## 1. Git là gì và tại sao cần?

### Version Control Systems (VCS)
- **Local VCS**: Lưu version trên máy local (RCS)
- **Centralized VCS**: Một server trung tâm (SVN, Perforce)
- **Distributed VCS**: Mỗi người có full repository (Git, Mercurial)

### Tại sao dùng Git?
- ✅ Track changes: Biết ai sửa gì, khi nào, tại sao
- ✅ Collaboration: Nhiều người làm cùng project
- ✅ Branching: Phát triển tính năng song song
- ✅ Rollback: Khôi phục version cũ khi có lỗi
- ✅ Backup: Code được lưu ở nhiều nơi

---

## 2. Git Basics

### Cài đặt & Cấu hình
```bash
# Install (nếu chưa có)
# Ubuntu/Debian
sudo apt-get install git

# macOS
brew install git

# Windows
# Download từ https://git-scm.com/download/win

# Configure user info
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Verify config
git config --list

# Set default branch name
git config --global init.defaultBranch main
```

### Khởi tạo Repository
```bash
# Tạo repo mới
mkdir my-project
cd my-project
git init

# Clone repo từ remote
git clone https://github.com/user/repo.git
git clone git@github.com:user/repo.git  # SSH
git clone https://github.com/user/repo.git folder-name  # Custom folder
```

### Git Workflow Cơ Bản
```bash
# Kiểm tra trạng thái
git status

# Xem lịch sử commit
git log
git log --oneline --graph --all  # Pretty view

# Stage changes (đưa vào staging area)
git add filename.txt      # Add specific file
git add .                 # Add all files
git add *.js              # Add with pattern
git add -p                # Interactive add (chọn từng chunk)

# Commit changes
git commit -m "Descriptive commit message"
git commit -am "Add feature and update docs"  # Skip staging for tracked files

# Xem diff
git diff                  # Unstaged changes
git diff --staged         # Staged changes
git diff HEAD~1           # Changes from last commit
```

---

## 3. Branching & Merging

### Branch Operations
```bash
# Xem branches
git branch                # Local branches
git branch -a             # All branches (local + remote)
git branch -r             # Remote branches only

# Tạo branch mới
git branch feature-login
git branch feature-login main  # From specific branch

# Switch branch
git checkout feature-login
git switch feature-login  # Newer syntax (Git 2.23+)

# Tạo và switch ngay
git checkout -b feature-register
git switch -c feature-register

# Delete branch
git branch -d feature-old     # Safe delete (merged only)
git branch -D feature-old     # Force delete
```

### Merging
```bash
# Merge branch vào current branch
git checkout main
git merge feature-login

# Merge strategies
git merge --no-ff feature-login   # Create merge commit always
git merge --squash feature-login  # Squash all commits into one
```

### Rebase
```bash
# Rebase current branch onto another
git checkout feature
git rebase main

# Interactive rebase (rewrite history)
git rebase -i HEAD~3

# Rebase options trong interactive mode:
# pick   - use commit
# reword - use commit, edit message
# edit   - use commit, stop for amending
# squash - combine with previous commit
# fixup  - like squash, discard message
# drop   - remove commit
```

### Resolve Merge Conflicts
```bash
# Khi conflict xảy ra:
# 1. Git sẽ mark conflicted files
git status

# 2. Open file, tìm conflict markers:
# <<<<<<< HEAD
# Your changes
# =======
# Their changes
# >>>>>>> feature-branch

# 3. Edit file để resolve, keep desired changes

# 4. Mark as resolved
git add resolved-file.txt

# 5. Continue merge/rebase
git commit              # If merging
git rebase --continue   # If rebasing

# Abort if needed
git merge --abort
git rebase --abort
```

---

## 4. Remote Repositories

### Remote Operations
```bash
# Xem remotes
git remote -v

# Add remote
git remote add origin https://github.com/user/repo.git

# Fetch (download without merging)
git fetch origin
git fetch origin feature-branch

# Pull (fetch + merge)
git pull origin main
git pull --rebase origin main  # Fetch + rebase

# Push
git push origin main
git push -u origin main        # Set upstream
git push origin --tags         # Push tags
git push --force               # Force push (CẨN THẬN!)
git push --force-with-lease    # Safer force push
```

### Working with Pull Requests / Merge Requests
```bash
# PR workflow trên GitHub/GitLab:
# 1. Fork repo (nếu không có write access)
# 2. Clone fork
git clone https://github.com/YOU/repo.git

# 3. Tạo branch cho feature/fix
git checkout -b fix-bug-123

# 4. Commit changes
git add .
git commit -m "Fix bug #123: description"

# 5. Push branch
git push -u origin fix-bug-123

# 6. Tạo PR/MR trên web UI
# 7. Address review comments
# 8. Merge sau khi approved
```

---

## 5. Git Workflows

### Git Flow (Traditional)
```
main (production-ready)
  ↑
develop (integration)
  ↑
feature/* (new features)
  ↑
release/* (preparation)
  ↑
hotfix/* (urgent fixes)
```

**Commands**:
```bash
# Init git-flow
git flow init

# Feature
git flow feature start login
git flow feature finish login

# Release
git flow release start 1.0.0
git flow release finish 1.0.0

# Hotfix
git flow hotfix start critical-fix
git flow hotfix finish critical-fix
```

### Trunk Based Development (Modern)
- Mọi người commit trực tiếp vào `main` (hoặc `trunk`)
- Short-lived feature branches (< 1 day)
- Feature flags để hide incomplete features
- CI/CD bắt buộc

### GitHub Flow
1. Tạo branch từ `main`
2. Commit và push
3. Tạo Pull Request
4. Discuss & Review
5. Deploy (từ PR branch)
6. Merge vào `main`

---

## 6. Advanced Git

### Stashing
```bash
# Lưu tạm changes chưa commit
git stash
git stash save "WIP: working on login"

# Xem stashes
git stash list

# Apply stash
git stash apply              # Most recent
git stash apply stash@{2}    # Specific

# Pop stash (apply + delete)
git stash pop

# Delete stash
git stash drop stash@{1}
git stash clear              # All stashes
```

### Tags (Versioning)
```bash
# Create tags
git tag v1.0.0
git tag -a v1.0.0 -m "Release version 1.0.0"  # Annotated tag

# View tags
git tag
git tag -l "v1.*"

# Checkout tag
git checkout v1.0.0

# Push tags
git push origin --tags
git push origin v1.0.0

# Delete tag
git tag -d v1.0.0
git push origin --delete v1.0.0
```

### Cherry-picking
```bash
# Áp dụng commit cụ thể từ branch khác
git cherry-pick abc123
git cherry-pick abc123..def456  # Range
git cherry-pick --no-commit abc123  # Stage only
```

### Reset & Revert
```bash
# Undo changes
git reset --soft HEAD~1      # Undo commit, keep changes staged
git reset --mixed HEAD~1     # Undo commit, unstaged changes (default)
git reset --hard HEAD~1      # Undo commit, discard changes (DANGEROUS)

# Revert (safe, creates new commit)
git revert abc123            # Revert specific commit
git revert HEAD~2..HEAD      # Revert range
```

### Git Bisect (Debugging)
```bash
# Tìm commit gây bug bằng binary search
git bisect start
git bisect bad               # Current version has bug
git bisect good v1.0.0       # Old version works
# Git sẽ checkout các commits trung gian
# Test và mark:
git bisect good              # hoặc git bisect bad
# Repeat cho đến khi tìm ra commit gây bug
git bisect reset             # Finish
```

### .gitignore
```bash
# Patterns to ignore
node_modules/
__pycache__/
*.log
.env
.DS_Store
build/
dist/

# Negation (include despite ignore)
!important.log

# Global gitignore
git config --global core.excludesfile ~/.gitignore_global
```

---

## 7. Best Practices

### Commit Messages
```
# Good format (Conventional Commits)
<type>(<scope>): <subject>

<body>

<footer>

# Types:
# feat: New feature
# fix: Bug fix
# docs: Documentation
# style: Formatting
# refactor: Code restructuring
# test: Adding tests
# chore: Maintenance

# Examples:
feat(auth): add JWT token support

- Implement JWT generation and validation
- Add refresh token mechanism

Closes #123
```

### Do's and Don'ts

| Do ✅ | Don't ❌ |
|-------|----------|
| Commit nhỏ, atomic | Commit lớn "Update everything" |
| Message rõ ràng, descriptive | Message vague "Fix stuff" |
| Pull trước khi push | Push mà không pull |
| Review code trước merge | Merge không review |
| Dùng branch cho features | Commit thẳng vào main |
| Force push chỉ khi cần thiết | Force push bừa bãi |

---

## ✅ Checklist Mastery

- [ ] Hiểu sự khác nhau giữa VCS types
- [ ] Cài đặt và configure Git thành thạo
- [ ] Sử dụng thành thạo: add, commit, status, log, diff
- [ ] Tạo, switch, merge branches
- [ ] Resolve merge conflicts
- [ ] Làm việc với remote: clone, fetch, pull, push
- [ ] Tạo và review Pull Requests
- [ ] Hiểu và áp dụng được Git Flow hoặc GitHub Flow
- [ ] Sử dụng stash, tags, cherry-pick
- [ ] Viết commit messages theo chuẩn Conventional Commits
- [ ] Tạo .gitignore phù hợp cho project

---

## 💡 Project thực hành

1. **Personal Portfolio Repo**: Tạo repo, commit thường xuyên, dùng branches
2. **Collaborative Project**: Pair với bạn, practice PR reviews
3. **Open Source Contribution**: Fork repo, tạo PR contribution
4. **Git Kata Exercises**: Practice scenarios tại [githug](https://github.com/Gazler/githug)

---

## 📚 Tài liệu

### Interactive Tutorials
- [Git Immersion](http://gitimmersion.com/)
- [Learn Git Branching](https://learngitbranching.js.org/)
- [Git Katas](https://github.com/praqma-training/gitkatas)

### Books
- "Pro Git" (free online at git-scm.com/book)
- "Git Pocket Guide" - Richard E. Silverman

### Tools
- **GUI Clients**: GitHub Desktop, Sourcetree, GitKraken
- **VS Code Extensions**: GitLens, Git Graph
- **CLI Enhancements**: delta (diff viewer), tig (log viewer)

---

**Previous**: [← Programming Language Mastery](02-programming-language-mastery.md) | **Next**: [Giai đoạn 2: Core Development →](../02-core-development/README.md)
