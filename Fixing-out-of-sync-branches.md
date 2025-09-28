> [!IMPORTANT] 
> When your local branch is behind the remote branch, Git won’t let you push because you’d overwrite changes on GitHub. You need to sync your local with the remote before pushing.

## What to do: 
1. Fetch the latest from the remote repo. 

```
git fetch origin
```
This updates your local knowledge of what's on Github without touching your working flies. 

2. Merge or rebase (choose ONE workflow)

Option A: Merge (safer, but adds merge commits)

```
git pull origin main

```
- This pulls remote changes into your local branch. 
- If conflicts appear, Git will prompt you to resolve them before committing. 

Option B: Rebase (cleaner history)

```
git pull --rebase origin main

```
- This puts your changes "on top" of what's already in the remote branch. 
- Cleaner commit history but you'll have to resolve conflicts in sequence. 

3. Push your changes

Once conflicts are resolved and commits are synced:

```
git push origin your-branch

```
> [!CAUTION]
> Common Pitfalls
- **Accidentally overwriting remote history** → Don't use **git push --force** unless you ***know***  you want to overwrite remote commits (usually only safe if it's your own feature branch, never **main**.)

- **Wrong branch** → Always double-check with **git branch** or  **git status** to make sure you're on the right branch before pulling/pushing. 