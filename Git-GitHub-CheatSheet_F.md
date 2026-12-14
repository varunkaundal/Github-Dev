# Git & GitHub — Developer Cheat Sheet

**Version 2.1 | Windows / PowerShell | GitHub feature-branch workflow**

Scope: everyday development, collaboration and recovery. Sections on merge/rebase and recovery are reference material, not yet practical training completed. CI/security tooling will be added separately.

## 0. Prerequisites

- Git, VS Code, GitHub account, repository access and authentication.
- Run commands inside the correct repository. `origin` = remote; `main` = default branch in our lab.
- Replace `feature/new-feature-name`, `path/to/file`, commit IDs and example URLs with actual values.
- Run commands individually; inspect output; stop on errors or unexpected changes.
- Never commit credentials, tokens, `.env` or `.venv`. Respect branch protection and team policy.

## 1. One-time setup / repository access

```powershell
git --version
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
git config --list --show-origin
git clone https://github.com/OWNER/REPO.git
cd REPO
git remote -v
git rev-parse --show-toplevel
```

For a new local repository instead of cloning:

```powershell
git init -b main
git remote add origin https://github.com/OWNER/REPO.git
```

First commit/push requires repository write access; use the team's initial setup process. Git identity is not GitHub authentication. Don't share config output containing secrets.

### First-time HTTPS authentication (Windows / Git Credential Manager)

Prerequisites: Git for Windows with Git Credential Manager (GCM), GitHub account with repository permission.

```powershell
git credential-manager --version
git config --show-origin --get-all credential.helper
git credential-manager configure
```

Configure GCM only if needed. On the first private clone, fetch or push, complete the browser sign-in and any MFA/SSO prompts. GCM normally stores credentials securely for subsequent operations; reauthentication may be required after expiry or policy changes.

### Fresh clone on a new machine

Run from the parent workspace, not inside an existing repository:

```powershell
cd $HOME\DeveloperWorkspace
git clone https://github.com/OWNER/REPO.git
cd REPO
git remote -v
git status
git branch -vv
git fetch origin
```

Create the workspace directory first if missing. Copy the HTTPS URL from GitHub's Code menu. For a private repository, authenticate when prompted. Do not embed a token in the URL. GitHub account passwords are not supported for HTTPS Git operations.

Optional alternative: if GitHub CLI is installed, use `gh auth login --hostname github.com --git-protocol https --web`, then `gh auth setup-git` and `gh auth status`. Choose this or the GCM browser workflow; both are not required.

## 2. Start a new development task

GitHub: create issue → title, objective, acceptance criteria, assignee, labels.

```powershell
git status
git switch main
git pull --ff-only
git status
git switch -c feature/new-feature-name
git branch
git push -u origin feature/new-feature-name
```

- Clean working tree before switching; stop if pull fails or main has unexpected local commits.
- `*` = active branch. Never develop directly on protected main.
- First push with `-u` sets upstream; optional until first commit.

## 3. Verify branches and synchronization

```powershell
git fetch origin
git branch -vv
git log --oneline --all --decorate -5
git status -sb
git branch -a
git ls-remote --heads origin
git rev-list --left-right --count HEAD...origin/main
git log --oneline HEAD..origin/main
```

- `branch -vv`: local commit, upstream, ahead/behind relative to upstream.
- `rev-list`: first count = commits unique to HEAD; second = commits unique to origin/main.
- `HEAD..origin/main`: commits on remote-tracking main missing from active branch.
- Fresh feature and main normally start at same commit; later divergence is normal.
- Fetch updates remote-tracking references, not working files. Pull integrates into active branch; feature pull does NOT automatically integrate main.
- Same commit IDs do not prove working tree is clean; use `git status`.

## 4. Develop, inspect, commit and push

Edit, save and test locally first.

```powershell
git status
git diff
git add path/to/file
git diff --cached
git status
git commit -m "Describe the change"
git push
git status
```

Alternatives / inspection:

```powershell
git add -p                  # Stage selected changes
git add .                   # Stage changes under current directory; inspect first
git show HEAD               # Inspect latest commit
git log --oneline -10       # Recent commits
git diff HEAD               # Staged + unstaged tracked changes
git diff origin/main...HEAD # Committed feature changes since common base
```

First push if no upstream: `git push -u origin feature/new-feature-name`.

### Delete a tracked file from GitHub

Prerequisites: correct feature branch, file tracked, deletion authorized. Keep unrelated changes in a separate PR where practical.

```powershell
git status
git branch --show-current
git rm -- path/to/file
git diff --cached
git commit -m "Remove unwanted file"
git push
```

Create/merge PR into main, subject to branch protection. `git rm` deletes the local file too. To retain a local copy, use `git rm --cached -- path/to/file` instead and add the path to `.gitignore` if appropriate (stage `.gitignore` too). Ordinary deletion does not remove historical copies or exposed secrets.

## 5. Create Pull Request (GitHub UI)

