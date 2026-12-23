## 23 December 2026 — Browser Core 0.7.67 / Windows standalone 0.8.7

**Dedicated work window, without automatic focus stealing.** Opening or reusing authorized tabs and ordinary file transfers run in the background. Use the explicit `focus` command with selector `bc:window` only when foreground work is required; check `foreground_confirmed`. Actions that genuinely need an active screen do not silently take over the owner's window. Existing tab consent and local file-folder restrictions continue to apply.

[Mac 0.7.67](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.67-beta.zip) · [Chrome extension 0.7.67](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.67.zip) · [Linux BYO 0.7.67](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.67-beta.tar.gz) · [Windows standalone 0.8.7](https://browser.m2g.pro/downloads/BrowserCore-Windows-Standalone-0.8.7-beta.zip) · [Release manifest / SHA-256](https://browser.m2g.pro/downloads/browser-core-release.json).

Signed beta update v3 publishes 0.7.67-beta for Mac and Linux. Update both the Mac agent and extension; automatic checks are every 8 hours when enabled. The Windows standalone package remains 0.8.7-beta. Chromium focus tests passed; the package sizes and SHA-256 values were independently verified on both HTTPS mirrors. Physical Mac acceptance of this new version is still pending; the earlier file-workflow acceptance does not prove installation of 0.7.67.

---

## 6 December 2026 — Browser Core 0.7.48 / Windows standalone 0.8.7

**New: download → approved local folder → upload in another authorized tab, without repeated system dialogs.** Large files are transferred locally through Native Messaging; file contents do not pass through MCP. Chrome tracks completed downloads and the local agent verifies the saved file. The standalone app uses Playwright for both directions.

[Mac 0.7.48](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.48-beta.zip) · [Extension 0.7.48](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.48.zip) · [Linux 0.7.48](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.48-beta.tar.gz) · [Windows standalone 0.8.7](https://browser.m2g.pro/downloads/BrowserCore-Windows-Standalone-0.8.7-beta.zip) · [Release manifest](https://browser.m2g.pro/downloads/browser-core-release.json).

The owner confirmed the new file workflow on Mac. Real isolated Chromium: 271 MB, matching SHA-256, one file-selection event; standalone Playwright: 16 MiB. 108 Python and 8 download-tracker tests passed. Windows/Linux package device acceptance remains pending; Windows is a separate Chromium application, not attachment to ordinary Chrome/Edge. This is a manual unsigned beta. Signed v2 remains 0.7.23-beta and signed v3 remains 0.7.41-beta. File selection is not proof of completed website upload or publication.

**Setup:** update both agent and extension, approve the folder and tab, grant downloads permission, and for ordinary site buttons configure the browser once not to ask for a save location. The streamed upload path does not require the macOS picker or Accessibility permission. No fixed 256 KiB streamed-upload cap; practical browser/site/OS limits apply. Use `file_download`, `file_download_status` and `file_upload`; never replay an uncertain operation.

[Full setup, action examples and boundaries](file-workflows-0748.md).

---

**Historical release notes below:** older version numbers, tests and limitations describe their dated releases, not the current 0.7.67 beta.

## 3 December 2026 — Mac 0.7.38 / Windows standalone 0.8.6 attended beta

[Mac OneClick 0.7.38](https://m2g.pro/browser-core/downloads/BrowserCore-Mac-OneClick-0.7.38-beta.zip) · [Chrome extension 0.7.38](https://m2g.pro/browser-core/downloads/BrowserCore-Extension-0.7.38.zip) · [Windows standalone 0.8.6](https://m2g.pro/browser-core/downloads/BrowserCore-Windows-Standalone-0.8.6-beta.zip)

- Agent-created tab grants persist across permitted HTTPS redirects; ordinary user tabs remain explicitly scoped. Wider popup and DOM-dialog handling.
- Mac experimental native file picker: observed upload control, user-approved folder, scoped Accessibility permission, verified selection in the same document. No file bytes over MCP.
- Windows standalone: observed upload controls and Chromium file chooser with a local approved folder; **not** native automation of normal Chrome/Edge or Explorer dialogs.
- Shared draft recipes: authenticated server catalog deployed, opt-in contributions of standardized field types only, live DOM matching and verified draft-only replay. No raw page URLs, field values or files in shared recipes. This is not universal self-learning.
- QA: 75 targeted JavaScript permission tests and 30 Python tests, including a real Chromium 16 MiB file-selection test; both download mirrors checked. Physical macOS Accessibility and Windows acceptance remain pending. Website upload completion is separate from file selection.
- Manual unsigned beta; signed automatic update remains 0.7.27. No new Linux package in this release.


## 0.7.36 attended speed beta (2 December 2026)

[Mac OneClick 0.7.36](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.36-beta.zip), [Chrome 0.7.36](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.36.zip), and [Linux BYO](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.36-beta.tar.gz) are available as manually installed previews.

The new worker handles four independent-tab commands concurrently, and the extension adds **`batch_draft`**, **`click_snapshot`** and **`scroll_snapshot`** for fewer MCP round trips. Ten draft fields were approximately 3.7× faster on-page in isolated Chromium QA (not a universal task-speed claim). The hosted control plane now returns compact `execution_status` results while preserving all verified live sessions. [Full instructions and measured performance](fast-browser-workflows-0736.md).

Mac archive SHA-256 `6f4d5bcb377dfc87cb94b722c506478e763f2991931e01b25138c82ebb8243b4`; Chrome SHA-256 `c359ba098737f1c66e84303829aa498e665da366144085a52f99d6a536a2dda9`. Both HTTPS mirrors verified. **Owner Mac installation not yet validated.** Signed automatic updater v3 stays at 0.7.27; isolated Playwright on macOS 13 is a separate open issue.

## 0.7.35 attended beta — one-click Chrome access (2 December 2026)

New optional manual preview: [Mac OneClick 0.7.35](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.35-beta.zip), [Chrome extension 0.7.35](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.35.zip), and [Linux BYO](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.35-beta.tar.gz). The Chrome popup's one **🔓 Разрешить Browser Core — без звука** action grants only the selected tab and agent-created HTTPS tabs; sound remains separate. It enables the virtual cursor and cyan agent-created tab group and moves five granular switches into advanced settings. Browser-granted all-HTTPS permission is required for cross-origin agent-created tabs; owner-opened tabs do not inherit access. Complete details: [one-click scope, install, security and QA](one-click-grants-0735.md).

SHA-256 Mac `774603cd9c4bf32355c451fa15eec0fa1cb0d7dd612e83b5bb51bc67ca42542b`; Chrome `2ff7be44642218070874e2ba63c8f97107dd38cf57f6e38bce204e5cde3c1b20`. Both public mirrors verified. **No live Mac installation confirmation; not a signed stable release.** Signed auto-update remains 0.7.27; separate Mac Playwright issue remains open.

## Optional attended 0.7.34 cross-window and file workspace beta (1 December 2026)

The latest **manual Mac preview** is [BrowserCore-Mac-OneClick-0.7.34-beta.zip](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.34-beta.zip) (SHA-256 `6537e5b4c7981270240ab53eef2fe52deedb21bbc376e74866124f8835ddae9d`). Matching [Chrome extension](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.34.zip) and [Linux BYO](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.34-beta.tar.gz) archives are published and checksum-verified on two mirrors.

Includes verified in-browser text transfer/move between authorized tabs/windows, foreground/cyan agent tab group, and an opt-in single-folder local file workspace controlled from the Mac menu. `file_upload` supports only small files (256 KiB) and verifies local file-input selection, not server-side upload. **Manual installation is required; owner Mac and real external site acceptance not yet verified.** Signed v3 auto-updater remains 0.7.27. [Action examples and permissions](cross-window-files-0734.md).

## Attended 0.7.32 beta — fixes Mac startup blocked by Playwright

An optional **manual unsigned preview** for [Mac](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.32-beta.zip), [Chrome](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.32.zip) and [Linux BYO](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.32-beta.tar.gz). Initial agent connection and user-shared Chrome tabs no longer wait for the Playwright driver; isolated browser/proxy start only when specifically requested, with safe error categories on failure. The update includes privacy-filtered local support summaries.

Verified in isolated automated tests (211 Python, 125 JS, 5 Chromium); **owner Mac physical upgrade/reconnect not yet confirmed**. [Scope and setup](mac-lazy-headless-start-0732.md).

**Production signed automatic updater still offers 0.7.27-beta**. Do not equate this new preview with a validated stable Mac release.

## Privacy notice for 0.7.31 attended Mac preview (1 December 2026)

The currently published 0.7.31 still opens a **raw error log** from its menu; raw exception messages can contain file paths and potentially secrets. For support, use **Сведения о подключении** instead of uploading raw `agent-errors.log`. A separate **staging-only** fix generates a metadata-only private support summary and logs safe exception class names. It passed 197 Python tests but has **not** been installed or released. [Security status](privacy-safe-diagnostics-20261201-staging.md).

## Attended 0.7.31 beta — auto-access for tabs created by Browser Core

Released as a separate unsigned/unnotarized preview for [Mac](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.31-beta.zip), [Chrome](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.31.zip) and [Linux BYO](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.31-beta.tar.gz). The owner explicitly approves the broad Chrome optional HTTPS host permission once, then new tabs created by an explicit Browser Core `open_tab` command inherit agent access automatically, including across domains. **Manually opened tabs and site-created popups are not auto-attached.** Internal Chrome pages, local hosts, IP literals, HTTP and incognito are excluded.

[Detailed instructions and test limitations](agent-created-auto-access-0731.md). Automated source/installer validation passed; owner-Mac installation, Chrome permission UX and end-to-end rollback require acceptance. This preview includes a source correction for earlier 0.7.30 audio-version mismatch, not a verified live audio fix.

**Default signed automatic-update feed remains 0.7.27-beta**, and public default release metadata still separately lists 0.7.23. Do not describe this attended beta as production.

## Attended 0.7.30 preview — visible browser actions (30 November 2026)

**Known issue — 30 November 2026 (0.7.30 attended preview):** The extension's audio path reports version 0.7.30 while its tab announcement reports 0.7.29. The local agent rejects the mismatched audio payload (`CAPTURE_EXTENSION_MISMATCH`). Do not rely on audio capture in this preview. A private staging source fix now uses the installed manifest version for both; synthetic protocol checks and regression tests pass. No corrected package has been published, real Mac/audio acceptance is pending, and the signed update channel is unchanged. Do not weaken the version or consent check. [Scope and status](visible-workspace-flow-0730.md#known-issue--audio-version-consistency).


A separately installed **technical preview**, not the signed production update. Browser Core connects only the user's explicitly allowed Chrome tabs to ChatGPT or Claude. New opt-in virtual cursor marks the element the agent addresses, and optional colored groups collect only tabs created by Browser Core, after owner approval of Chrome `tabGroups`. The Flow feature is a read-only page diagnosis, **not** regional bypass or a VPN.

[Mac 0.7.30](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.30-beta.zip) · [Chrome extension 0.7.30](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.30.zip) · [Setup and test evidence](visible-workspace-flow-0730.md).

**The signed v3 automatic-update feed remains at 0.7.27-beta.** 0.7.30 Mac package is unsigned/unnotarized and has not passed physical Mac install/rollback; real Google Flow generation is not verified. Do not equate this new preview with previously unreleased private RC2 changes.


# Current release — 25 November 2026

**Private RC2 source-only QA — 29 November 2026:** Browser Core connects user-authorized Chrome tabs to ChatGPT or Claude for website actions. A private page-summary reliability correction flags omitted descriptive metadata; 157 Python, 21 recovery and 82 JavaScript checks passed on isolated Linux. No new package, permission, tool or production capability. Mac acceptance and full installer rollback remain unverified. [Status, example and FAQ](mac-0729-rc2-preflight-staging.md#29-november-2026--private-rc2-page-summary-reliability-source-only).


**28 November 2026 — safety guidance:** Browser Core connects Chrome tabs you authorize to ChatGPT or Claude for website actions. In existing attended previews, leave automatic child-tab access/recovery disabled and authorize each intended tab separately until a verified update is available. Private RC2 testing requires separate authorization for browser-created tabs; the opt-in explicit same-site creation path remains under test. This is not a public release or a change to the signed update channel. [Details and limits](mac-0729-rc2-preflight-staging.md#28-november-2026--private-rc2-independent-tab-authorization).

**Private RC2 source-only QA — 28 November 2026:** Browser Core connects user-authorized Chrome tabs to ChatGPT or Claude for website actions. A private installer change prevents overlapping manual and automatic updates in isolated Linux tests (156 Python, 21 recovery and seven JavaScript suites). No new download, permission or capability; full rollback and Mac acceptance remain unverified. [Details and FAQ](mac-0729-rc2-preflight-staging.md#28-november-2026--private-rc2-installer-update-coordination-source-only).

**Private RC2 staging — 28 November 2026:** Browser Core connects user-authorized Chrome tabs to ChatGPT or Claude. Its test snapshot now distinguishes the main page from uninspected embedded forms, without reading those forms or changing permissions. 149 Python tests and 7 Node suites passed in Linux; Mac acceptance and installer rollback remain open. Not released. [Scope and limitations](embedded-frame-scope-staging.md).

**Unreleased Mac 0.7.29 RC2 release identity (26 November 2026):** Browser Core connects user-authorized Chrome tabs to ChatGPT or Claude for website actions. The private staging installer rejects same-version directories with different or missing source/assets, unexpected files or symlinks before activation; it does not overwrite the previous code. 124 Python tests and seven JavaScript suites passed in Linux fixtures. No new archive, no real Mac acceptance; full post-activation rollback and installer/updater coordination remain pending. Not released. [Details and limits](mac-0729-rc2-preflight-staging.md).

**Unreleased Mac 0.7.29 RC2 follow-up (26 November 2026):** Browser Core connects authorized Chrome tabs to ChatGPT or Claude. The private staging installer now asks before switching an existing installation; Later or a failed dialog defers activation, and an unverified post-restart connection no longer reports success. 120 Python tests and seven JS suites passed in isolated fixtures; no new archive, full rollback or real Mac acceptance. [Details and limits](mac-0729-rc2-preflight-staging.md).

**Unreleased P0 confirmed pause:** [Staging correction and limits](p0-pause-reannounce-staging.md). Three simulation cases pass; not in the attended or signed releases. Installed Chrome/Mac unverified.


**Latest attended preview:** Mac/Chrome/Linux **0.7.28-beta**, with P0 operation receipts and P1 Portal Bridge draft-only text transfer. [Mac](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.28-beta.zip) · [Chrome](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.28.zip) · [Linux](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.28-beta.tar.gz). See [preview usage and limitations](p0-p1-portal-bridge-preview.md). Full live owner-Mac acceptance is pending.

**Verified 25 November 2026:** the legacy signed **v2** update feed remains **0.7.23-beta**; the newer signed **v3** feed offers **0.7.27-beta**. Both Ed25519 signatures were verified against the pinned public key. The default download manifest still lists 0.7.23 for Mac/Linux/Chrome. The separately installed 0.7.28 technical preview is not in the signed feed. [Unreleased P0 correction](p0-delegated-tab-isolation-staging.md) is staging-only; it is not part of 0.7.28. Historical descriptions below refer to the dates of those previews, not the current channel state.

**Unreleased P0 native grant scope:** [Queued-command binding](p0-native-grant-scope-staging.md), simulation only; not in 0.7.28. Three historical updater tests remain failing and installed-extension verification is pending.

**Unreleased P0 follow-up:** [Immediate tab access withdrawal](p0-revoke-atomic-staging.md); staging tests only, not in 0.7.28. Installed-extension verification pending.

**Unreleased P1 follow-up:** [Portal Bridge context correction](p1-portal-context-staging.md) is staging-only and not part of 0.7.28. Live Chrome acceptance remains pending.

| Component | Version | Package |
|---|---|---|
| Hosted MCP server | 0.8.4-beta | [Endpoint](https://m2g.pro/browser-core/mcp) |
| Mac installer and agent | 0.7.23-beta | [Mac ZIP](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.23-beta.zip) |
| Chrome extension | 0.7.23 | [Extension ZIP](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.23.zip) |
| Linux BYO worker | 0.7.23-beta | [Linux TAR.GZ](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.23-beta.tar.gz) |
| Windows standalone | 0.8.5-beta | [Windows ZIP](https://browser.m2g.pro/downloads/BrowserCore-Windows-Standalone-0.8.5-beta.zip) |

[Machine-readable manifest](../RELEASE.json) · [SHA-256 checksums](../RELEASE_SHA256.txt) · [Automatic-update protocol](auto-updates.md)

The Mac 0.7.23 full installer and extension have been published and verified on both download mirrors. The signed v2 channel now offers 0.7.23; installed Mac 0.7.22 agents defer updates until there are no active sessions/shared tabs/in-flight commands. Live Mac installation of 0.7.23 remains unverified.

The extension persists user-granted tab intentions in local storage after worker reload; explicit Revoke and Pause remain binding. A full Chrome restart with changed tab IDs still needs separately approved site permission in a future release. No automatic renewal may bypass an explicit Revoke.

The owner's Mac successfully connected Browser Core agent and extension 0.7.22, with approved Instagram tab audio and one 20-second recording prepared. Speech transcription via the connected MCP client remains unverified. This is not evidence of audio transcription or universal browser compatibility.

Windows is a manual-update standalone Chromium beta, with no native existing-Chrome-tab bridge. All Mac desktop packages are unsigned and unnotarized; Python 3.10–3.13 is required. Paid checkout is disabled.

## 0.7.25 historical attended preview — superseded by 0.7.26

An **attended beta preview** introduces same-origin inherited access for tabs created by Browser Core itself, with per-site owner consent:

- [Mac 0.7.25](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.25-beta.zip)
- [Chrome extension 0.7.25](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.25.zip)
- [Linux BYO 0.7.25](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.25-beta.tar.gz)

Historical preview design (not current operating guidance): an owner first shares a parent tab and explicitly enables **child-tab access and recovery** for that particular HTTPS origin in the extension popup. Chrome requests an optional host permission for that one site; the extension never requests all-site access in a single approval. The agent can then call the existing `existing_tab_action` MCP tool with `action="open_tab"`, `tab_handle` set to the parent, `value` set to a same-origin URL and a unique `operation_id`. The result includes `child_tab_handle`, usable with the same existing-tab tools. Older previews also attempted to associate same-site popups; this behavior is not recommended pending a verified update. The parent/child relationship is preserved for reconnection.

The earlier preview was designed to restrict automatic access to the authorized site; do not rely on popup isolation in existing builds (see the safety guidance above). A parent pause propagates to children, and parent revocation/disabled delegation removes all child grants without closing browser tabs. User-granted audio capture remains **per tab** and is never automatically enabled on a child.

**Availability:** source, archive integrity, recovery and synthetic/native bridge checks passed. Real owner-Mac acceptance is pending. The **signed unattended update feed remains at 0.7.23**; 0.7.25 is an attended installer and not yet a server-pushed signed update. Existing 0.7.22 clients do not gain this capability by reading the docs alone.

## 0.7.26 attended preview — delegated child-tab access (20 November 2026)

This preview supersedes the 0.7.25 attended preview. Downloads (each has a .sha256 companion):
[Mac 0.7.26](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.26-beta.zip) ·
[Chrome extension 0.7.26](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.26.zip) ·
[Linux BYO 0.7.26](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.26-beta.tar.gz).

**Historical design of agent-created child tabs (do not enable pending a verified update).** After the owner explicitly shares a parent Chrome tab and enables **child-tab access / auto-recovery** in the extension popup, Chrome asks for host permission for **that exact HTTPS origin only**. The extension requests no blanket host access during installation and no other origin inherits the grant.

For Mac existing-tab automation, use the unchanged `existing_tab_action` MCP tool with `action="open_tab"`, `tab_handle` referring to the parent, `value` set to the target URL on the same origin, and a unique `operation_id`. The response contains a `child_tab_handle`; subsequent snapshots, clicks and form actions use that child handle without another popup grant. Older previews attempted to associate newly opened tabs automatically; do not use that mode pending a verified update.

The original navigation URL, including query parameters, is used for loading the child. Persistent permissions and the model-visible child handle store only the URL origin/path, not the query or fragment. Cross-origin attachment is outside the intended scope. Do not rely on automatic popup isolation in existing builds (see the safety guidance above). Parent pause propagates to children; parent revocation or disabling site delegation revokes all child handles without closing their browser tabs. Audio capture permission and recording require separate consent per tab.

**Status:** isolated tests for same-origin/cross-origin navigation, browser popups, per-site permissions, password/session restrictions, native writer isolation, exactly-once operations, restoration, and signed-updater rollback passed. Both public download mirrors and SHA-256 checksums verified. Real owner-Mac acceptance is still outstanding. The current signed unattended feed remains at **0.7.23**; 0.7.26 is an attended preview and server-triggered signed installation is **not yet active**. Older installed agents/extensions will not gain this capability without upgrading.

## Owner-Mac acceptance checklist — 0.7.26

On 22 November 2026, a live `existing_tabs_list` check on the owner's connected Mac Intel worker reported agent **0.7.26-beta** and explicitly shared Chrome tabs with extension **0.7.26**. This verifies the reported versions, **not** completion of the full owner-Mac acceptance checklist (child-tab delegation, pause/revoke, reconnect and rollback). The signed v2 updater still targets **0.7.23** and cannot deliver the 0.7.26 preview automatically.

1. Before the attended upgrade, finish or pause active browser tasks. Do not close the actual Chrome social-network tabs or sign out of the sites.
2. Download the [0.7.26 Mac OneClick installer](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.26-beta.zip). This ZIP is unsigned/notarized by Apple; do not disable Gatekeeper or other system security. Verify the [.sha256](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.26-beta.zip.sha256) if needed.
3. Launch **Install Browser Core.app** in the extracted archive and follow the on-screen prompts. The existing worker identity and saved encrypted profiles must remain intact. A restart is deferred while a task cannot safely be interrupted.
4. In `chrome://extensions`, confirm the Browser Core unpacked extension points to `~/Library/Application Support/BrowserCore/Extension` and displays **0.7.26**. Do not load the older copy from Downloads.
5. Grant each intended tab individually if Chrome discarded its old extension grant. Keep automatic child-tab access and recovery disabled until a verified update is available.
6. Verify `existing_tabs_list` returns Mac agent **0.7.26-beta**, extension **0.7.26** and the expected tab handles. Exercise a harmless child-tab open, snapshot, pause/resume, then a simulated recovery and explicit revocation. Confirm that unrelated tabs never appear.

**Production acceptance:** do not claim unattended server-push updates until the v3 signed manifest is published by the authorized signing workflow and a real Mac upgrade/reconnect/rollback cycle passes. The 0.7.26 preview does not replace the signed 0.7.23 default.


**Private RC2 staging correction (27 November 2026):** [Unicode-safe page summary](snapshot-unicode-staging.md) prevents malformed UTF-16 in descriptive snapshot output and flags repaired text. 140 Python tests and seven Node test files passed in isolation. Exact draft values unchanged; included in a later private unsigned RC2 candidate, not the earlier archive, public downloads or production. Mac end-to-end validation pending.

**Private RC2 staging correction (28 November 2026):** Browser Core connects authorized Chrome tabs to ChatGPT or Claude for website actions. [Bounded snapshot coverage](snapshot-coverage-staging.md) reports text/action-reference/shadow-root limits and labels the rendered DOM scope; a false truncation flag never proves complete records. 141 Python tests and seven Node suites passed. Private unsigned candidate only, not a public release or attended preview; Mac installation and rollback unverified. Exact Portal Bridge transfer is unchanged.

**Private RC2 staging safety correction (28 November 2026):** Browser Core connects authorized Chrome tabs to ChatGPT or Claude for website actions. [Safer target resolution](target-resolution-staging.md) stops an incomplete search before acting instead of guessing the target. 142 Python tests and seven Node suites passed; Mac installation and rollback unverified. Private unsigned candidate only, not a public release or attended-preview update. Public capabilities and signed channel unchanged.

## 28 November 2026 — RC2 private installer integrity QA (not released)

Browser Core connects the Chrome tabs you authorize to ChatGPT or Claude for website actions. When updating the local browser integration, the installer must preserve existing files and reject incomplete candidate assets before copying them. The consolidated private RC2 candidate includes an internal installer-write hardening correction. Six new regression cases, 148 Python tests total, 21 recovery QA cases and seven JavaScript suites passed in isolated Linux fixtures; all 40 packaged payload files match the source inventory. The private archive is unsigned and unnotarized. Full transactional rollback, service recovery and real macOS acceptance remain unverified. Do not install on a working profile. No new public capability, permission, download or signed update; technical details remain private pending safe release.

[Private staging status and limitations](mac-0729-rc2-preflight-staging.md).

## 29 November 2026 — private RC2 portal final draft readback

Browser Core connects the Chrome tabs you explicitly authorize to ChatGPT or Claude for website actions. When copying form data, a later edit may reset an earlier field. In the private RC2 candidate, all mapped destination values are checked again at completion; disagreement or unavailable verification requests human review without automatic retry or submission. This is a point-in-time draft check, not proof of persistence or server-side saving. The private unsigned consolidated Mac archive includes this and the earlier page-summary correction; 170 Python, 21 recovery and 84 JavaScript checks passed on isolated Linux, and the archive inventory matches. No new public capability, permission, download or signed update. Real macOS installation and full rollback remain unverified. Do not install on a working profile.

[Staging status and limits](mac-0729-rc2-preflight-staging.md#29-november-2026--private-rc2-portal-final-draft-readback).
