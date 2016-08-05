[Configure Tooling](https://github.com/middle-guys/iflight/wiki/Github-Commands#configure-tooling): Configure user information for all local repositories

[Create Repositories](https://github.com/middle-guys/iflight/wiki/Github-Commands#create-repositories): Start a new repository or obtain one from an existing URL

[Make Changes](https://github.com/middle-guys/iflight/wiki/Github-Commands#make-changes): Review edits and craf a commit transaction

[Group Changes](https://github.com/middle-guys/iflight/wiki/Github-Commands#group-changes): Name a series of commits and combine completed efforts

[Refactor Filenames](https://github.com/middle-guys/iflight/wiki/Github-Commands#refactor-filenames): Relocate and remove versioned files

[Save Fragments](https://github.com/middle-guys/iflight/wiki/Github-Commands#save-fragments): Shelve and restore incomplete changes

[Review History](https://github.com/middle-guys/iflight/wiki/Github-Commands#review-history): Browse and inspect the evolution of project files

[Redo Commits](https://github.com/middle-guys/iflight/wiki/Github-Commands#redo-commits): Erase mistakes and craf replacement history

[Synchronize Changes](https://github.com/middle-guys/iflight/wiki/Github-Commands#synchronize-changes): Register a repository bookmark and exchange version history
 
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

### REFACTOR FILENAMES
Deletes the file from the working directory and stages the deletion
```
git rm [file]
```
Removes the file from version control but preserves the file locally
```
git rm --cached [file]
```
Changes the file name and prepares it for commit
```
git mv [file-original] [file-renamed]
```

### SAVE FRAGMENTS
Temporarily stores all modified tracked files
```
git stash
```
Lists all stashed changesets
```
git stash list
```
Restores the most recently stashed files
```
git stash pop
```
Discards the most recently stashed changeset
```
git stash drop
```

### REVIEW HISTORY
Lists version history for the current branch
```
git log
```
Lists version history for a file, including renames
```
git log --follow [file]
```
Shows content differences between two branches
```
git diff [first-branch]...[second-branch]
```
Outputs metadata and content changes of the specified commit
```
git show [commit]
```

### REDO COMMITS
Undoes all commits afer [commit], preserving changes locally
```
git reset [commit]
```
Discards all history and changes back to the specified commit
```
git reset --hard [commit]
```

### SYNCHRONIZE CHANGES
Downloads all history from the repository bookmark
```
git fetch [bookmark]
```
Combines bookmark’s branch into current local branch
```
git merge [bookmark]/[branch]
```
Uploads all local branch commits to GitHub
```
git push [alias] [branch]
```
Downloads bookmark history and incorporates changes
```
git pull
```