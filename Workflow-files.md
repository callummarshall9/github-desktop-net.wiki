Create or change workflow YAML on an existing repository branch.

![Workflow YAML editor](https://raw.githubusercontent.com/wiki/callummarshall9/github-desktop-net/images/tab-4.png)

*Workflow YAML editor. Sample data.*

Open **Workflow files**, or select **Edit YAML** from workflow controls. Unified workflow details expose a **Workflow YAML** tab as well.

1. Enter a repository path such as `.github/workflows/ci.yml` and an **existing** branch.
2. Select **Load path on branch** before changing or deleting an existing file. Select **New file** to create one.
3. Edit **Workflow YAML** and supply a **Commit message**.
4. Choose **Commit workflow…** and verify the confirmation target.

Saving creates a Git commit on GitHub. **Delete loaded file…** also creates a commit. Reload after saving to obtain the new file SHA before editing again. Stale SHAs, insufficient permissions and branch protections can reject changes; reload before retrying.

The editor submits YAML as entered. It does not validate the workflow schema locally or create branches. GitHub validates the workflow, and tokens need suitable Contents and Workflows write permissions.
