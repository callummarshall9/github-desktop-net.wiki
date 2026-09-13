Configure the application’s OAuth identity and authorize access to GitHub.

![Sign-in setup and registration fields](https://raw.githubusercontent.com/wiki/callummarshall9/github-desktop-net/images/sign-in-setup.png)

*Sign-in setup and registration fields. Sample data.*

On a first launch or after a token is rejected, this screen appears. Register an OAuth app at [GitHub OAuth app registration](https://github.com/settings/applications/new) with:

| Field | Value |
| --- | --- |
| Application name | `GitHub Desktop .NET` (or your own descriptive name) |
| Homepage URL | `https://github.com/callummarshall9/github-desktop-net` |
| Authorization callback URL / redirect URI | `http://127.0.0.1` |
| Enable Device Flow | Checked |

The screenshot contains a generic homepage placeholder; the concrete project URL above is suitable. Device Flow does not use the callback, so no local web server or redirect listener is required.

Copy the **Client ID**, paste it into **OAuth client ID**, and select **Sign in with GitHub**. Do not enter a client secret. The app requests repository, workflow and user access; GitHub displays the authorization request in your browser.

![Device code and browser verification controls](https://raw.githubusercontent.com/wiki/callummarshall9/github-desktop-net/images/sign-in-code.png)

*Device code and browser verification controls. Sample data.*

Enter your actual displayed device code on GitHub—the pictured code is only an example. If the browser does not open, choose **Open GitHub verification page**. **Cancel current operation** stops a pending attempt; an expired or denied attempt can be restarted. **Retry saved session** checks an existing credential again.

Tokens use Windows Credential Manager, macOS Keychain or Linux Secret Service through `secret-tool`. There is no plaintext token-file fallback. Connection failures preserve the saved credential and show a retry error. **Sign out** on Home removes the local saved token; revoke the OAuth grant in GitHub settings if you also want to remove authorization there.
