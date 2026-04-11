---
description: Initialize a git repo, commit all files, and create a GitHub repository
model: haiku
---

Create a GitHub repository for the current directory using the following steps:

## 1. Ask for parameters

- **Repo name** (optional) — defaults to the current directory name
- **Visibility** (optional) — `public` or `private`, default: `public`
- **Description** (optional)

## 2. Check preconditions

- If `.git/` already exists, skip `git init` and just check for uncommitted changes
- Check the repo name doesn't already exist: `gh repo view <username>/<repo-name> 2>&1`
- Get the authenticated username: `gh api user --jq '.login'`

## 3. Initialize and commit (if no git repo yet)

```bash
git init
git add .
git commit -m "feat: initial commit"
```

If `.git/` already exists but has uncommitted changes, ask the user if they want to commit them first.

## 4. Create GitHub repo and push

```bash
gh repo create <username>/<repo-name> --<visibility> [--description "<description>"] --source . --push
```

## 5. Confirm completion

Report the GitHub repo URL.
