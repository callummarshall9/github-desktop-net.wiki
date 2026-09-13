Move between workspaces and repositories, choose a unified scope, and arrange lists and details.

![Workspace tabs and per-tab colours](https://raw.githubusercontent.com/wiki/callummarshall9/github-desktop-net/images/workspace-tabs.png)

*Workspace tabs and per-tab colours. Sample data.*

Opening a folder or remote repository adds a workspace tab. Select a tab to switch to it; use its **×** to close it. Click its colour dot to choose a preset or enter a custom colour. Home remains available, and **Workspace → Home** returns to the source picker.

**Workspace → Unified view** combines selected repositories. **Workspace → Repository** switches to an individual repository. In unified mode, **Repositories (x of y)** opens a checkbox dropdown with **Select all** and **Clear all**. Changes apply to every unified feature; the current view reloads and other views load when visited.

![Unified issue list with source repositories and a dismissible discovery warning](https://raw.githubusercontent.com/wiki/callummarshall9/github-desktop-net/images/unified-issues.png)

*Unified issue list with source repositories and a dismissible discovery warning. Sample data.*

Every unified row identifies its repository. Selecting a row opens the same kind of details as the repository view. **Open in repository** takes the selected resource to its repository workspace. Lists load automatically on first entry; use **Refresh** for a later reload and **Load more** when available for older pages. A failed source does not discard results from successful sources; loading more also retries failed sources.

## Filters and layout

![Menu-bar filters for issues and pull requests](https://raw.githubusercontent.com/wiki/callummarshall9/github-desktop-net/images/compact-menu-filters.png)

*Menu-bar filters for issues and pull requests. Sample data.*

Use **Filters** in unified mode, or the feature’s own filter controls in repository mode. State applies to issues and PRs; labels and assignee apply to issues. Select **Apply filters** where offered. Label checkbox changes apply immediately.

Lists occupy the full pane until details open. Drag a divider to change the split, or select **Close details** to restore the list. Scroll issue details as one continuous view. Warnings have **Dismiss** controls; dismissing hides the message but does not fix the underlying problem.

For table displays, drag a header’s right edge to resize, double-click the edge to fit the header and visible rows, and right-click a header to show or hide columns. One column always remains visible. Fitting columns does not download more rows. Wider tables scroll horizontally.

Workspace tabs, colours, selected repositories, supported filters/sorts, column widths/visibility and last issue/PR/run selections are saved per account. Restoring selections reloads data from GitHub. Unsaved editing drafts are not session preferences.
