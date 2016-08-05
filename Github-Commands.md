### CONFIGURE TOOLING
Sets the name you want atached to your commit transactions
```
git config --global user.name "[name]"
```
Sets the email you want atached to your commit transactions
```
git config --global user.email "[email address]"
```
Enables helpful colorization of command line output
```
git config --global color.ui auto
```

### CREATE REPOSITORIES
Creates a new local repository with the specified name
```
git init [project-name]
```
Downloads a project and its entire version history
```
git clone [url]
```

### MAKE CHANGES
Lists all new or modified files to be commited
```
git status
```
Shows file differences not yet staged
```
git diff
```
Snapshots the file in preparation for versioning
```
git add [file]
```
Shows file differences between staging and the last file version
```
git diff --staged
```
Unstages the file, but preserve its contents
```
git reset [file]
```
Records file snapshots permanently in version history
```
git commit -m "[descriptive message]"
```

### GROUP CHANGES
Lists all local branches in the current repository
```
git branch
```
Creates a new branch
```
git branch [branch-name]
```
Switches to the specified branch and updates the working directory
```
git checkout [branch-name]
```
Combines the specified branch’s history into the current branch
```
git merge [branch]
```
Deletes the specified branch
```
git branch -d [branch-name]
```
