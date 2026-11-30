# Week 7 — GitHub Fundamentals

## 1. GitHub Features

- **README.md:** Main documentation file displayed on the repository page.
- **Wiki:** Detailed documentation organized into multiple pages.
- **GitHub Pages:** Publishes a website from a GitHub repository.
- **Releases:** Publishes specific software versions, usually associated with tags.
- **GitHub Projects:** Organizes and tracks project tasks using boards.

## 2. Authentication

- GitHub does not accept normal account passwords for Git HTTPS authentication.
- **PAT (Personal Access Token):** Used to authenticate Git operations.
- Use limited permissions and an expiration date.
- Never publish or share your PAT.
- A verified university email can be added as a secondary GitHub email.

## 3. .gitignore

- `.gitignore` specifies untracked files and directories Git should ignore.
- Common examples: `.env`, API keys, passwords, logs, and dependency folders.
- `.gitignore` does not automatically stop tracking files already committed.

Example:

```gitignore
.env
.env.*
*.log
node_modules/
```

## 4. Local and Remote Repositories

- **Local repository:** Git repository on your computer.
- **Remote repository:** Repository hosted on GitHub or another server.

Add a remote:

```bash
git remote add origin URL
```

Verify remotes:

```bash
git remote -v
```

Upload commits:

```bash
git push origin main
```

Download and integrate remote changes:

```bash
git pull origin main
```

## 5. Fetch, Merge, and Pull

- `git fetch`: Downloads remote changes without integrating them into the current branch.
- `git merge`: Integrates changes from another branch.
- `git pull`: Fetches and then integrates remote changes.

```bash
git fetch origin
git merge origin/main
```

## 6. Branching Workflow

A branch allows developers to work independently on features or fixes.

Create and switch to a branch:

```bash
git switch -c feature/discount-coupon
```

Typical workflow:

1. Switch to main.
2. Pull the latest changes.
3. Create a feature branch.
4. Make changes and commit.
5. Push the feature branch.
6. Open a Pull Request.
7. Review and merge into main.

```bash
git switch main
git pull origin main
git switch -c feature/discount-coupon
git add .
git commit -m "Add discount coupon"
git push -u origin feature/discount-coupon
```

## 7. Branch Types

- **Production branch:** Stable code used by users.
- **Development branch:** Used for ongoing development.
- **Patching branch:** Used to fix bugs or existing problems.

## 8. HEAD

- HEAD indicates the current checkout position.
- Usually, HEAD points to the currently checked-out branch.
- The branch points to its latest commit.
- Detached HEAD means HEAD points directly to a commit instead of a branch.

Useful commands:

```bash
git status
git branch --show-current
git log --oneline --decorate
```

## Important Distinctions

| Term | Meaning |
|---|---|
| Git | Distributed version control system |
| GitHub | Hosting and collaboration platform |
| Remote | Connection to another repository |
| Origin | Conventional remote name |
| Push | Upload local commits |
| Fetch | Download remote changes |
| Pull | Fetch and integrate |
| Branch | Independent line of development |
| Pull Request | Request to review and merge changes |
| HEAD | Current checkout position |
