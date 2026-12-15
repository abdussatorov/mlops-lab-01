
## Deployment
Install the dependencies listed in requirements.txt before deployment.

Test du workflow CI sur une branche feature.

## Lab 2: Source code management with Git

Steps completed in this repository:

1. **Init**: `git init -b main`, checked for the `.git` folder
2. **.gitignore**: excluded `venv_mlops/`, `.env`, `logs/`, `models/`, `data/` (models and data will be handled by DVC later)
3. **First commit and history**: `git add`, `git commit`, `git log --oneline`
4. **Working directory, staging area, diffs**: `git status`, `git diff`, `git diff --staged`
5. **GitFlow**: `main`, `develop`, `feature/*` branches
6. **Merge conflict**: resolved the F1 gate conflict in `training_gate.txt`
7. **Undoing changes**: `git reset` (branch `practice/reset`) and `git revert` (branch `practice/revert`)
8. **Release**: `release/1.2.0` with tags `v1.2.0-beta.1`, `v1.2.0-beta.2`, `v1.2.0-rc.1`, `v1.2.0`
9. **Hotfix**: `hotfix/1.2.1` merged into `main` and `develop`, tagged `v1.2.1`
