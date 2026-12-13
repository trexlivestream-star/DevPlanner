# Install Dev Planner 1.0.0

Download the installer and `SHA256SUMS.txt` from the same [private release](https://github.com/trexlivestream-star/DevPlanner/releases). Open PowerShell or Terminal in the download folder. Compare all 64 characters of the digest with the line for your installer, ignoring letter case. Stop if the file is missing from the list or the digest differs.

## Windows 11 x64

1. In PowerShell, run `(Get-FileHash .\DevPlanner-1.0.0-Windows-x64-Setup.exe -Algorithm SHA256).Hash`.
2. Close an earlier release installation. Open the setup file. The installer is unsigned and Windows may ask you to confirm its origin. Proceed only if you recognize and trust this copy.
3. Setup installs **Dev Planner** for your user account in `%LOCALAPPDATA%\Programs\Dev Planner`. It includes the Microsoft WebView2 offline runtime for computers without it.
4. Open **Dev Planner** from Start. Choose **Create your first profile**, then **New Project**. Choose separate local NTFS folders for projects and backups.

To update, quit the app and run the verified newer installer. To uninstall, use **Settings → Apps → Installed apps → Dev Planner**. Keep the release profile in `%APPDATA%\dev.devplanner.release` and your project and backup folders. The uninstaller leaves them in place.

## macOS 14 or later on Apple Silicon

1. In Terminal, run `shasum -a 256 DevPlanner-1.0.0-macOS-arm64.dmg`.
2. Quit Dev Planner. Open the disk image, drag **Dev Planner** to **Applications** and eject the disk image. Launch the copy in Applications.
3. The app uses a local ad-hoc signature without Apple notarization. If macOS asks for confirmation, review the [Apple instructions](https://support.apple.com/en-us/102445). Stop if the file is reported as damaged or unsafe. Keep system protections enabled.
4. Create your first profile and project on local APFS storage. Keep both project and backup folders outside synchronized cloud folders.

To update, quit and replace only the app in Applications. To remove the app, quit and move only the application bundle to Trash. Keep `~/Library/Application Support/dev.devplanner.release` and the separate project and backup folders.

## First launch

A new release installation opens an empty library even on a computer that has the Alpha. Create a test profile and project, quit, reopen and check that your test project returns. Reinstalling the release preserves your release profiles. Each computer has its own data. Installing on another computer does not transfer projects.
