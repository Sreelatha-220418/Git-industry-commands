git config --global user.name
syntax:git config --global user.name "your name"
purpose:Sets the username used for all Git commits on the system.
Example:git config --global user.name "Sreelatha-220418"
screenshot:![alt text](image.png)
command:git config --global user.email
syntax:git config --global user.email "email@example.com"
purpose:Sets the email address used for Git commits.
Example:git config --global user.email "n220418@rguktn.ac.in"
Screenshot:![alt text](image-1.png)
command:git config --list
syntax:git config --list
purpose:Displays all Git configuration settings.
Example:git config --list
Screenshot:![alt text](image-2.png)
command:git config --unset
syntax:git config --unset user.name
purpose:Removes a Git configuration value.
Example:git config --unset user.name
Screenshot:![alt text](image-3.png)

command:git init
syntax:git init
purpose:Creates a new Git repository.
Example:git init myproject
Screenshoot:![alt text](image-4.png)

command:git clone --branch
syntax:git clone <repository-url>
purpose:Copies an existing repository from GitHub.
Example:git clone --branch main https://github.com/sreelatha-220418/WT.git
Screenshot:![alt text](image-5.png)

command:git clone --branch
syntax:git clone --branch <branch-name> <repository-url>
purpose:Clones a specific branch.
Example:git clone --branch main https://github.com/sreelatha-220418/WT.git
Screenshot:![alt text](image-6.png)

command:git clone --depth
syntax:git clone --depth 1 <repository-url>
purpose:Clones repository with limited commit history.
Example:git clone --depth 1 https://github.com/sreelatha-220418/WT.git
Screenshot:![alt text](image-7.png)

command:git status
syntax:git status
purpose:Shows the current state of repository.
Example:git status
Screenshot:![alt text](image-8.png)

command:git log
syntax:git log
purpose:Shows commit history.
Example:git log
Screenshot:![alt text](image-9.png)

command:git log --oneline
syntax:git log --oneline
purpose:Displays commits in a short format.
Example:git log --oneline
Screenshot:![alt text](image-11.png)

command:git log --graph
syntax:git log --graph 
purpose:Displays the commit history in a graphical tree format in the terminal. It helps visualize branching and merging history.
Example:git log --graph --oneline --all
Screenshot:![alt text](image-13.png)

command:git show
syntax:git show <commit-id>
purpose:
Example:git show 7f3a21a
Screenshot:![alt text](image-14.png)

command:git diff
syntax:git diff
purpose:Shows changes between commits or files.
Example:git diff
Screenshot:![alt text](image-15.png)

command:git diff --staged
syntax:git diff --staged
purpose:Shows the difference between staged changes and the last commit. It displays what will be included in the next commit.
Example:git add index.html
git diff --staged
Screenshot:![alt text](image-17.png)

command:git blame
syntax:git blame <file-name>
purpose:Shows who last modified each line of a file, along with the commit ID and date.
Example:git blame index.html
Screenshot:![alt text](image-18.png)

command:git reflog
syntax:git reflog
purpose:Shows a log of all actions performed in the repository, including commits, resets, and branch changes.
Example:git reflog
Screenshot:![alt text](image-19.png)

command:git shortlog
syntax:git shortlog
purpose:Displays a summary of commits grouped by author.
Example:git shortlog
Screenshot:![alt text](image-20.png)

command:
syntax:
purpose:
Example:
Screenshot:
