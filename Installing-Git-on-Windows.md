This section is to help those install git on their system. This will be a necessary tool for doing homework and projects.
>[!NOTE]
>If you have gitbash installed on your system, you can skip these steps and go to the linux install [here](https://github.com/doc-cloudops01/Class_7/wiki/Installing-Git-on-linux-(ubuntu)).


Step 1: Download Git for Windows
* To install git on your system you need to Open your browser and go to the official [Git](https://github.com/) site:
* The download should start automatically.
* Save the ***.exe*** installer to your computer.

Step 2: Run the Installer

Double-click the downloaded ***.exe*** file and go through the setup wizard. Here are the recommended options for GitHub use:

> i. **Select Components**

> * >   Leave all defaults checked (Git Bash, Git GUI, additional icons).

> * >   Click ***Next***.

> ii. **Choosing the default editor**
> * > If you use VS Code, select “Use Visual Studio Code as Git’s default editor”.

> * > Otherwise, default is Vim — acceptable if you’re comfortable.

> * > Click ***Next***.

> iii. **Adjusting your PATH environment**

> * > Select: “Git from the command line and also from 3rd-party software” (recommended).

> * > This ensures you can run Git from Git Bash, PowerShell, or Command Prompt.

> * > Click ***Next***.

> iv. **HTTPS transport backend**

> * > Keep OpenSSL.

> * > Click ***Next***.

> v. **Line ending conversions**

> * > Select: “Checkout Windows-style, commit Unix-style line endings” (recommended for cross-platform projects).

> * > Click ***Next***.

> vi. **Terminal emulator**

> * > Keep Use MinTTY (the default terminal of MSYS2).

> * > Click ***Next***.

> vii. **Extra options**

> * > Enable file system caching and Git credential manager (recommended).

> * > Click ***Next***, then Install.


Step 3: Verify Installation
1. Open Git Bash
2. Run:

```
git --version

```

You should see something like:

```
git version 2.xx.x.windows.x
```

Step 4: Configure Git for GitHub
Set your identity (name and email) for commits:

```
git config --global user.name "Your username"
git config --global user.email "you@example.com"
```

If all is done correctly you have successfully installed git. 