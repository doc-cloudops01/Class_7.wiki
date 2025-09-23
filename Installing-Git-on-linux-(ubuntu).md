This section is to help those install git on their system. This will be a necessary tool for doing homework and projects. 
>[!NOTE] 
> To install git on your system you need to bring up a command prompt/terminal. 
> Once this is done you need to type in these commands:




Step 1: Update your package index
```
sudo apt update
```

Step 2: Install Git
```
sudo apt install git -y
```
Step 3: Verify installation

```
git --version
```
You should see something like:

```
git version 2.xx.x
```

Step 4: Configure Git (important!)

Set your identity for commits:
```
git config --global user.name "Your username"
git config --global user.email "you@example.com"
```

If all is done correctly, you have successfully installed git on your system. 