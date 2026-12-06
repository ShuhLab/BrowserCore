# Windows standalone beta 0.8.7

Download: https://browser.m2g.pro/downloads/BrowserCore-Windows-Standalone-0.8.7-beta.zip

SHA-256: `dd3fe79dc05de3fa0149348905fdb7ccfeb9f273cab39c5070e6d98980daf68f`

Worker 0.7.48-beta. The standalone application uses a separate Playwright Chromium browser, with encrypted local profile storage and manual takeover for logins. Python 3.10–3.13 must already be installed.

New in this preview: `browser_local_file` supports status, list, download and upload in a user-approved folder. Use a fresh observed control ref, relative filename and unique operation ID. Open a new local session after upgrading. The download event and browser file chooser are handled directly by Playwright, without repeated Explorer dialogs. No file bytes pass through MCP. Check actual website upload separately.

Extract to a user-owned folder. Run as the ordinary user, not administrator:

```powershell
.\installers\windows\check.ps1
.\installers\windows\install.ps1
.\installers\windows\workspace.ps1
.\installers\windows\start.ps1
```

Not included: existing normal Chrome/Edge tab attachment, unattended Windows updater, Authenticode signing or bundled Python. This package passed build verification on Linux; the actual Playwright workflow was tested in isolated Chromium with a 16 MiB file and matching SHA-256. A physical Windows acceptance test remains required. Do not equate this with Windows-certified support.

[Current release](current-release.md) · [File workflow guide](file-workflows-0748.md) · [Signed updates on Mac/Linux](auto-updates.md)
