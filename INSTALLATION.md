# Install Dev Planner

[Open the latest release](https://github.com/trexlivestream-star/DevPlanner/releases/latest) and expand **Assets**. Download the file for your computer and `SHA256SUMS.txt` from the same release. The version number appears in the filename.

Already using Dev Planner? See [Update an existing installation](#update-an-existing-installation) first.

## Windows 11 (x64)

1. Choose the file ending in `Windows-x64-Setup.exe`. Microsoft Edge WebView2 Runtime must already be installed. If it's missing, setup stops before changing the installation folder.
2. Open PowerShell in your download folder. Run the command below and find the row for the installer you downloaded.

   ```powershell
   Get-FileHash -Algorithm SHA256 -Path .\DevPlanner-*-Windows-x64-Setup.exe | Format-List Path, Hash
   ```

3. Compare all 64 characters of the hash with the line for that filename in `SHA256SUMS.txt`. Uppercase and lowercase are equivalent. If they differ, stop.
4. Run the installer and open **Dev Planner** from Start. The installer has no Windows publisher signature. Keep Windows security protections enabled.

## macOS 14 or later (Apple Silicon)

1. Choose the file ending in `macOS-arm64.dmg`. The `.app.tar.gz` file is for the built-in updater.
2. Open Terminal in your download folder and run the command below.

   ```sh
   shasum -a 256 DevPlanner-*-macOS-arm64.dmg
   ```

3. Compare all 64 characters with the line for that filename in `SHA256SUMS.txt`. If they differ, stop.
4. Open the disk image, drag **Dev Planner** to **Applications**, eject the image and launch the app. This personal build is signed locally and has no Apple notarization. If macOS blocks it, stop and leave system protections enabled.

## Open your first project

Choose **Create your first profile**, then **New Project**. Follow the [first project guide](https://github.com/trexlivestream-star/DevPlanner#start-your-first-project) for the setup steps and a prompt you can paste into your coding agent.

## Update an existing installation

Save your work. Keep the previous installer and a verified local copy of your project folders and app data, including profiles, settings and the framework library.

1. Open a profile and go to **App Settings → This device → Check now**. Daily checks are on by default. You can turn them off here. GitHub receives normal connection information such as your IP address. Update checks don't send your projects or profiles.
2. When a new version appears, choose **Install** in the sidebar or **Install update** in Settings. Dev Planner checks the package signature and version before restarting. Choose **Keep editing** if you need more time. If verification fails, keep your current installation.
3. If your copy has no update connection, quit Dev Planner completely, including the tray or menu bar app. Follow the steps above using the same account. On Mac, replace only the app in Applications.
4. Reopen your existing profile. Check the version in **App Settings** and confirm that your projects are listed. If anything is missing, quit and check which profile and app you opened before making changes.

Your projects keep their own rules. To review a newer set, open **Project Settings → Framework**. Inspect the proposed changes before confirming. You can keep your current files and come back later.

## Where app data lives

- Windows uses `%APPDATA%\dev.devplanner.release` by default. If your installation already uses a working library, it keeps that choice.
- macOS uses `~/Library/Application Support/dev.devplanner.release`.

Your project folders are separate. To remove the app, quit it first. Use **Settings → Apps → Installed apps → Dev Planner** on Windows or remove the app from Applications on Mac. Keep your library, project folders and backups.
