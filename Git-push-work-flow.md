This is a  step-by-step guide for the initial Git workflow to push a file to a GitHub repository from the command line.

**Step 1: Open your terminal**

* Windows: Git Bash

* Linux/macOS: Terminal

**Step 2: Navigate to your project folder**
```
cd /path/to/your/project
```

If the folder doesn’t exist yet:
```
mkdir my-project
cd my-project
```
**Step 3: Initialize Git (if not already a repo)**
```
git init
```
* This creates a .git folder in your directory to track changes.

**Step 4: Add your file**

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
**Step 5: Commit your changes**
```
git commit -m "Initial commit"
```
* -m lets you write a commit message in quotes.

**Step 6: Link your local repo to GitHub**
* Copy the repository URL from GitHub: either **HTTPS** or **SSH**.

**HTTPS example**:
```
git remote add origin https://github.com/username/repo-name.git
```

**SSH example**:
```
git remote add origin git@github.com:username/repo-name.git
```
Verify the remote:
```
git remote -v
```
Output should show your GitHub URL.

**Step 7: Push your commit to GitHub**
```
git branch -M main   # Rename default branch to 'main' if needed
git push -u origin main
```
**Step 8: Confirm**
* Go to your GitHub repository in a browser.

* You should see example.txt there with your commit message.


**Workflow summary**:

```
cd /path/to/project
git init
git add example.txt
git commit -m "Initial commit"
git remote add origin <GitHub-URL>
git branch -M main
git push -u origin main
```
>[!TIP]
>Tips for your workflow:

1.Always check the status before committing:
```
git status
```
2. Use git log to see commit history:
```
git log --oneline
```
3. After initial push, you can just do:
```
git add .
git commit -m "Update message"
git push
```