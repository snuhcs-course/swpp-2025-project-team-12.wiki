# Git Convention
- Use development, release, and each feature branch separately
- The release branch is for the demo release
- The main branch is for deployment
- Don't start branches from demo or release. Ensure that new branches are from the dev branch.
- Don't push commits to dev directly (except SPECIAL cases).
- Delete branch after done tasks (PR merged).

## branch convention (2025-10-17 updated)
- branch is unit for one task.
  - Even if you want to several tasks in one branch, 
  - please make new branches for each tasks from the branch before task.
  - And write dependencies between PRs explicitly.

- Follow the rules below (tag/~~~brief explaination~~~). (except dev, release, demo)
  - feat/(new features, new functions, and so on)
  - fix/(bug) 
  - refactor/(title of refactor)
  - env/(new packages, removed pacakages, gradle settings, .gitignore, and so on)
  - merge/(explanation of conflict)
    - [Recommend to do not using this tag for branch, you will do merge task in dev branch mainly]

## commit convention (2025-10-17 updated)
- You have to show changes in commits by brief commit messages.
- One commit can have a atomic change or molecular change.
  - Note. too many commits are bad. Then, it becomes difficult to track commit later.
  - Duplicated commit messages also.
- Simple guideline for split commits is seperate chages by commit tags.
  - init: ~~~ 
  - feat: ~~~
  - fix: ~~~
  - refactor: ~~~
  - env: ~~~
  - merge: ~~~ (optional)


## PR convention (2025-10-17 updated)
- PR title template:
  - [P# or A#]: (~~~ task name ~~~)
- Fill the PR template's content.
- Request review to PM or anyone else.
- We didn't block merge, but recommend getting review

## Branch Management (2025-10-01 updated)
![SWPP team12 git flow](https://github.com/user-attachments/assets/a2cb20bc-e552-45f8-a20f-c2ea0e9eee86)
