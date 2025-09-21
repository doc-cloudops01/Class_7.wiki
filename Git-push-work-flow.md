This is a  step-by-step guide for the initial Git workflow to push a file to a GitHub repository from the command line.

Step 1: Open your terminal

* Windows: Git Bash

* Linux/macOS: Terminal

Step 2: Navigate to your project folder
```
cd /path/to/your/project
```

If the folder doesn’t exist yet:
```
mkdir my-project
cd my-project
```
Step 3: Initialize Git (if not already a repo)
```
git init
```
* This creates a .git folder in your directory to track changes.

Step 4: Add your file

* Create a file or use an existing one:
```
echo "Hello, GitHub!" > example.txt
```
* Stage it for commit:
```
git add example.txt
```
* You can add all files in the folder with:
```
git add .
```
Step 5: Commit your changes
```
git commit -m "Initial commit"
```
* -m lets you write a commit message in quotes.

Step 6: Link your local repo to GitHub
* Copy the repository URL from GitHub: either HTTPS or SSH.

HTTPS example:
```git remote add origin https://github.com/username/repo-name.git
