# Session 1 Reflection

## Q1. Why Commit History Is Useful in Software Maintenance
A commit history records every snapshot of a project along with who made the change, when it happened, and why it was made. In a maintenance situation where a bug suddenly appears in `README.md` or a configuration file stops working, I can inspect `git log --oneline` to trace back through commits like `641ba13` ("Add README for SCM evidence repository"), `9fdb214` ("Add student name to README"), and `f97c903` ("Add .gitignore") to pinpoint the exact change that introduced the issue. Instead of guessing what changed, a maintainer can compare or revert to a known working commit safely. It also helps teammates understand how the repository evolved over time, such as when `1cf2f4d` added `session1/notes.md`.

## Q2. Difference Between Git and GitHub
Git is the local version control program installed on my computer that tracks file changes, branches, and commit history inside a folder. GitHub is an online hosting service that stores remote copies of Git repositories and adds collaboration tools such as pull requests, issues, and automated checks. In this lab, I used Git locally to initialize `scm-lab-evidence`, create commits, and merge `session1-notes` before ever connecting to the internet. In contrast, the GitHub Skills exercise repository (`skills-introduction-to-github`) lived on GitHub, where I used the website's branch, pull request, and GitHub Actions bot workflow directly in the browser.

## Q3. Reducing Risk with Branches and Pull Requests
Working on a separate branch (`my-first-branch`) and opening a pull request (`#4`) instead of editing `main` directly protects the stable version of the project from accidental or untested changes. If something breaks or a check fails—like when an earlier workflow check failed before `Add PROFILE.md` passed all 7 checks—the problem stays isolated on the branch instead of affecting `main`. A pull request also creates a pause point where automated checks and reviewers can inspect the diff before merging. This reduces the risk of broken code, merge surprises, and lost work on the main branch.

## Q4. Local Commands vs. Commands That Changed GitHub
Commands such as `git init`, `git add`, `git commit`, `git switch`, `git merge`, `git branch -d`, and `git restore` changed only the files, branches, and commit history on my own computer. `git remote add origin` also only saved the remote address locally, while `git clone` copied the repository from GitHub onto my computer in a new folder. The command that actually changed GitHub was `git push` (both `git push -u origin main` from `scm-lab-evidence` and `git push` from `scm-lab-evidence-teammate`), which uploaded local commits to the remote repository. Conversely, `git pull` fetched the teammate's commit from GitHub and updated my local `main` branch.

## Concept Table (Part 1)

| Term | Definition |
|---|---|
| Repository | The project folder together with its full `.git` history of saved snapshots. |
| Working tree (working directory) | The current files and folders on my computer that I view and edit. |
| Staging area (index) | The waiting list of changes selected with `git add` for the next commit. |
| Commit | A saved snapshot of staged changes with a message, author, and date. |
| Branch | A movable pointer to a line of commits that lets work happen in parallel without changing `main`. |
| Merge | Combining the commits from one branch into another branch. |
| Remote | A copy of the repository hosted on another server, such as `origin` on GitHub. |
| Push / Pull / Clone | Push uploads local commits to a remote; Pull downloads and integrates remote commits; Clone copies a remote repository to a computer for the first time. |
