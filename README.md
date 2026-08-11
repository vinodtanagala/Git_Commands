# Git_Commands
Contains the Git Commands and its usage/description
Git vs GitHub — Quick Overview

Git is a free, open-source distributed version control system that tracks changes to files over time, letting multiple people work on the same codebase without overwriting each other's work.

GitHub is a cloud-based hosting platform built around Git — it stores your repositories online and adds collaboration features like pull requests, issues, code review, and CI/CD (GitHub Actions).

Git Commands (most commonly used)
Setup
git init                — Initializes a new, empty Git repository in the current folder.
git clone <url>         — Copies (downloads) an existing remote repository to your local machine.
git config              — Sets configuration options like your username, email, or editor.

Basic Workflow
git status               — Shows which files are staged, unstaged, or untracked.
git add <file>           — Stages a file's changes to be included in the next commit.
git commit -m "message"  — Saves the staged changes as a new snapshot in history.
git diff                 — Shows the line-by-line differences between files/commits.
git rm <file>            — Removes a file from both the working directory and Git tracking.
git mv <old> <new>       — Renames or moves a tracked file.

Branching & Merging
git branch                — Lists, creates, or deletes branches.
git checkout <branch>     — Switches to a different branch or restores files.
git switch <branch>       — Newer, simpler command specifically for switching branches.
git merge <branch>        — Combines changes from another branch into the current one.
git rebase <branch>       — Reapplies your commits on top of another branch for a cleaner history.
git cherry-pick <commit>  — Applies a specific commit from another branch onto the current one.
git tag                   — Marks a specific commit (often used for release versions).

Remote / Sharing
git remote              — Manages the URLs of remote repositories connected to your local repo.
git fetch               — Downloads new data from a remote but doesn't merge it.
git pull                — Fetches and immediately merges changes from a remote branch.
git push                — Uploads your local commits to a remote repository.

History & Inspection
git log                — Displays the commit history.
git show <commit>      — Shows detailed info/changes for a specific commit.
git blame <file>       — Shows who last edited each line of a file and when.
git shortlog           — Gives a condensed, author-grouped summary of commits.
git reflog             — Shows a log of where your HEAD/branches have pointed (great for recovery).

Undoing Changes
git reset           — Moves the branch pointer backward, optionally unstaging or discarding changes.
git revert <commit> — Creates a new commit that undoes a previous commit's changes safely.
git stash           — Temporarily shelves uncommitted changes so you can switch context.
git clean           — Deletes untracked files from the working directory.

Advanced / Maintenance
git submodule      — Manages another Git repo nested inside your repo.
git bisect         — Uses binary search across commits to find which one introduced a bug.
git archive        — Exports repository contents into a zip/tar file.
git gc             — Cleans up and optimizes the local repository's data.

GitHub CLI Commands (gh)

These require the GitHub CLI tool installed:

gh auth login           — Authenticates your machine with your GitHub account.
gh repo create          — Creates a new repository on GitHub.
gh repo clone <repo>    — Clones a GitHub repository to your local machine.
gh repo fork            — Creates your own copy (fork) of someone else's repository.
gh pr create            — Opens a new pull request.
gh pr list              — Lists open pull requests in a repository.
gh pr merge             — Merges an approved pull request.
gh pr checkout <number> — Checks out a pull request locally for review/testing.
gh issue create         — Opens a new issue in a repository.
gh issue list           — Lists issues in a repository.
gh workflow run         — Manually triggers a GitHub Actions workflow.
gh release create       — Creates a new release with tags/assets.

Note: Git has over 150 total commands (including low-level "plumbing" ones like git hash-object or git cat-file), but the ones above cover what 95% of developers use day-to-day. We have other specific category — like rebasing, stashing, or GitHub Actions workflows as well.

