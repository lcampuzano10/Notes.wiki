# 🌿 Git Commands Reference

Covers repository setup, branching, committing, pushing, tagging, and SSH security.

> 📖 Official docs: https://docs.microsoft.com/en-us/azure/devops/repos/git/share-your-code-in-git-cmdline

---

## Initial Setup

```bash
# Navigate to the target directory
cd "path/to/parent-folder"

# Create a new project folder and initialise git
mkdir my-project
cd my-project
git init .

# Generate a .gitignore for .NET projects
dotnet new gitignore

# Connect to a remote repository
git remote add origin "https://github.com/username/repo.git"
```

---

## Daily Workflow

```bash
# 1. Fetch all remote changes
git fetch --all

# 2. Pull the latest from main
git pull origin main

# 3. Create and switch to a feature branch
git checkout -b feature/my-feature

# 4. Stage all changes
git add .
# OR stage specific files:
git add src/MyFile.cs tests/MyFileTests.cs

# 5. Commit with a Conventional Commit message
git commit -m "feat(books): add pagination to GetBooksList"

# 6. Push the branch and set upstream tracking
git push -u origin feature/my-feature
```

---

## Commit Message Convention

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short description>

Types: feat | fix | docs | style | refactor | test | chore
```

**Examples:**

```
feat(api): add retry logic to BookService
fix(efcore): resolve migration assembly path
docs(wiki): add Docker CLI reference page
refactor(endpoints): extract handlers to static methods
```

---

## Branching

```bash
# List local branches
git branch

# List remote branches
git branch -r

# List all (local + remote)
git branch -a

# Check the current branch
git branch --show-current

# Switch to an existing branch
git checkout <branch-name>

# Create a branch from another branch
git checkout -b new-branch existing-branch

# Rename master to main
git branch -m master main

# Merge a branch into current
git merge feature/my-feature

# Delete a local branch
git branch -d feature/my-feature

# Delete the remote branch
git push origin --delete feature/my-feature
```

---

## Remote Management

```bash
# Update the remote URL
git remote set-url origin "https://new-url/repo.git"

# Add a PAT (Personal Access Token) to the URL
git remote set-url origin "https://<token>@github.com/username/repo.git"
```

---

## History and Status

```bash
# View commit history
git log

# Show uncommitted changes (diff)
git diff

# Show diff between two branches
git diff main..feature/my-branch

# Show all staged/unstaged file statuses
git status
```

---

## Undoing Changes

```bash
# Unstage all staged files (keeps changes in working directory)
git reset

# Unstage a specific file
git reset <file>

# Undo the last commit (keeps changes in working directory)
git reset HEAD~1

# Undo to a specific commit (keeps changes)
git reset <commit-hash>

# Undo to a specific commit (DISCARDS all changes — destructive)
git reset --hard <commit-hash>
```

---

## Tagging

```bash
# Create an annotated tag
git tag -a v1.0.0 -m "Initial release"

# Push all tags to remote
git push origin --tags
```

---

## Troubleshooting

```bash
# Fix .gitignore not working (clear cache and re-add)
git rm -rf --cached .
git add .
git commit -m "chore: refresh .gitignore"

# Fix unrelated histories error when merging
git pull origin main --allow-unrelated-histories

# Fix author identity on last commit
git config --global --edit
git commit --amend --reset-author
```

---

## Security — SSH for GitHub

📖 Full guide: https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh

```bash
# Generate a new SSH key
ssh-keygen -t ed25519 -C "your_email@example.com"

# Add the key to the SSH agent
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# Copy the public key and add it to GitHub (Settings → SSH Keys)
cat ~/.ssh/id_ed25519.pub
```

---

## Git Cheat Sheet

> Add your cheat sheet image to the `images/` folder:
```markdown
![Git Cheat Sheet](images/git-cheatsheet.png)
```

---

**← [Docker CLI](Docker-CLI)** | **[Issues & Fixes →](Issues-And-Fixes)**


<!-- ### Git Commands Steps

[Git Commands](https://docs.microsoft.com/en-us/azure/devops/repos/git/share-your-code-in-git-cmdline?view=azure-devops)

1. Go to the location where you want your repo to be
   `cd "Path"`

2. Create a local folder
   `mkdir "folderName"`

3. Create a Git Repo on you machine
   `git init .`

4. Create a gitignore using dotnet cli
   `dotnet new gitignore`

5. Connect your local repo to your Git Repo
   `git remote add origin "URL PAth from DevOps"`

6. Optional
   1. Create Token or see if I can use the one below: [Follow this link](https://stackoverflow.com/questions/68788998/authentication-was-removed-please-use-a-personal-access-token-instead)
   2. If already create the Repo in Azure DevOps, Add token to the repo
      `git remote set-url origin https://@github.com/username/directory-name.git`

7. Check changes on master or current branch
   `git fetch --all`

8. Bring changes to the master or branch
    `git pull "URL PATH" main` (branch (master or main))

9.  If need to change the master name to main or another
    `git branch -m master main` `git switch -c`

10. Create new branch from an existing branch
    `git checkout -b "new branch" "old branch"`

11. Add all your files before commit your Code into the local git repo
    `git add .` OR `git add --all`

12. Then Commit with a message
    `git commit -m "MessageOnCommit"`

13. Push your Code
    `git push --set-upstream origin main` (or other branch) **OR**

    `git push -u origin main` (-u shortcut for upstream) **OR**

    `git push -u origin --all`

14. To Update remote url
    `git remote set-url origin "new.git.url/here"`

### Notes:

* To Clone a project
  `git clone "URL"`
* Show Status of All files created, updated, deleted but haven't save in a commit yet
  `git status`

* To See the History of commits
  `git log`

* Check the branch I'm in
   `git branch`

* Check remote branches
   `git branch -r`

* Check all local and remote branches
  `git branch -a`

* To Go into a branch
  `git checkout "branch name"`

* When gitignore fails
  `git rm -rf --cached .` `git add .`

    * Do the Commit and Push Again
* When there is a problem with histories with main or other banch
  `git pull "URL" main --allow-unrelated-histories`

* To Check uncommitted changes
  `git diff`

* See Difference between branches
  `git diff master..(otherBranch)`

* Create Tag
  `git tag -a -m "Commit message"`

* Create Tag with Version
  `git tag -a v.0.0.2 -m "Commit message"`

* Add Tag to Repo
  `git push origin --tags`

* To Add files to the commit before commit
  `git add "FileName"`
    * EX: `git add BlazorStandardTutorial/EmployeeManagement.Web/Pages/EditEmployeeBase.cs BaySoftWeb/Models/ViewModels/RegisterViewModel.cs`
    *
* To Change the author of the commit
  `git config --global --edit`

  * After doing this, you may fix the identity used for this commit with
  `git commit --amend --reset-author`

* To Show current branch without going to VS or any application
  `git branch --show-current`

* To Merge Locally go back to Main or Master branch
  `git merge`

* To Delete a branch
  `git branch -d "name of the branch"` then
  `git push origin --delete master`

* To Undo a Staged file ready for commit
  `git reset` OR `git reset`

* To undo a Commit (this code will go back one step befor commit)
  `git reset HEAD~1`

* To undo an specific commit but without the hash code
  `git reset`

* To undo an specific commit but with the hash code and delete the changes
  `git reset --hard`

* [Change branch name]( https://www.git-tower.com/learn/git/faq/git-rename-master-to-main/)

### Security for Github [Documentation]( https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh)

1. ddd

### Git CheatSheet Image
![CheatSheet](Images/Gitcheatsheetdark.png) -->