
# Git Documentation

## 1. What is Git?

**Git** is a Distributed Version Control System (DVCS). It records changes to files over time, allowing you to recall specific versions later. Unlike Centralized systems (where a single server holds the history), Git gives every user a full mirror of the repository, including the entire project history.

---

## 2. Git Architecture: The "Three Trees"

Understanding where your files "live" is key to mastering Git:

1. **Working Directory:** The actual files you are currently editing on your disk.
2. **Staging Area (Index):** A "prep zone" where you define the snapshot for your next commit.
3. **Repository (Commit History):** The permanent storage of snapshots and metadata.
4. **Remote Repository:** A version hosted online (GitHub, GitLab, etc.) for synchronization.

---

## 3. Essential Commands & Workflows

### The Basics

| Command | Action |
| --- | --- |
| `git init -b main` | Initialize a new repo with `main` as the default branch. |
| `git clone <url>` | Copy an existing remote repository locally. |
| `git status` | View the state of your files (tracked vs. untracked). |
| `git add <file>` | Move changes from working directory to staging. |
| `git commit -m "<msg>"` | Create a permanent snapshot from the staged changes. |

### Branching & Navigation

* **Create & Switch:** `git switch -c <branchname>` (Modern replacement for `git checkout -b`)
* **Switch to Previous:** `git switch -`
* **Delete Branch:** `git branch -d <branchname>`
* **Rename Branch:** `git branch -M main` (Forces rename to `main`)

### Synchronization

* **Check Remotes:** `git remote -v`
* **Push:** `git push -u origin <branch>` (The `-u` flag links local and remote branches for future `git push`/`pull` convenience).
* **Pull:** `git pull origin <branch>` (Fetches and merges changes).

---

## 4. Tagging for Releases

Tags are used to mark specific points in history as important (like a v1.0 release).

* **Annotated Tags (Recommended):** Store the tagger name, email, date, and a message.
* Command: `git tag -a v1.0 -m "1st release"`


* **Lightweight Tags:** Simple pointers to a specific commit.
* Command: `git tag v1.0`


* **Pushing Tags:** Tags are not pushed automatically. Use `git push origin v1.0` or `git push origin --tags`.

---

## 5. Commit Message Best Practices (Conventional Commits)

A good commit message explains **what** changed and **why**.

### Structure

1. **Type:** (`feat`, `fix`, `docs`, `refactor`, `perf`, `chore`, etc.)
2. **Subject:** Max 50 chars, imperative mood (e.g., "Add user authentication" not "Added...").
3. **Blank line.**
4. **Body:** Wrap at 72 chars, explain the reasoning behind the change.

### Example

```text
feat: add OAuth2 login support

- Implement Google and GitHub auth strategies
- Update login UI to include social icons

Resolves: #123

```

---

## 6. Setting Up SSH Authentication

To interact with platforms like GitHub without typing your password every time:

1. **Generate:** Run `ssh-keygen -o`. Follow the prompts to save the file.
2. **Locate:** Navigate to your `.ssh` folder (e.g., `cd ~/.ssh`).
3. **Copy:** Open the `.pub` file and copy the contents.
4. **Add:** In your GitHub/GitLab settings, navigate to **SSH and GPG keys** and add the new key.


