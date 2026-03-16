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