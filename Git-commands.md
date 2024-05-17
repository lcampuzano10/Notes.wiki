Git Commands
https://docs.microsoft.com/en-us/azure/devops/repos/git/share-your-code-in-git-cmdline?view=azure-devops

STEPS:
1.Go to the location where you want to repo be
cd "Path"

2.Create a local folder
mkdir "folderName"

3.Create a Git Repo on you machine
git init .

3.1.Create a gitignore using dotnet cli
dotnet new gitignore

4. Connect your local repo to your Git Repo
git remote add origin "URL PAth from DevOps"

4.1 Create Token or see if can use the one below: Follow this link
https://stackoverflow.com/questions/68788998/authentication-was-removed-please-use-a-personal-access-token-instead

4.2 Add token to the repo
git remote set-url origin https://<token>@github.com/username/directory-name.git

5. If already create the Repo in Azure DevOps
5.1  Check changes on master or branch
git fetch --all

5.2 Bring changes to the master or branch
git pull "URL PATH" main (branch (master or main))

5.3 Change branch name from master to main
git branch -m master main
git switch -c "<Name of the Branch>"

6. Create new branch from an existing branch
git checkout -b "new branch" "old branch"

7. Commit your Code into the local git repo
git add . ; git add --all
git commit -m "MessageOnCommit"

8. Push your Code
git push --set-upstream origin main  (or other branch)
OR 
git push -u origin main (-u shortcut for upstream)
OR
git push -u origin --all

9. Update remote url
git remote set-url origin new.git.url/here


NOTES:
* To add All files and exclude certain files or folder (directory) see this link and test which one is better for you:
- https://stackoverflow.com/questions/4475457/add-all-files-to-a-commit-except-a-single-file

* Show Status of All files created, updated, deleted but haven't save in a commit yet
- git status 

* Connect your local repo to your Git Repo
- git remote add origin "URL PAth from DevOps"

* Check the branch I'm in
- git branch

* Check remote branches
- git branch -r

* Check all local and remote branches
- git branch -a

* To Go into a branch
- git checkout "branch name"

* To Create new branch from an existing branch
- git checkout -b "new branch" "old branch"

* When gitigonre fails
- git rm -rf --cached .
- git add .
- Do the Commit and Push Again

* When there is a problem with histories
-  git pull "URL" main (or other banch) --allow-unrelated-histories

* To Change branch name from master to main (or from any name to any name)
- git branch -m master main

*To Check uncommitted changes
- git diff

* To Check changes on master or branch
- git fetch --all

* To Bring changes to the master or branch
- git pull

* To Add files to the commit before commit
- git add "FileName"
git add BlazorStandardTutorial/EmployeeManagement.Web/Pages/EditEmployeeBase.cs
BaySoftWeb/Models/ViewModels/RegisterViewModel.cs

* To Commit your changes on your new branch or any branch
- git commit -a -m "Message On Commit"

*To Change the author of the commit
- git config --global --edit

* After doing this, you may fix the identity used for this commit with
- git commit --amend --reset-author

* Push your Code
- git push

* To Show current branch without going to VS or any application
- git branch --show-current

* To Clone a project
- git clone "URL"

* To Delete a branch
git branch -d "name of the branch"
git push origin --delete master

* See Difference between branches
- git diff master..(otherBranch)

* To See the History of commits
- git log

* To Merge Locally
- go back to Main or Master branch
- git merge <branch with changes>

* To Delete Branch
- git branch -d <name of branch>

* To Undo a Staged file ready for commit
- git reset OR git reset <fileName>

* To undo a Commit (this code will go back one step befor commit)
- git reset HEAD~1

* To undo an specific commit but with the hash code
- git reset <hashcode>

* To undo an specific commit but with the hash code and delete the changes
- git reset --hard <hashcode>

* Create Tag
git tag -a <version> -m "Commit message"
git tag -a v.0.0.2 -m "Commit message"

* Add Tag to Repo
git push origin --tags

* LINKS:
- Change branch name: https://www.git-tower.com/learn/git/faq/git-rename-master-to-main/

/////////////////////////
SECURITY for github (git bash prefered) Steps: https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh
* To Create a SSH Key to push and more for github
- ssh-keygen -t ed25519 (any name???) -C "email@email.com"
- add name and location to be save
- add phrasekey (important)

* To Check the agent is active
- eval  `ssh-agent -s`

* To Add the SSH Key to the agent
- ssh-add ~/.ssh/fileName 

* Verified Connection to Github
- ssh -T git@github.com
- Double check the RDA fingerprint from Github (https://docs.github.com/en/github/authenticating-to-github/githubs-ssh-key-fingerprints)

* Copy the key to github 