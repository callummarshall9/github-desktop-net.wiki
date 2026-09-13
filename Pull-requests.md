Inspect and manage pull requests, review changed files, and merge when permitted.

![Pull request details opened from a unified list](https://raw.githubusercontent.com/wiki/callummarshall9/github-desktop-net/images/unified-pull-details.png)

*Pull request details opened from a unified list. Sample data.*

Open **Pull requests** and filter by state. The list loads on first entry. In repository mode select a PR and choose **Edit selected** to load the current editable values. Unified selections load the shared details plus metadata, files, reviews and conversation automatically.

![Pull request editor and lifecycle controls](https://raw.githubusercontent.com/wiki/callummarshall9/github-desktop-net/images/tab-2.png)

*Pull request editor and lifecycle controls. Sample data.*

**New PR** creates a form for title, Markdown body, head branch (or `owner:branch`), base branch and initial draft state. The head branch and initial draft checkbox apply only to creation. For an existing PR, **Save PR** updates editable fields; **Close**, **Reopen**, **Mark ready for review** and **Convert to draft** manage its state. GitHub does not support deleting pull requests.

Scroll the details pane for **Load PR labels / assignments**, editable metadata and **Save PR labels / assignments**. Load existing metadata before changing it; blank values remove assignments.

## Files, reviews and merging

Further down, **Load files** and **More files** retrieve changed files. Select a file for its coloured patch; **Close diff** hides it. **Load reviews** and **More reviews** retrieve reviews. Choose a review decision, enter its body and select **Submit review**. Reviews are tied to the loaded head commit.

Choose a merge method and select **Merge…**, then check the confirmation target. GitHub account permissions, branch protection and the loaded head SHA constrain merging. Inline review threads, reviewer requests, auto-merge and merge queues are not yet implemented.

Use **Conversation** for PR comments. In unified details it is a sibling tab; in repository mode open the **Conversations** feature tab after loading the conversation.
