### What is git?

Git is the most commonly used version control system. Git tracks the changes you make to files, so you have a record of what has been done, and you can revert to specific versions should you ever need to.

 Git also makes collaboration easier, allowing changes by multiple people to all be merged into one source. 
![image](https://user-images.githubusercontent.com/128334064/235577383-bebfdf7d-a3d1-4926-9a77-c2b1a1cded26.png)


While we actively use two repositories. 

Local repository: The local repository is present on our computer and consists of all the files and folders. This Repository is used to make changes locally, review history, and commit when offline.

Remote repository: The remote repository refers to the server repository that may be present anywhere. This repository is used by all the team members to exchange the changes made.

### git clone
The git clone command is used to create a local working copy of an existing remote repository.

The command downloads the remote repository to the computer.

git clone <url>
 
![image](https://user-images.githubusercontent.com/128334064/235577469-8da26a57-3011-4079-adb7-597b4878859b.png)

### git branch

The git branch command is used to determine what branch the local repository is on.

The command is used for adding and deleting a branch.

* Create a new branch : git branch <branch_name>

* List all remote or local branches  :  git branch -a

*  Delete a branch : git branch -d <branch_name>

### git checkout

The git checkout command is used to switch between branches, whenever the work is to be started on a different branch.

* Checkout an existing branch : git checkout <branch_name>

* create a new branch with checkout both can be done in one go : git checkout -b <new_branch>
![image](https://user-images.githubusercontent.com/128334064/235579555-680c2942-ee01-4a14-b0a0-7c4bb70e37c7.png)

### git status

The git status command tells the current state of the repository.

The command gives the current working branch. If the files are in the staging area, but not committed, it will be shown by the git status. 

Also, if there are no changes, it will show the message no changes to commit, working directory clean.

![image](https://user-images.githubusercontent.com/128334064/235586022-68bd523f-ca07-4d8e-8112-29744777057a.png)

### git push
The command  is used to transfer the commits or pushing the content from the local repository to the remote repository.

The command is used after a local repository has been modified, and the modifications are to be shared with the remote teammates.

### git pull
The cmd is used to fetch and merge changes from the remote repository to the local repository.

The command "git pull origin master" copies all the files from the master branch of the remote repository to the local repository.

![image](https://user-images.githubusercontent.com/128334064/235590017-5e3bbd2e-8950-43eb-bd54-882cdc38fcbc.png)

### git add
Add command is used after checking the status of the files, to add those files to the staging area.
Before running the commit command, "git add" is used to add any new or modified files.
