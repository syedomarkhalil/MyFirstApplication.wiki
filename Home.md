# Table of Contents
- [Overview](#overview)
- [Set up VsCode as default Git editor](#set-up-vscode-as-default-git-editor)
- [Create a new branch](#create-a-new-branch)
- [Commit Changes](#commit-changes)
- [Aborting the Commit](#aborting-the-commit)
- [Add/Edit changes to the last Commit](#addedit-changes-to-the-last-commit)
- [Push the Changes to Remote Repository](#push-the-changes-to-remote-repository)
- [Undo your last commit](#undo-your-last-commit)
- [Stash/Unstash your changes](#stashunstash-your-changes)
- [Rebase the branch](#rebase-the-branch)
- [Deleting branches](#deleting-branches)
  - [Deleting a single branch](#deleting-a-single-branch)
  - [Deleting all branches except master](#deleting-all-branches-except-master)

# Overview

Whether you're new to version control or a seasoned developer, this cheat sheet has you covered. Quickly find essential Git commands and examples to streamline your workflow. From committing changes to resolving conflicts, everything you need is right here.

You need to have `Git for Windows` installed on your machine. Following are the most common git commands that you will use on a frequent basis. More commands will be added as and when a need arise.

Run the following commands on the Command Line or Windows Terminal

# Set up VsCode as default Git editor
```
git config --global core.editor "code --wait"
```
# Create a new branch

Navigate the repository root folder.

1. If you are not on the main/master branch, checkout main/master branch first

   ```
   git checkout main
   ```
2. Pull the latest changes
   ```
   git pull
   ```
3. Create a new branch and checkout at the same time. Use the following pattern for the branch name

   > ```
   > [feature] | [bug] | [fix]/branch-description
   > ```

   **Examples:**
   
   if you are working on a feature or a bug, create a branch like below:

   ```
   git checkout -b feature/pagination
   ```
   ```
   git checkout -b bug/pagination
   ```
# Commit Changes

A good practice is to remain in the root repository folder, that makes it easy to stage and commit changes.

1. The first step is to view the changes

   ```
   git status
   ```
   You should see the changes in red as shown in the screenshot below:
   
   ![image](https://github.com/user-attachments/assets/e56a7c4b-255c-4f3b-b095-28851e5560ed)

2. Next, you need to stage the changes
   ```
   git add .
   ```
   If you run `git status` again, you will see the changes are now showing in green.

   ![image](https://github.com/user-attachments/assets/b1412710-4aca-4c5c-a3ad-c0a61e9fbcc4)

2. Once the changes are staged, they can be committed to the local repository
   
   ```
   git commit
   ```
   If you have [set up VsCode as a git editor](#set-up-vscode-as-default-git-editor), it will pop up and you can provide the details of the changes
   
   ![image](https://github.com/user-attachments/assets/3963b3d8-7ed2-4fb4-aeca-3d1e803cd7b6)
   
    You should write a one line message on line 1 in the above screenshot. Then add details on the next lines using bullet points using the Markdown syntax. **Markdown is a simple syntax that formats the text by using different characters**, like I made previous line bold using ** at in the beginning and end. The example of the commit message is below:
    
   ![image](https://github.com/user-attachments/assets/8170139d-3f96-4caf-a529-38be217d4d0f)

   Saving and closing the file will commit the changes.

# Aborting the Commit

If you want to abort the commit, just leave the commit message empty. This is also mentioned in the above screenshot.

# Add/Edit changes to the last Commit

You can edit the last commit in the following scenarios instead of polluting the commit history by adding unnecessary additional commits.

1. If you want to only amend the commit message
   ```
   git commit --amend
   ```
   With the above command the VsCode will popup allowing you to edit the commit message. Saving and closing the file will update the commit message.

2. If you have made any minor/major changes like added another file, or modified an existing one and these changes should have been part of the changes you committed earlier, then you can do the following:

   ```
   # stage the changes

   git add .

   # commit the changes to the previous commit without editing the message
   git commit --amend --no-edit

   # edit the message and commit the changes
   git commit --amend
   ```
# Push the Changes to Remote Repository

1. Once the changes are committed you can push them to the remote repository.
   ```
   git push
   ```
2. If you added or edited the changes, as explained in the previous section, and changes were already pushed to the remote repository you need to force the push.
   ```
   git push -f
   ```
3. If this is the first time you are pushing, you will be prompted to set an upstream branch. Just copy and paste the highlighted suggestion.

   ![image](https://github.com/user-attachments/assets/3aef7e77-3bf8-42c7-824f-0bfbb8278737)

   ```
   git push --set-upstream origin feature/tv-shows-webapi
   ```
# Undo your last commit

To undo your last commit, you can follow the same approach as mentioned under:

[Add/Edit changes to the last Commit](#addedit-changes-to-the-last-commit)

# Stash/Unstash your changes

Sometimes you need to pause the work you are doing and work on something else. Although you can commit your work to the branch, but you will lose the visibility of the changes you were making. There are workarounds, but best option is to temporarily stash your work instead of committing. The benefit is that you can unstash your work at later stage and review the changes before finally committing them.

1. Stage your changes

   ```
   git add .
   ```
2. Stash your changes

   ```
   git stash
   ```
3. You can view the list of stashes
   
   ```
   git stash list
   ```
   It will display a list of all the stashes

   ![image](https://github.com/user-attachments/assets/a46f9158-b6ee-4340-bf77-f7eea2495848)

   ```
   # To see the files inside the stash provide the index, shown in the above screenshot i.e. stash@{0}

   git stash show 0
   ```
4. Unstash changes and continue with your normal flow
   
   ```
   # This will unstash the top most stash with index 0 and drop the stash when successfully applied

   git stash pop
   ```
   ```
   # apply the stash without dropping it
   
   git stash apply
   
   # manually drop the stash when successfully applied

   git stash drop
   ```
   Use the stash index with the above commands if you want to unstash a specific stash

# Rebase the branch

Developers work on feature branches and raise PRs to merge their changes to `main/master` branch after review. This could leave branches, other developers are working on, out of sync. You may need to resync your branch with `main/master` branch before you can raise the PR. Raising the PR without syncing the changes could result in the failed build validation.

It is recommended to `rebase` your branch with remote `main/master` branch.

1. Make sure you are on the branch you want to sync with master. If not, checkout the branch

   ```
   git checkout [branchname]
   ```
2. Stash your work first if there are any local changes
3. Fetch all the branches

   ```
   git fetch --all
   ```
4. Rebase with remote `main/master` branch

   ```
   git rebase origin/master
   ```
   If there are no conflicts the branch will be synced with master. At that point you can unstash your work if any.

5. If there are conflicts, you will be prompted to resolve the conflicts for each un synced commit in the main/master branch. After the conflicts are resolved. You can continue with the rebase activity until all of the commits are synced. 

   ```
   git rebase --continue
   ```
6. Repeat step 5 until you don't get additional conflicts

# Deleting branches

Once your local branch(es) is/are merged into main/master branch, you can safely delete your local branch

## Deleting a single branch

```
git checkout master

git branch -D [branch name] // branch name should include the path like feature/pagination
```
## Deleting all branches except master

It's common that you forget to delete the local branches after they are merged and so you end up with many branches. Deleting them individually will take time. Instead, you can use the following commands to delete all except `master` branch.
```
git checkout master

git branch -D @(git branch | select-string -NotMatch "main" | Foreach {$_.Line.Trim()})
```

## Deleting reference to the remote branch
Once the branch is deleted both remotely and locally, you can delete the reference.

```
git remote prune origin
```

The above command will remove the reference to all remotely delete branch.