- Base = main; compare = feature branch. Add description, tests, `Closes #3` (actual issue number).
- Inspect Files changed, CI checks, security findings, reviews and branch rules.
- Fix failures locally → add → commit → push; existing PR updates automatically.
- Behind main does not prevent PR creation. Merge may require up-to-date branch, passing checks, reviews and no conflicts.
- Different files or independent changes often merge automatically; conflicting changes need resolution. No textual conflict does not guarantee correct behavior.
- Merge using approved team strategy (merge commit / squash / rebase). Do not bypass checks.

## 6. Bring latest main into an existing feature (reference — practice pending)

Prerequisites: correct feature checked out, clean working tree, fetch latest remote state. Choose ONE method per team policy.

### A. Merge (safe default for shared feature branches)

```powershell
git switch feature/new-feature-name
git status
git fetch origin
git merge origin/main
```

If successful, test then `git push`. This preserves existing commit history. Local main need not be updated first because origin/main was fetched.

### B. Rebase (rewrites feature commits)

```powershell
git switch feature/new-feature-name
git status
git fetch origin
git rebase origin/main
```

Test after success. For unpublished commits, normal push; for already published rewritten commits, only with team approval on your own feature branch: `git push --force-with-lease`. Never force-push main or rewrite shared history without coordination. Fetch/lease is not a substitute for coordination.

## 7. Resolve conflicts (reference — practice pending)

```powershell
git status
git diff --name-only --diff-filter=U
```

Open conflicted files in VS Code. Review both changes, resolve markers, save and test. Do not blindly accept one side; consult the other developer if business intent is unclear.

For a merge:

```powershell
git add path/to/file
git merge --continue
```

Or cancel an in-progress merge: `git merge --abort`.

For a rebase:

```powershell
git add path/to/file
git rebase --continue
```

Repeat for further conflicts. Or cancel: `git rebase --abort`.

After completion, run tests and push using the appropriate method in section 6.

## 8. Complete task after PR merge

Confirm PR merged and issue closed on GitHub. Ensure clean working tree.

```powershell
git switch main
git pull --ff-only
git log --oneline -1
git branch -d feature/new-feature-name
git push origin --delete feature/new-feature-name
git fetch --prune origin
git branch -a
```

- Skip remote deletion if GitHub already deleted it.
- Squash/rebase merges can make `branch -d` refuse; independently verify all intended changes are merged before considering `branch -D`.
- Do not delete a branch still needed by someone else.

## 9. Inspect / troubleshoot

| Command | Purpose |
|---|---|
| `git status` | Working tree, branch, conflicts |
| `git branch --show-current` | Active branch |
| `git remote -v` | Remote URLs |
| `git remote show origin` | Remote details and tracking |
| `git log --graph --oneline --all --decorate` | Branch history |
| `git show HEAD` | Latest commit details |
| `git blame path/to/file` | Last commit per line |
| `git reflog` | Local reference movement / recovery |
| `git ls-files` | Tracked files |
| `git check-ignore -v path/to/file` | Why an untracked file is ignored |
| `git help merge` | Command documentation |

No upstream: `git push -u origin feature/new-feature-name` (first publication). Existing remote branch: fetch, then `git branch --set-upstream-to=origin/feature/new-feature-name` while on feature.

Push rejected: fetch, inspect ahead/behind; integrate remote work safely; do not force-push as a default.

## 10. Temporary work / undo (reference — practice pending)

| Command | Purpose / warning |
|---|---|
| `git stash push -u -m "WIP"` | Temporarily save tracked and untracked work |
| `git stash list` | List stashes |
| `git stash apply` | Restore latest stash; keep backup |
| `git stash pop` | Restore and drop stash on success |
| `git restore --staged path/to/file` | Unstage; keep working changes |
| `git restore path/to/file` | DISCARD unstaged tracked changes |
| `git commit --amend` | Edit last unpublished commit; rewrites history |
| `git revert COMMIT_ID` | New commit reversing a selected commit; use PR on protected main |
| `git branch -d branch-name` | Safe local branch deletion |
| `git branch -D branch-name` | FORCE deletion; risk of losing work |
| `git clean -nd` | Preview untracked file/directory cleanup |
| `git reset --hard` | DESTRUCTIVE: discard tracked working/staged changes; avoid casually |

Do not execute undo commands as a sequence. Inspect first; preserve work before destructive actions. If credentials were committed, revoke/rotate immediately and follow incident procedure; deletion alone is insufficient.

## 11. Python / VS Code daily basics

```powershell
code .
python --version
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python main.py
python -m pip list
deactivate
```

Create venv once; activate when needed. If PowerShell blocks activation, use `.\.venv\Scripts\python.exe` directly rather than weakening machine-wide policy. Update dependency manifest intentionally; inspect changes. Run project-specific tests before commit.

## 12. Quick mental checklist

Issue → clean main → pull → feature → develop/test → diff → stage → commit → push → PR → checks/review → merge → pull main → cleanup.

Before any Git command: which repository? which branch? clean working tree? which upstream? does this command change files, history or remote state?

---
Next additions after practical training: GitHub Actions, Bandit/SAST, SCA, DAST, integrations, Red Agent.
