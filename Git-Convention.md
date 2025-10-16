# Git Convention
- Use development, release, and each feature branch separately
- The release branch is for the demo release
- The main branch is for deployment
- Don't start general task branch from demo, release. Ensure that new branches refer dev branch.
- Don't push commits to dev directly (except emergency cases).
- Delete branch after done tasks (PR merged).

## branch convention
- branch is unit for one task. (or simple managements, bugs, ...)
  - Even if you want to several tasks in one branch, please make new branch from it.
  - And write dependencies between PRs.
- except dev, release, demo / follow the rules below.
- feat/(new features, new functions, and so on)
- fix/(explanation of bug) 
- refactor/(explanation of refactor)
- env/(new packages, removed pacakages, gradle settings, .gitignore, and so on)
- merge/(explanation of conflict)
  - [Recommend do not use this tag for branch, you will do merge task in dev branch mainly]

## commit convention
- You have to show changes in commit by brief commit messages.
- Simple guideline for split commits is using tags.
  - feat/~~~
  - fix/~~~
  - refactor/~~~
  - env/~~~
  - merge/~~~ (optional)


## PR convention
- Write [P# or A#] in front of the title of PR.
- Fill the PR template's content.
- Request review to PM or anyone else.

## Branch Management 2025-10-01 (ver1)
![SWPP team12 git flow](https://github.com/user-attachments/assets/a2cb20bc-e552-45f8-a20f-c2ea0e9eee86)
