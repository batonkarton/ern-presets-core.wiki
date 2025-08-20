## General notes:

<img width="683" height="206" alt="image" src="https://github.com/user-attachments/assets/5196dcb9-699b-4da8-b5c6-ef04dffd0557" />

Squash before merging to the main branch.
Don’t forget to rebase the feature branch on the actual version of the main branch.

Changes flow:
1. Create a feature branch for your current Issue ticket.
2. Make changes and push them to the origin.
3. Open a PR and add required reviewers.
4. Send a direct message about the opened PR.
5. Reviewer should review the PR and request changes if needed.
   - **If changes are needed**, the reviewer should request changes after review and send a direct message about it to the assignee.
   1. Assignee takes care of the requested changes.
   2. If you don't want to make the requested changes, go directly to the reviewer and feel free to share your thoughts about it.
   3. After adding the requested changes, add a comment in the PR conversation for the requested changes (ex. "Resolved", "After discussion - should not be resolved", and so on) and inform the reviewer in direct messages that the requested changes have been made. **NOTE**: _Reviewer should close(resolve) all conversations after the next iteration of the review OR start a new iteration of changes._
   4. If all checks passed, the reviewer or assigner should merge a PR.
   - **If changes are NOT needed**, the reviewer should approve+merge the PR and send a direct message about it to the assignee.

## Commits convention:

Convention for commit message: {LPC-Number}:{your description}
ex. LPC-1: added review fixes

## Branch naming conventions:

Convention for branch name: feature/{ISSUE-Number}-{your-description}
ex. feature/LPC-1-add-new-controller | fix/LPC-1-fix-controller

## The naming convention for PRs:

The title should contain the number of the issue and be at least 5 symbols, ex: “LPC-7 Your title”.

The description should contain at least 10 symbols, ex: “Description of what I’ve done in terms of the PR”.

