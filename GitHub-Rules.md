# Branch rules
- [Git Flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
- Use directory, followed by short description using "-" as space
(e.g `feature/wsgi-implementation` or `fix/csrf-token`)

# Commit rules
- Don't make commits too small (single line editted, except when hotfix etc.) or too big (fix large issue in single commit). 

Tip: use [shelving](https://www.jetbrains.com/help/idea/shelving-and-unshelving-changes.html) option available in all JetBrains IDE software when code is not ready for commit but you want to switch between branches/issues


# PR rules
## Creating
- Create PR from current branch into `develop` branch
- Name can be longer than commit message + more descriptive.
- Link issue in description (e.g "fixes #42").
- Assign yourself and possible partner
- Assign correct label

## Reviewing
- [request review](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/requesting-a-pull-request-review) from frontend/backend lead + technical lead + team lead (@axellorreyne).
- [resolve change requests and rerequest review](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews).
- start merge process below when all change requests are resolved.

## Merging
- merge `develop` branch into current branch on **local machine** FIRST (easier to solve merge conflicts using the [Git Merge Dialog](https://www.jetbrains.com/guide/java/tutorials/resolving-git-merge-conflicts/git-merge-dialog/#:~:text=You%20can%20do%20this%20by,us%20there%20are%20merge%20conflicts.))
- merge current branch onto `develop` branch on **github** AFTER using the pull request.
- delete branch upon completion