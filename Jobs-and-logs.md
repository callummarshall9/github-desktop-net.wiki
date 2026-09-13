Inspect a selected run’s jobs, steps, status and available output.

![Completed job with its steps and log output shown as a detail pane](https://raw.githubusercontent.com/wiki/callummarshall9/github-desktop-net/images/run-details.png)

*Completed job with its steps and log output shown as a detail pane. Sample data.*

Select a run from repository or unified Actions, then select a job. The jobs list shows status; the detail pane shows steps and log text. Completed job logs load automatically and remain cached while details are open.

Active run details poll every five seconds. **Pause updates** stops polling; **Refresh details** requests another read and retries unavailable logs. Polling also stops on completion or when leaving the view. **Close job details** clears the job selection and gives the jobs list more space.

GitHub’s public API does not provide live output for a running job. The app can refresh job and step status, but true live output uses **Open live output on GitHub**, which opens your browser. Log previews are limited to two million characters.
