# github-pr-branch-name-overflow-demo

This repository exists **only to reproduce a GitHub.com UI bug**.

## Bug
On the pull request page, the "copy branch name" button is hidden when **both**
the base and head branch names are long (~47+ characters each). The branch-name
container uses `overflow: hidden`, so the names are clipped with an ellipsis and
the copy button is pushed out of view and becomes unclickable.

- Happens only when BOTH names are long (a single long name is handled with `...`).
- The same copy button renders correctly in the **sticky header** shown after
  scrolling down the PR — so it looks like a CSS regression in the non-sticky header.

See the open PR in this repo for a live reproduction.
