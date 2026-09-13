Read rendered issue descriptions, filter work, edit metadata, and track updates.

![An issue opened beside the unified list in a compact window](https://raw.githubusercontent.com/wiki/callummarshall9/github-desktop-net/images/compact-issue.png)

*An issue opened beside the unified list in a compact window. Sample data.*

Open **Issues**. Results load automatically. Filter by state, assignee or labels; the searchable **Labels** checkbox dropdown requires all selected labels to match. Rows show issue number, title, state, creator, opened date and labels; unified rows also show repository.

Click a column header to toggle ascending/descending order. Number and opened-date sorts restart server pagination in GitHub creation order. Number order approximates creation order and can differ for imported/transferred issues. Other columns sort loaded rows only. Unified pagination keeps a separate cursor for each repository.

Select an issue to open its reading view. Metadata, rendered Markdown and loaded comments scroll together. Drag the divider or choose **Close details** to reclaim space.

![Rendered Markdown and issue update controls shown as a detail pane](https://raw.githubusercontent.com/wiki/callummarshall9/github-desktop-net/images/issue-markdown.png)

*Rendered Markdown and issue update controls shown as a detail pane. Sample data.*

**Auto-refresh** checks the open issue every five minutes; **Check now** requests an immediate check. **Updated on GitHub** is the resource timestamp, while **Last checked** is the last successful check. Checks pause during editing and stop when details close. Failed checks retain the previous content.

## Editing

![Issue editor](https://raw.githubusercontent.com/wiki/callummarshall9/github-desktop-net/images/tab-0.png)

*Issue editor. Sample data.*

Choose **Edit** from reading mode, or **New issue** to start a new issue. Edit title, Markdown body, comma-separated labels and assignees, and milestone number. Blank assignment fields remove those assignments when saved. **Save issue** returns to reading mode after success; **Cancel editing** restores loaded values.

**Close** and **Reopen** change issue state. **Delete issue…** is permanent and requires confirmation and suitable GitHub permission. **Conversation** opens comment management. Links to issues or files in workspace repositories open native details or the [File viewer](https://github.com/callummarshall9/github-desktop-net/wiki/File-viewer).
