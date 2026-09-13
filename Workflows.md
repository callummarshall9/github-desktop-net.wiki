Enable, disable or dispatch registered workflows, and open their runs or YAML.

![Workflow selection and dispatch controls](https://raw.githubusercontent.com/wiki/callummarshall9/github-desktop-net/images/tab-3.png)

*Workflow selection and dispatch controls. Sample data.*

Open **Actions → Workflows** in a repository, or the unified **Workflows** tab. Select a workflow to open its controls. **Refresh workflows** reloads the list; **Close details** returns to the full list.

- **Enable** / **Disable** change whether the workflow is active.
- **Runs** lists executions for that workflow.
- **Edit YAML** loads the selected workflow into the workflow file editor, using the branch entered there.
- **Dispatch workflow** starts an execution using **Dispatch branch or tag** and the JSON input object.

Input values must be strings, for example `{"environment":"staging"}`; use `{}` when no inputs are needed. The workflow must support `workflow_dispatch`, and GitHub must recognize it on the default branch. The selected ref and declared inputs must also be valid.

Creating or deleting a workflow definition is done through [Workflow files](https://github.com/callummarshall9/github-desktop-net/wiki/Workflow-files). Deleting an execution record does not delete its workflow definition.
