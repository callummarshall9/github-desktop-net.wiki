Choose where to work, add another workspace, or change account.

## Local folder and source choice

![Home source picker](https://raw.githubusercontent.com/wiki/callummarshall9/github-desktop-net/images/source-choice.png)

*Home source picker. Sample data.*

Use **Open a local folder…** to browse, or type a path and select **Scan this folder**. Git must be available on PATH. Discovery reads Git configuration recursively, recognizes supported GitHub remotes, and combines distinct repositories. Repeated clones are deduplicated. Symlinked child folders are skipped.

This does not clone, fetch, check out or modify repositories. Folders with no usable GitHub remote cannot contribute GitHub data. Errors include the affected path and reason; successfully discovered repositories can still open.

## Remote repository picker

![Account repository list and third-party URL field](https://raw.githubusercontent.com/wiki/callummarshall9/github-desktop-net/images/remote-picker.png)

*Account repository list and third-party URL field. Sample data.*

The list includes repositories accessible to your token: owned, collaborator and organization repositories. Select a row, then **Open selected repository**. **Load more** requests another page; **Reload list** refreshes it.

For another repository, enter `https://github.com/owner/repository`, a supported SSH clone URL, or `owner/repository`, then select **Open repository URL**. Access still depends on your account and token. This opens remote GitHub data without cloning files locally.

**Back** returns to source choice. **Sign out** is available on source choice. Use the top **Home** tab or **Workspace → Home** to return here from a workspace; existing workspaces remain open.
