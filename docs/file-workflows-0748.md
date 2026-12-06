# Browser Core 0.7.48 — download and upload without repeated system dialogs

**Release date:** 6 December 2026. Manual technical beta. The owner confirmed the new workflow on Mac; isolated real Chromium QA verified a 271,152,614-byte download-to-file-selection cycle with matching SHA-256. A separate local Playwright application cycle passed with 16 MiB. Physical Windows/Linux package acceptance and site-specific upload confirmation are separate.

## Install

- [Mac OneClick 0.7.48](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.48-beta.zip)
- [Chrome extension 0.7.48](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.48.zip)
- [Linux BYO 0.7.48](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.48-beta.tar.gz)
- [Windows standalone 0.8.7](https://browser.m2g.pro/downloads/BrowserCore-Windows-Standalone-0.8.7-beta.zip)
- [Public release manifest and SHA-256](https://browser.m2g.pro/downloads/browser-core-release.json)

Both the desktop agent and existing-tab extension must be 0.7.48 or later. Approve the intended tab and a dedicated local file folder. Enable the extension's download-control permission once. For ordinary website download buttons, choose Downloads or the approved folder in Chrome's settings and disable asking for a save location each time. Supported direct same-origin HTTPS download links use Chrome's Downloads API without a save dialog. Browser settings are not silently changed.

## Existing-tab workflow

Use the current authorized worker and a fresh snapshot of the exact source/destination tab. All mutations have a unique operation ID.

1. `file_status` and `file_list` inspect the owner-approved folder.
2. `file_download`: use a freshly observed download-control `bc:` selector. Set value to JSON `{"expected_name":"video.mp4","save_to_workspace":true}`.
3. `file_download_status`: pass `{"download_id":"dl_..."}` using the ID returned by the preceding operation. Check `download_state=complete`, `verified=true` and `saved_to_workspace=true`. While pending, observe status rather than repeating the click.
4. `file_upload`: use a fresh observed destination upload-control selector and value `{"path":"video.mp4"}`. Alternatively use the verified download ID with `source_tab_handle` while the source grant remains valid.
5. The successful selection receipt confirms the chosen file size and protocol. Check the site's own upload/processing status separately before claiming an upload or publication.

Uploads use chunked, locally scoped Native Messaging, a browser File and DataTransfer; no repeated OS picker, general filesystem access or file contents through MCP. The former 256 KiB direct-upload limit is not the streamed-file limit. Browser, OS, memory, disk and website restrictions still apply. A target that cannot be uniquely identified must not be guessed. Pause/revocation, account boundaries and protected dialogs remain authoritative.

If a job returns `WORKER_RESULT_PENDING`, inspect its job status using the returned job ID; do not dispatch the same action again. A possibly dispatched operation is not automatically repeated.

## Standalone application

Use a new local managed Playwright session after upgrading. Windows standalone 0.8.7 contains worker 0.7.48-beta. The `browser_local_file` action supports status, list, download and upload; supply a fresh observed control ref, an approved relative filename and a unique operation ID. Playwright handles the browser download event and file chooser rather than OS dialogs. Windows standalone does not attach to existing ordinary Chrome/Edge tabs. Linux BYO is a separate deployment mode; do not assume local-folder operations are available on every remote worker.

## Other available features

One-click authorized-tab access, visible agent-created tabs, human takeover for logins/CAPTCHA/2FA, cross-window text transfer, draft form batching and custom list/playlist handling remain part of the product. Actual website acceptance, credentials, billing and signed updater acceptance are separate. The signed v2 feed remains 0.7.23-beta and the signed v3 feed remains 0.7.41-beta; these manual packages are not an automatic signed rollout.

## Verification

108 Python tests, 8 download-tracker cases, the real 271 MB extension/native-host/agent file cycle and the separate 16 MiB Playwright cycle passed. Both download mirrors were checked against the package checksums. The Mac owner confirmed the new file workflow worked. This is not a claim of independent security certification or universal website compatibility.
