# Git & GitHub Cheat Sheet

**Version:** 1.0 — Part 1

## Part 1 — Issue creation, branch creation and synchronization

### 1. Starting a new development task

**Step 1 — Create an issue on GitHub.**

Define the title, objective, acceptance criteria, assignee and labels.

**Step 2 — Check your current working state.**

```powershell
git status
```

Ensure there are no unexpected uncommitted changes before switching branches.

**Step 3 — Switch to the main branch.**

```powershell
git switch main
```

**Step 4 — Synchronize local main with GitHub main.**

```powershell
git pull --ff-only
```

**Step 5 — Verify the working state.**

```powershell
git status
```

Ensure there are no unexpected uncommitted changes.

**Step 6 — Create and switch to a new feature branch.**

```powershell
git switch -c feature/new-feature-name
```

**Step 7 — Verify your active branch.**

```powershell
git branch
```

The asterisk (`*`) indicates your active branch.

**Step 8 — Create the corresponding remote branch and establish upstream tracking.**

```powershell
git push -u origin feature/new-feature-name
```

This is optional at this stage. You can also do it after your first development commit.

### 2. Verify branch synchronization

```powershell
git fetch origin
git branch -vv
git log --oneline --all --decorate -5
```

| Command | Purpose |
|---|---|
| `git fetch origin` | Retrieve the latest remote repository information. |
| `git branch -vv` | Verify branches, commit IDs and upstream tracking. |
| `git log --oneline --all --decorate -5` | Compare branch positions and commit history. |

When starting a new feature, all four references should ideally point to the same commit (assuming the remote feature branch has been created and main has not advanced again):

- `main` — Local main
- `origin/main` — Remote-tracking main
- `feature/new-feature-name` — Local feature
- `origin/feature/new-feature-name` — Remote-tracking feature

Once development begins, their commit IDs will naturally become different.

### 3. Complete command sequence — Quick reference

Run the commands individually and check their output before continuing. Replace `feature/new-feature-name` with your actual branch name. Stop if a command fails or unexpected changes appear.

```powershell
git status
git switch main
git pull --ff-only
git status
git switch -c feature/new-feature-name
git branch
git push -u origin feature/new-feature-name
git fetch origin
git branch -vv
git log --oneline --all --decorate -5
```

### 4. Important rules to remember

| Situation | What to remember |
|---|---|
| `git pull` on main | Synchronizes with main's upstream. |
| `git pull` on feature | Synchronizes with the feature's upstream. |
| Another developer updates main | Your feature branch does not automatically receive those changes. |
| Feature branch is behind main | You can still create a PR. |
| Conflicting changes | Must be resolved before merging. |
| Feature branch becomes outdated | No need to delete or recreate it. |
| `git fetch origin` | Does not modify your working files. |

---

*End of Part 1. Additional sections will be added as we complete them.*
