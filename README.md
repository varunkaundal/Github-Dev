# Github-Dev

**Github Development commands**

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

<!-- This comment is hidden when the Markdown file renders on GitHub 

Important rules to remember
Situation       	What to remember
git pull           on main	Synchronizes with main's upstream.
git pull           on feature	Synchronizes with the feature's upstream.
Another developer updates main	    Your feature branch does not automatically receive those changes.
Feature branch is behind main      	You can still create a PR.
Conflicting changes	           Must be resolved before merging.
Feature branch becomes outdated	     No need to delete or recreate it.
git fetch origin	        Does not modify your working files.

-->
