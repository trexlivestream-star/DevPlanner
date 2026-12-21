# Install Dev Planner 1.1.0

Use the installer for the first update from 1.0.0 or a 1.1.0 preview with disconnected updates. Download the file for your computer and `SHA256SUMS.txt` from the same release. Save your drafts and quit Dev Planner completely, including the tray or menu bar app. Keep your previous installer and a verified local copy of your profiles, settings, framework library and project folders.

## Windows 11 x64

1. Compare the result of `(Get-FileHash .\DevPlanner-1.1.0-Windows-x64-Setup.exe -Algorithm SHA256).Hash` in PowerShell with all 64 characters of the matching checksum. Stop on any difference.
2. Run setup as the same Windows user. Microsoft Edge WebView2 Runtime must already be installed on Windows 11. If it is missing, setup explains why it stopped and leaves the installation folder unchanged. Setup does not include or download the runtime. It has no Authenticode publisher signature. Keep Windows protections enabled.
3. Open **Dev Planner** from Start. The default library stays in `%APPDATA%\dev.devplanner.release`. An installation explicitly linked to an earlier working library retains that choice across updates. Close the development app before opening that library in the installed app. Local view preferences such as the Overview layout can differ between the two apps.

## macOS 14 or later on Apple Silicon

1. Compare the result of `shasum -a 256 DevPlanner-1.1.0-macOS-arm64.dmg` in Terminal with the matching checksum. Stop on any difference.
2. Open the disk image and replace only the Dev Planner app in Applications. Eject the image and launch the installed copy from the same macOS account. The app bundle restricts access to its owner. This build uses a local ad-hoc signature without Apple notarization. If verification fails, stop and keep system protections enabled.
3. Keep the release library in `~/Library/Application Support/dev.devplanner.release` and your project folders in place.

## After the update

Check **App Settings** for version 1.1.0. Choose your existing profile and check the project list, settings and backups. If something is missing, quit, check which app and profile you opened, and keep both the current files and the safety copy intact. Avoid creating a replacement project or overwriting the original data.

The app and a project's framework are updated separately. Choose **Later** to keep using the current project rules. To review a change later, open **Project Settings → Framework → Change framework**. Review the affected paths and optional skill before confirming. Each computer keeps its own project library.

## Future versions

Open a profile and go to **App Settings → This device → Check now**. Daily checks are on by default and can be disabled. Dev Planner reads the release information from GitHub over HTTPS. GitHub receives normal connection information such as your IP address. Dev Planner sends no projects, account lists or profile data.

Choose **Install** in the sidebar or **Install update** in Settings. The app downloads only your platform package. If a download or its signature check fails, keep the current installation and retry later. **Keep editing** cancels the restart without discarding drafts. The Mac `.app.tar.gz` and `latest.json` files are for the built-in updater. Use the disk image for a manual Mac installation.

If you remove the app, quit it first. On Windows use **Settings → Apps → Installed apps → Dev Planner**. On macOS remove only the app from Applications. Keep your library, project folders and backups.
