# Github-workflow-notes

# Git & GitHub Project Workflow Notes

## 1. Core Concepts
* **Git:** A version control tool that tracks file changes on your local computer.
* **GitHub:** A cloud hosting service for Git repositories (repos) where you back up code, sync across machines, and collaborate.
* **Working Directory:** The actual project folder on your computer where you edit files.
* **Staging Area (Index):** The holding area where you select specific changes (`git add`) before saving a snapshot.
* **Commit:** A saved snapshot of your staged files at a specific point in time, tagged with a unique ID and message.
* **Branch:** An independent line of development (e.g., `main` or `feature-login`) that lets you work on changes without affecting other branches.
* **Local Repository (`main`):** Your saved commit history stored on your current computer.
* **Remote Repository (`origin/main`):** The copy of your repository hosted on GitHub (`origin` is the default nickname for your GitHub URL).

---

## 2. Three States of a File in Git

| State | Meaning | Command to Move Here |
| :--- | :--- | :--- |
| **Modified / Untracked** | File is new or changed in your folder, not yet staged | Edit or create a file |
| **Staged** | Change is marked to be included in the next snapshot | `git add <file>` or `git add .` |
| **Committed** | Snapshot is permanently saved in local Git history | `git commit -m "message"` |

---

## 3. One-Time Setup & First Push
When starting a brand-new local project and linking it to a GitHub repository:

```bash
# 1. Tell Git who you are (only needed once per computer)
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# 2. Recommended global pull settings (clean rebase + auto-save uncommitted work)
git config --global pull.rebase true
git config --global rebase.autoStash true

# 3. Initialize local Git and make your first commit
git init
git add .
git commit -m "Initial commit"

# 4. Connect to GitHub and push
git branch -M main
git remote add origin <repository-url>
git push -u origin main
```
* **`-u` (`--set-upstream`)**: Links your local branch to the remote branch so future commands only require `git push` or `git pull`.
* **Note on Pre-Existing Remote Files:** If your GitHub repo already has a `README.md` created separately from your local folder, pull and merge them before your first push:
  ```bash
  git pull origin main --allow-unrelated-histories --no-rebase
  git push -u origin main
  ```

---

## 4. Daily & Multi-Computer Workflow
Whenever you switch between computers (e.g., Computer A and Computer B) or collaborate with others, always follow **Pull → Work → Commit → Push**:

1. **Pull latest updates first** before editing any files:
   ```bash
   git pull --rebase
   ```
2. **Edit and save your files** (`Ctrl + S` in VS Code—make sure the white unsaved dot on the tab disappears).
3. **Check status, stage, and commit:**
   ```bash
   git status
   git add <filename>        # Or 'git add .' to stage everything
   git commit -m "Clear description of what changed"
   ```
4. **Push before leaving the machine** so the next computer gets the latest state:
   ```bash
   git push origin main      # Or simply 'git push' once upstream is set
   ```

---

## 5. Resolving Common Issues

### A. Push Rejected (`fetch first` / `Updates were rejected`)
* **Cause:** GitHub has commits you haven't pulled into your local branch yet.
* **Fix:** Pull first (`git pull --rebase`), resolve any conflicts if prompted, then run `git push`.

### B. Divergent Branches (`Need to specify how to reconcile divergent branches`)
* **Cause:** Both your local branch and `origin/main` have new commits the other does not have.
* **Fix:** Choose how to combine them:
  ```bash
  git pull --rebase      # Replays your local commits cleanly on top of GitHub's commits
  # OR
  git pull --no-rebase   # Ties both histories together with a new merge commit
  ```

### C. Merge / Rebase Conflicts (`CONFLICT (content)`)
* **Cause:** Both local and remote commits changed the **exact same lines** in the same file.
* **How to Fix:**
  1. Open the conflicted file. Git marks the clash with `<<<<<<< HEAD` (your local change), `=======`, and `>>>>>>>` (incoming remote change).
  2. In VS Code, click **Accept Current Change**, **Accept Incoming Change**, or **Accept Both Changes** (or manually remove the marker lines and keep the text you want).
  3. Save the file (`Ctrl + S`) and stage it:
     ```bash
     git add <conflicted-file>
     ```
  4. **Finish the operation** (depending on which pull method you used):
     * **If you used `--rebase`:**
       ```bash
       git rebase --continue
       # (Or run 'git rebase --abort' to cancel and return to before the rebase)
       ```
     * **If you used `--no-rebase` (Merge):**
       ```bash
       git commit -m "Resolve merge conflict"
       ```
  5. Push your resolved code:
     ```bash
     git push
     ```

---

## 6. Branching & Pull Requests (PRs)
Never build unfinished features directly on `main`. Use isolated branches instead:

```bash
# 1. Create and switch to a new branch
git checkout -b feature-name

# 2. Work, stage, commit, and push the new branch to GitHub
git add .
git commit -m "Add new feature"
git push -u origin feature-name
```

### Merging Your Branch Back into `main`
* **Option 1: Via GitHub Pull Request (Team Standard)**
  1. On GitHub, click **Compare & pull request** → **Create pull request**.
  2. Review changes, then click **Merge pull request** → **Confirm merge** → **Delete branch**.
  3. Sync your local `main` branch in your terminal:
     ```bash
     git checkout main
     git pull
     ```
* **Option 2: Directly in Terminal (Solo Workflow)**
  ```bash
  git checkout main
  git merge feature-name
  git push
  git branch -d feature-name              # Delete local branch
  git push origin --delete feature-name   # Delete remote branch
  ```

---

## 7. Quick Command Cheat Sheet
* `git status` — See active branch, modified files, and staged files.
* `git branch` — List all local branches (`*` shows your current branch).
* `git log -n 5 --oneline` — View the last 5 commits briefly.
* `git log -n 5 --stat` — View the last 5 commits and which files changed.
* `git fetch origin` — Download remote updates without modifying your local files.
* `git diff --stat main origin/main` — Compare file differences between local `main` and `origin/main`.
