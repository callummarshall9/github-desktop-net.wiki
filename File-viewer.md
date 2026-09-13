Read a linked repository file inside the app, with Markdown rendering and line selection.

![Linked source file with selected lines and a return control](https://raw.githubusercontent.com/wiki/callummarshall9/github-desktop-net/images/workspace-file-link.png)

*Linked source file with selected lines and a return control. Sample data.*

Follow a supported GitHub file link in an issue description for a repository in the current workspace. The viewer loads that file at the linked revision. The title identifies repository, path and revision; line anchors select the relevant source lines.

![Markdown file rendered in the native file viewer](https://raw.githubusercontent.com/wiki/callummarshall9/github-desktop-net/images/markdown-file-rendered.png)

*Markdown file rendered in the native file viewer. Sample data.*

Markdown files render by default. Select **Show source** to read the original Markdown and any linked line selection. Other supported text files display source directly. **Close file · back** returns to the previous workspace view and preserves its list and filters.

This is a read-only viewer, not a file editor or a full repository tree browser. Previews require UTF-8 text within the two-megabyte limit. Unsupported links and repositories outside the workspace show a message rather than opening an embedded browser.
