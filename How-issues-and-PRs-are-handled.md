Post to Discord by Phergus in response to a question about how issues and PRs are processed.  See [the Discord thread](https://discord.com/channels/296230822262865920/806638912251494430/961277145471139900) for context.

Releases are built on Github but I guess you are asking about the "bookkeeping" side of it which is done with the GitHub projects.  Short version:
- PRs get reviewed and if I have concerns I'll test it locally prior to merging but normally just test after merging.  Once merged, PRs go to **Reviewer Approved** until I see that the related issues are updated whereupon they go to **Done**.
- Issues connected to the merged PR get moved from **In Progress** to **Needs Testing**.   Once someone is testing an issue it goes to **Review In Progress**.
- Once an issue has been reviewed and checked that the issue(s) are resolved it goes to **Reviewer Approved**.
- Issues in **Reviewer Approved** sit there for two purposes:  Collecting the info to create release notes, and waiting for the documentation to be updated.
- Once release notes are updated, issues (and PRs if not moved already) go to **Done**.  I typically do the release notes locally and then push up after doing a batch of them.
- Releases are then done when it is determined that there are no must-fix issues in the **To Do** or **In Progress** columns and hopefully all of the testing, reviewing, and documentation is complete (hah!).