# Get started with Browser Core

## 6 December 2026 — Browser Core 0.7.48 / Windows standalone 0.8.7

**New: download → approved local folder → upload in another authorized tab, without repeated system dialogs.** Large files are transferred locally through Native Messaging; file contents do not pass through MCP. Chrome tracks completed downloads and the local agent verifies the saved file. The standalone app uses Playwright for both directions.

[Mac 0.7.48](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.48-beta.zip) · [Extension 0.7.48](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.48.zip) · [Linux 0.7.48](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.48-beta.tar.gz) · [Windows standalone 0.8.7](https://browser.m2g.pro/downloads/BrowserCore-Windows-Standalone-0.8.7-beta.zip) · [Release manifest](https://browser.m2g.pro/downloads/browser-core-release.json).

The owner confirmed the new file workflow on Mac. Real isolated Chromium: 271 MB, matching SHA-256, one file-selection event; standalone Playwright: 16 MiB. 108 Python and 8 download-tracker tests passed. Windows/Linux package device acceptance remains pending; Windows is a separate Chromium application, not attachment to ordinary Chrome/Edge. This is a manual unsigned beta. Signed v2 remains 0.7.23-beta and signed v3 remains 0.7.41-beta. File selection is not proof of completed website upload or publication.

**Setup:** update both agent and extension, approve the folder and tab, grant downloads permission, and for ordinary site buttons configure the browser once not to ask for a save location. The streamed upload path does not require the macOS picker or Accessibility permission. No fixed 256 KiB streamed-upload cap; practical browser/site/OS limits apply. Use `file_download`, `file_download_status` and `file_upload`; never replay an uncertain operation.

[Full setup, action examples and boundaries](file-workflows-0748.md).

---

**Historical release notes below:** older version numbers, tests and limitations describe their dated releases, not the current 0.7.48 preview.

**28 November 2026 — safety guidance:** Browser Core connects Chrome tabs you authorize to ChatGPT or Claude for website actions. In existing attended previews, leave automatic child-tab access/recovery disabled and authorize each intended tab separately until a verified update is available. Private RC2 testing requires separate authorization for browser-created tabs; the opt-in explicit same-site creation path remains under test. This is not a public release or a change to the signed update channel. [Details and limits](mac-0729-rc2-preflight-staging.md#28-november-2026--private-rc2-independent-tab-authorization).

**Private RC2 source-only QA — 28 November 2026:** Browser Core connects user-authorized Chrome tabs to ChatGPT or Claude for website actions. A private installer change prevents overlapping manual and automatic updates in isolated Linux tests (156 Python, 21 recovery and seven JavaScript suites). No new download, permission or capability; full rollback and Mac acceptance remain unverified. [Details and FAQ](mac-0729-rc2-preflight-staging.md#28-november-2026--private-rc2-installer-update-coordination-source-only).

**Private RC2 staging — 28 November 2026:** Browser Core connects user-authorized Chrome tabs to ChatGPT or Claude. Its test snapshot now distinguishes the main page from uninspected embedded forms, without reading those forms or changing permissions. 149 Python tests and 7 Node suites passed in Linux; Mac acceptance and installer rollback remain open. Not released. [Scope and limitations](embedded-frame-scope-staging.md).

**Unreleased Mac 0.7.29 RC2 release identity (26 November 2026):** Browser Core connects user-authorized Chrome tabs to ChatGPT or Claude for website actions. The private staging installer rejects same-version directories with different or missing source/assets, unexpected files or symlinks before activation; it does not overwrite the previous code. 124 Python tests and seven JavaScript suites passed in Linux fixtures. No new archive, no real Mac acceptance; full post-activation rollback and installer/updater coordination remain pending. Not released. [Details and limits](mac-0729-rc2-preflight-staging.md).

Website: https://browser.m2g.pro/ — use [current release notes](current-release.md) to distinguish the default manifest, signed updates and attended preview. **Verified 25 November 2026:** the legacy signed **v2** update feed remains **0.7.23-beta**; the newer signed **v3** feed offers **0.7.27-beta**. Both Ed25519 signatures were verified against the pinned public key. The default download manifest still lists 0.7.23 for Mac/Linux/Chrome. The separately installed 0.7.28 technical preview is not in the signed feed. [Unreleased P0 correction](p0-delegated-tab-isolation-staging.md) is staging-only; it is not part of 0.7.28. Historical descriptions below refer to the dates of those previews, not the current channel state.

Connect `https://m2g.pro/browser-core/mcp` via OAuth in **ChatGPT or Claude**. The same verified Telegram login grants access to the same Browser Core account and paired devices. For a new worker, use a separate one-time pairing code; do not recreate an existing worker.

## Mac

**Unreleased Mac 0.7.29 RC2 follow-up (26 November 2026):** Browser Core connects authorized Chrome tabs to ChatGPT or Claude. The private staging installer now asks before switching an existing installation; Later or a failed dialog defers activation, and an unverified post-restart connection no longer reports success. 120 Python tests and seven JS suites passed in isolated fixtures; no new archive, full rollback or real Mac acceptance. [Details and limits](mac-0729-rc2-preflight-staging.md).

1. Download [default Mac 0.7.23-beta](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.23-beta.zip). Extract and run `Install Browser Core.app`. This is unsigned beta software; do not disable macOS security globally.
2. It preserves pairing/profiles and installs a user-level signed-update check. Approve a restart only when ready to interrupt a live browser.
3. Chrome → chrome://extensions → Load unpacked. Choose `~/Library/Application Support/BrowserCore/Extension` or the extension-only extracted folder containing `manifest.json`.
4. Permit only the desired tabs in the popup. The extension shows only connected tabs.
5. From now on signed updates run at a two-hour cadence unless disabled in the Mac menu, and restart is deferred while tabs/sessions are in use.

An older Mac 0.7.12-beta agent still works with extension 0.7.14; there is no requirement to re-pair. Auto-updates require the one-time newer installer.

## Linux

Review https://browser.m2g.pro/downloads/install-linux.sh and execute it as an unprivileged user. It installs worker 0.7.23-beta, pins the package SHA-256, and creates a `systemd --user` updater timer. Existing desktop Chrome tabs are not attached by this package.

## Windows

Download [Windows standalone 0.8.5-beta](https://browser.m2g.pro/downloads/BrowserCore-Windows-Standalone-0.8.5-beta.zip). It starts separate Playwright Chromium and requires Python 3.10–3.13. It does not attach to current Chrome/Edge tabs and has no unattended updater or signed EXE.

## Modes and consent

Browser Core connects only the Chrome tabs you authorize to ChatGPT or Claude for website actions. If a shared tab reconnects during preparation of an order or other draft, inspect its actual contents before retrying any uncertain action. The [unreleased grant-scope safeguard](p0-native-grant-scope-staging.md) is staging-only; it is not available in 0.7.28.

Always check `execution_status` and `execution_options`, reuse a suitable live session/approved tab and avoid opening duplicates. Local and BYO use the user's resources; Cloud is limited and ephemeral. A task may include multiple ordinary sends without a new confirmation for every message. Draft-only, stop and no-send instructions remain binding. Never retry an uncertain send automatically.

Users enter passwords, OAuth, 2FA and CAPTCHA in their own browser during handoff, not in chat. Browser-to-server secret transfer is not shipped. Card and Stars checkout are not yet open.

## Connecting a registered provider API key (beta)

Open the provider's authorized browser tab, grant it to Browser Core and select only the credential text. In the extension popup choose the **registered destination** and confirm. The credential is encrypted in the tab and sent through the paired native worker to the private server receiver. The model sees only status. Do not paste the key in the chat or ordinary form-action arguments. The tab stays paused until you remove any secret from the screen and manually resume. Only the separate Community Pilot Telegram destination is currently registered; first real Mac/provider acceptance is pending. The target service and payments are not switched on simply by saving a credential.

## Tab audio for short videos (Mac/Chrome 0.7.22)

Open a short video in an explicitly authorized Chrome tab. In Browser Core's popup, enable optional audio capture permissions and click **Connect audio**. Once connected, click **Record 20 seconds** while the video's own audio is unmuted. A ready clip is not a text transcript; a separate MCP transcription tool call is required. Chrome may show an offscreen audio document in extension diagnostics; the microphone is not used.

If Chrome still shows 0.7.19, inspect the unpacked-extension source directory. Loading it from an old Downloads folder does not receive the managed update. Use `~/Library/Application Support/BrowserCore/Extension`, with a fresh tab grant if Chrome resets the previous permission.

Historical 0.7.22 audio instructions above do not represent current package versions. Signed v2 advertises 0.7.23 and v3 advertises 0.7.27; Windows remains a separate standalone beta.

**Private RC2 staging correction (28 November 2026):** Browser Core connects authorized Chrome tabs to ChatGPT or Claude for website actions. [Bounded snapshot coverage](snapshot-coverage-staging.md) reports text/action-reference/shadow-root limits and labels the rendered DOM scope; a false truncation flag never proves complete records. 141 Python tests and seven Node suites passed. Private unsigned candidate only, not a public release or attended preview; Mac installation and rollback unverified. Exact Portal Bridge transfer is unchanged.

**Private RC2 staging safety correction (28 November 2026):** Browser Core connects authorized Chrome tabs to ChatGPT or Claude for website actions. [Safer target resolution](target-resolution-staging.md) stops an incomplete search before acting instead of guessing the target. 142 Python tests and seven Node suites passed; Mac installation and rollback unverified. Private unsigned candidate only, not a public release or attended-preview update. Public capabilities and signed channel unchanged.

## 28 November 2026 — RC2 private installer integrity QA (not released)

Browser Core connects the Chrome tabs you authorize to ChatGPT or Claude for website actions. When updating the local browser integration, the installer must preserve existing files and reject incomplete candidate assets before copying them. The consolidated private RC2 candidate includes an internal installer-write hardening correction. Six new regression cases, 148 Python tests total, 21 recovery QA cases and seven JavaScript suites passed in isolated Linux fixtures; all 40 packaged payload files match the source inventory. The private archive is unsigned and unnotarized. Full transactional rollback, service recovery and real macOS acceptance remain unverified. Do not install on a working profile. No new public capability, permission, download or signed update; technical details remain private pending safe release.

[Private staging status and limitations](mac-0729-rc2-preflight-staging.md).
