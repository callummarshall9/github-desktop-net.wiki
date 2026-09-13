Common reasons a repository, issue, credential or installer may not behave as expected.

| Symptom | What to check |
| --- | --- |
| Asked to sign in every launch | Look for the secure-storage notice. Linux needs `secret-tool` and an unlocked Secret Service keyring. Session-only or environment-provided tokens are not persisted. |
| Could not inspect a folder | Read the displayed path and error. Verify permissions, valid Git metadata and Git on PATH. Discovery does not follow symlinked child folders. |
| Missing issue in unified mode | Check repository checkboxes, state, assignee and labels, then refresh/load more. Each repository has independent pages; a list is not necessarily the entire repository. |
| Old runs missing after sorting | Sorting applies only to loaded runs. Load older pages or narrow server-side filters. |
| No running job output | Live job logs are unavailable through the public API. Use the explicit GitHub live-output button. |
| Save or merge rejected | Check account/token permissions, branch protection and stale data. Reload after an uncertain write before retrying. |
| Terminal opens on Linux | Launch the installed application-menu entry. Its `Terminal=false` avoids a terminal; directly opening a development executable may use the file manager’s terminal setting. |
| Flatpak cannot inspect a repository path | Its default read access covers home, `/mnt` and `/media`. Other locations need a Flatpak filesystem override. |
| Preferences differ between native and Flatpak installs | Flatpak has a separate application-data directory; switching formats does not migrate preferences. |

For a bug report, include app version, OS, the screen/action, and the displayed error. Do not include tokens or client secrets. [Report an issue](https://github.com/callummarshall9/github-desktop-net/issues).
