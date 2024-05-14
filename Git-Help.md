## Git commands:

- First commit

        git init
        git add .
        git commit -am "First commit"
        // Get the README and .gitignore files
        git remote add origin git@github.com:your_github_user/myapplication.git
        // Send the entire application to Github
        git pull origin master
        git push origin master

### Remote repository:

- Show `origin` repository:

        git remote -v

- View pc ssh key for copy to github:

        cat ~/.ssh/id_rsa.pub

- Clone repo from github:

        git clone https://github.com/...somerepo.git path/to/local/folder
        git clone https://github.com/...somerepo.git // clone to current folder

- Link local repository with empty repo on github:

        git remote add origin git@github.com:AndreiRadchenko/RF-Gate.git

- Substitute `origin` repository with `<url>`:

        git remote set-url origin <url>

- **Fetch** all changes from remote to local:

        git fetch

- **Pull**: fetch + merge from remote to the current local branch :

        git pull

- **Push** new branch to the github:

        git push origin feat/new-feature
        git push -u origin feat/new-feature //set upstream branch

- **Delete** branch on the remote repo:

        git push origin --delete branch/to-delete

- Create a new repository on the command line

        echo "# WebMicGain" >> README.md
        git init
        git add README.md
        git commit -m "first commit"
        git remote add origin git@github.com:AndreiRadchenko/WebMicGain.git
        git push -u origin master

### Git local folder

- Add files and folders to local git:

        git add FreeRTOS/*
        git add readme.md
        git add . //add changes in all files

- View files under git:

        git ls-files

- View current changes from last commit:

        git status
        git diff

- Show branches:

        git branch    // local branches
        git branch -r // remote branches
        git branch -a // all branches

- Show commit history

        git log
        git log --pretty=oneline
        git log --oneline
        git log master

- Commit changes to current branch:

        git commit -a -m "fix: change max load to 3A"

- Apply changes to existed commit

        git commit --amend

- **Create new branch** and switch to this branch:

        git checkout -b current_sensors

- Switch to branch <current_sensors>:

        git checkout current_sensors

- Delete local branch:

        git branch -d branch/name

- **Merge** `branch_name` into current local branch

        git merge branch_name
        git merge origin/branch_name

- Rename current branch:

        git branch -m new/branch-name

- Revert particular commit changes and create new commit. (adds a new commit that undoes its changes. )

        git revert b1c2345

- Reset to previous commit without saving changes:

        git reset --hard HEAD~1

- Reset to 2 commit with saving changes (you can create new commit with staged changes):

        git reset --soft HEAD~2
        git reset --soft b1c2345

### Git stash

### Git cherry-pick

### Github authenticate setup
