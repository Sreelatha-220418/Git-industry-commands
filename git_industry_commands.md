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
Screenshot:

