Install the app, sign in once, and open your first workspace.

## 1. Install

Download the installer for your system from the [latest release](https://github.com/callummarshall9/github-desktop-net/releases/latest). All four packages are x86-64 and include .NET; you do not need a separate .NET installation.

| System | Installation |
| --- | --- |
| Windows | Run the `win-x64-setup.exe` installer. Install Git for Windows on PATH if you want local folder discovery. |
| Debian / Ubuntu | Run `sudo apt install ./github-desktop-net_0.1.0_amd64.deb`. |
| Fedora | Run `sudo dnf install ./github-desktop-net-0.1.0-1.x86_64.rpm`. |
| Flatpak | Run `flatpak install --user --or-update ./github-desktop-net-0.1.0-x86_64.flatpak`. |

Replace filenames with the version you downloaded. Launch **GitHubDesktop.NET** from your application menu. Native Linux packages install their required Git and credential helper dependencies. Linux needs an unlocked desktop Secret Service keyring to remember tokens.

## 2. Set up browser sign-in

1. Select **Register a GitHub OAuth app** on the sign-in screen.
2. Use the values in the [Sign-in guide](https://github.com/callummarshall9/github-desktop-net/wiki/Sign-in), including callback `http://127.0.0.1`, and enable **Device Flow**.
3. Copy the public **Client ID** into the app. No client secret is needed.
4. Select **Sign in with GitHub**, enter the displayed device code in your browser, and authorize access. The app completes sign-in automatically.

![First-run OAuth setup](https://raw.githubusercontent.com/wiki/callummarshall9/github-desktop-net/images/sign-in-setup.png)

*First-run OAuth setup. Sample data.*

The token is saved in the OS credential store when available and validated on the next launch. If storage fails, the app explains that the session will not be remembered.

## 3. Open a workspace

![Choose a local folder or remote repository](https://raw.githubusercontent.com/wiki/callummarshall9/github-desktop-net/images/source-choice.png)

*Choose a local folder or remote repository. Sample data.*

- **Local:** choose **Open a local folder…**, or enter a folder path and select **Scan this folder**. The app discovers GitHub repositories beneath it and opens a unified workspace.
- **Remote:** choose **Open a remote repository**, select an account repository, and choose **Open selected repository**. Alternatively enter a GitHub URL or `owner/repository` and choose **Open repository URL**.

## 4. Browse your work

Open **Issues**, **Pull requests**, **Actions runs**, or another feature tab. Lists load on first entry. In a unified workspace, use **Repositories** to check which repositories contribute results. Select a row to open its details; drag the divider to resize or choose **Close details** to return to the full list.

Return to **Home** to open another workspace. Assign a colour using the dot on a workspace tab. Open workspaces and supported view preferences are remembered per GitHub account.

## 5. Upgrade later

Install the newer package using the same method and installation scope. Windows updates the existing per-user installation; apt, dnf and Flatpak replace their package payloads. Close the app before upgrading on Linux. Preferences and credentials are retained. There is no automatic update feed, and switching between native packages and Flatpak does not migrate preferences.

Continue with the [Screen guide](https://github.com/callummarshall9/github-desktop-net/wiki/Screen-guide).
