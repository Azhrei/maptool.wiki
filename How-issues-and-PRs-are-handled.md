Post to Discord by Phergus in response to a question about how issues and PRs are processed.  See [the Discord thread](https://discord.com/channels/296230822262865920/806638912251494430/961277145471139900) for context.

Releases are built on Github but I guess you are asking about the "bookkeeping" side of it which is done with the GitHub projects.  Short version:
- PRs get reviewed and if I have concerns I'll test it locally prior to merging but normally just test after merging.
  - Once merged, PRs go to **Reviewer Approved** until I see that the related issues are updated whereupon they go to **Done**.
  - Once merged, the results of testing are reported on the issue itself as that will still be open while a merged PR is closed.
  - If the PR has significant issues such that it has to be reverted, that will also be noted on the Issue.
  - Often there will be multiple PRs against a single issue and full testing frequently ends up waiting until all of those PRs are complete.  The issue is where it all comes together.

- The Dependabot PRs have a habit of breaking things even when they merge cleanly.
  - Because of this, I test the changes locally before approving/merging but some libraries are used throughout the codebase and testing all those code paths isn't really practical, so if basic testing doesn't reveal any issue we just hope for the best.

- Issues connected to the merged PR get moved from **In Progress** to **Needs Testing**.   Once someone is testing an issue it goes to **Review In Progress**.
- Once an issue has been reviewed and checked that the issue(s) are resolved it goes to **Reviewer Approved**.
- Issues in **Reviewer Approved** sit there for two purposes:  Collecting the info to create release notes, and waiting for the documentation to be updated.
- Once release notes are updated, issues (and PRs if not moved already) go to **Done**.  I typically do the release notes locally and then push up after doing a batch of them.
- Releases are then done when it is determined that there are no must-fix issues in the **To Do** or **In Progress** columns and hopefully all of the testing, reviewing, and documentation is complete (hah!).

For those testing PRs:
- Review the code changes and then, assuming no problems are seen in the code review, test locally.
- Mark as **Reviewed** on GitHub if it checks out and comment if there is something to be said concerning the changes or testing.
- I'll get notified by GitHub to do the merge, if approved.
- For now, don't worry about managing issues/PRs in the project.  Just comment on them and apply labels as appropriate.  I'll get notified and take action.

Other notes:
- Once tested, a closed issue should be tagged with the **Tested** label.
- If the issue is still in the **Needs Testing** column, it needs testing.
- If it doesn't have the **Tested** label and is in any column past that, it needs testing.