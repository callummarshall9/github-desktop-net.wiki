Browse commits for a branch or revision and inspect the files and patches in each commit.

![Commit list, changed files and coloured diff](https://raw.githubusercontent.com/wiki/callummarshall9/github-desktop-net/images/history.png)

*Commit list, changed files and coloured diff. Sample data.*

Open **Commit history** in a repository, or **History** in a unified workspace. In repository mode, enter a branch/revision and select **Refresh history**. Commits show message, abbreviated SHA, author and date, newest first.

Select a commit to open its changed files. Select a file to show its unified patch: additions are green and removals red. File rows include change counts, and rename details are available when GitHub supplies them. **Reload files** retries the selected commit’s files; use the additional-page control when offered.

**Close diff** hides the file patch; **Close details** returns to the full commit list. Dividers and table columns can be resized.

This screen reads GitHub history; it is not a local staging or commit tool. GitHub limits a commit’s file listing to 3,000 files and may omit binary or large patches. A missing patch does not mean the file was unchanged.
