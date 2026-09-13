View recent workflow executions, filter their results, and manage run lifecycles.

![Actions run list with status and start/completion dates](https://raw.githubusercontent.com/wiki/callummarshall9/github-desktop-net/images/actions-columns.png)

*Actions run list with status and start/completion dates. Sample data.*

Open **Actions → Runs** in a repository, or **Actions runs** in unified mode. The first page loads automatically, initially presenting recent runs. **More runs** loads older pages where available.

Branch, status/result and created-date filters are sent to GitHub when refreshing. Dates use UTC query syntax such as `2026-09-01..2026-09-13` or `>=2026-09-01`. Pagination retains the applied filters until refreshed. Displayed start and completion timestamps use local time.

Click a column header to change sort direction. Arbitrary run sorting is not supported by GitHub: this sorts loaded pages only. Completion is derived from the last completed job in the current attempt; a missing/unreadable timestamp is shown as unavailable rather than invented.

Select a run to open [Jobs and logs](https://github.com/callummarshall9/github-desktop-net/wiki/Jobs-and-logs). **Cancel run**, **Rerun all**, **Rerun failed** and **Delete run…** manage the selected execution, subject to permissions and run state. A run is not an editable document; starting another execution is done through [Workflows](https://github.com/callummarshall9/github-desktop-net/wiki/Workflows).

Run-detail polling does not automatically refresh the list row. Use **Refresh runs** to update the list’s state.
