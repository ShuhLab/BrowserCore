# Browser Core — your browser, under your control

## Related project: M2G Connect

**M2G Connect 0.4.5.12 public beta** is a separate Chrome extension that displays a consenting, verified Avito seller's Telegram contact in the listing's contact block. Buyers start with 50 contacts; repeat openings are free. Seller settings are collapsed by default.

[M2G Connect website](https://m2g.pro/connect/) · [Guide and setup](docs/m2g-connect/README.md) · [Инструкция на русском](docs/m2g-connect/README.ru.md) · [Download extension 0.4.5.12](https://m2g.pro/connect/releases/m2g-connect-0.4.5.12.zip). M2G Connect uses its own version numbers and manual installation; Browser Core releases continue below.

## 25 December 2026 — Signed Browser Core 0.7.76 beta

[Mac 0.7.76](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.76-beta.zip) · [Chrome extension 0.7.76](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.76.zip) · [Linux BYO 0.7.76](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.76-beta.tar.gz) · [Signed release manifest](https://browser.m2g.pro/downloads/browser-core-release.json).

A verified native radio/checkbox can now be activated through its uniquely associated, visible HTML label when the input itself is covered by that label. RuTube playlist selection supports the exact newly exposed, linked listbox of the modal's playlist combobox. Unrelated overlays, outside dialogs and unapproved controls remain blocked; existing select and access regression tests passed. Physical 0.7.75 work-window focus and the first real RuTube Short receipt were confirmed; 0.7.76 scheduling/playlist acceptance on Mac remains pending.

## 25 December 2026 — Signed Browser Core 0.7.75 beta

[Mac 0.7.75](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.75-beta.zip) · [Chrome extension 0.7.75](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.75.zip) · [Linux BYO 0.7.75](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.75-beta.tar.gz) · [Signed release manifest](https://browser.m2g.pro/downloads/browser-core-release.json).

Fixed the reproduced tab-group regression: Chrome's group creation defaults to the current window unless the target window is explicit. On the physical Mac, the advertised work window and the actual grouped tab's window differed. In isolated Chromium the old code reproduced that exact relocation; 0.7.75 explicitly binds new groups to the verified work window, validates existing groups and checks the physical tab after grouping. Fresh root, child, legacy misplaced-root recovery and real foreground tests passed, with ungranted windows unchanged. See [Chrome Tabs API: group](https://developer.chrome.com/docs/extensions/reference/api/tabs#method-group). Both signed mirrors are verified; physical 0.7.75 and actual RuTube upload acceptance remain pending.

## 25 December 2026 — Signed Browser Core 0.7.74 diagnostic beta

[Mac 0.7.74](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.74-beta.zip) · [Chrome extension 0.7.74](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.74.zip) · [Linux BYO 0.7.74](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.74-beta.tar.gz) · [Signed release manifest](https://browser.m2g.pro/downloads/browser-core-release.json).

This diagnostic release reports exact foreground, URL match and work-window evidence for a still-authorized tab, and identifies the stage of an uncertain migration. It does not disclose other windows' URLs, titles, identities or contents, and does not change picker safety guards. Isolated Chromium tests verify inactive and wrong-URL detection, foreground readback, privacy, and revoked/paused blocking. Both mirrors are verified; physical 0.7.73 was installed successfully but the original live picker issue remained. This is diagnostic, not a confirmed RuTube fix.

## 25 December 2026 — Signed Browser Core 0.7.73 beta

[Mac 0.7.73](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.73-beta.zip) · [Chrome extension 0.7.73](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.73.zip) · [Linux BYO 0.7.73](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.73-beta.tar.gz) · [Signed release manifest and SHA-256](https://browser.m2g.pro/downloads/browser-core-release.json).

On explicit work-window focus, a previously agent-created root tab with a still-valid exact grant but missing work-window evidence can be relocated to a dedicated verified work window. Existing personal or ungranted tabs are not moved or adopted; pinned, paused, revoked and ambiguous identities remain blocked. Per-grant work-window evidence is saved for future update handoffs. Isolated Chromium migration and previous window recovery tests passed; the full in-place extension reload test was inconclusive in the isolated harness. Physical 0.7.72 auto-update was verified on Mac, but the live Studio focus failure persisted. Both signed 0.7.73 mirrors are verified; physical 0.7.73 and RuTube receipt acceptance are pending. No new permissions or arbitrary desktop control. Windows remains 0.8.7-beta.

## 25 December 2026 — Signed Browser Core 0.7.72 beta

[Mac 0.7.72](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.72-beta.zip) · [Chrome extension 0.7.72](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.72.zip) · [Linux BYO 0.7.72](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.72-beta.tar.gz) · [Signed release manifest and SHA-256](https://browser.m2g.pro/downloads/browser-core-release.json).

This beta fixes recovery and explicit focus of the dedicated browser work window when the cached window reference is lost. Recovery is scoped to the exact agent-created grant, window ID, tab and origin; it does not search for or take control of unrelated personal windows. Isolated Chromium regression tests and package integrity checks passed. Both official HTTPS mirrors now serve immutable versioned artifacts, and the pinned Ed25519 signed v3 update channel has advanced to 0.7.72-beta. Compatible enabled Mac/Linux agents check automatically every eight hours; the Mac extension and agent update together. Windows remains 0.8.7-beta.

**Acceptance boundary:** the signed publication is verified. Physical Mac installation of 0.7.72 and RuTube's server-side acceptance of the uploaded file must be checked separately. Being able to select a local file does not establish a completed website upload. The local desktop application-launch pilot remains a separately consent-scoped research feature, not general remote desktop control.

---

## 24 December 2026 — Desktop-control research pilot (Mac)

Browser Core is expanding from consent-scoped browser automation toward separately authorized desktop workflows. The attended 0.7.71 Mac candidate includes a local, opt-in application-launch pilot (Calculator and TextEdit only), one-shot permissions, expiry and revocation, and a private action journal. It does not expose a general shell, arbitrary file access or unrestricted remote desktop control. The agent and browser extension have reconnected on an attended Mac test and a live browser publication workflow passed; physical acceptance of the desktop launch and the separate remote Desktop MCP route is still pending. This is not a generally released desktop-control feature.

**Intel Mac transition:** [OpenAI's official notice](https://help.openai.com/en/articles/20001756-end-of-intel-mac-support-for-chatgpt-and-codex) states that official support for its Intel Mac desktop app, Codex CLI and IDE extension ends January 15, 2027; existing installations are not planned to be disabled. Browser Core's own user-scoped agent is a separate application and does not depend on the ChatGPT desktop app for its existing browser workflow. Intel/macOS compatibility of new desktop functions will be reported after device-specific testing.

The research pilot remains separately scoped; the current signed beta is described above. [Current release manifest and downloads](https://browser.m2g.pro/downloads/browser-core-release.json).

---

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

[Full setup, action examples and boundaries](docs/file-workflows-0748.md).

---

**Historical release notes below:** older version numbers, tests and limitations describe their dated releases, not the current signed beta described above.

## 3 December 2026 — Mac 0.7.38 / Windows standalone 0.8.6 attended beta

[Mac OneClick 0.7.38](https://m2g.pro/browser-core/downloads/BrowserCore-Mac-OneClick-0.7.38-beta.zip) · [Chrome extension 0.7.38](https://m2g.pro/browser-core/downloads/BrowserCore-Extension-0.7.38.zip) · [Windows standalone 0.8.6](https://m2g.pro/browser-core/downloads/BrowserCore-Windows-Standalone-0.8.6-beta.zip)

- Agent-created tab grants persist across permitted HTTPS redirects; ordinary user tabs remain explicitly scoped. Wider popup and DOM-dialog handling.
- Mac experimental native file picker: observed upload control, user-approved folder, scoped Accessibility permission, verified selection in the same document. No file bytes over MCP.
- Windows standalone: observed upload controls and Chromium file chooser with a local approved folder; **not** native automation of normal Chrome/Edge or Explorer dialogs.
- Shared draft recipes: authenticated server catalog deployed, opt-in contributions of standardized field types only, live DOM matching and verified draft-only replay. No raw page URLs, field values or files in shared recipes. This is not universal self-learning.
- QA: 75 targeted JavaScript permission tests and 30 Python tests, including a real Chromium 16 MiB file-selection test; both download mirrors checked. Physical macOS Accessibility and Windows acceptance remain pending. Website upload completion is separate from file selection.
- Manual unsigned beta; signed automatic update remains 0.7.27. No new Linux package in this release.


## 2 December 2026 — Browser Core 0.7.36 speed preview

Browser Core 0.7.36 introduces faster Chrome workflows without removing safety checks: **`batch_draft`** fills 2–12 observed form fields in one call with a final all-fields readback; **`click_snapshot`** and **`scroll_snapshot`** combine an action and refreshed DOM observation; and the local worker handles up to four independent-tab WebSocket jobs concurrently while preserving each tab's own operation ordering and durable receipts.

**Measured in isolated Chromium QA:** ten draft fields took around 4.65 s with sequential verification and around 1.25 s with the batch path (**~3.7× faster inside the page**). Synthetic MCP status responses were **16.6× smaller**; the optimized compact response is already deployed on the hosted control plane. **This is not a verified 10–15× acceleration for arbitrary end-to-end tasks.** A repeatable scenario on the owner's updated Mac is required.

[Mac 0.7.36 attended beta](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.36-beta.zip) · [Chrome extension 0.7.36](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.36.zip) · [Linux BYO preview](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.36-beta.tar.gz) · [Fast-workflow guide with commands](docs/fast-browser-workflows-0736.md).

**Boundary:** Manual unsigned/unnotarized preview; **no Mac installation confirmed**. Signed v3 auto-update remains 0.7.27-beta. The macOS 13 isolated Playwright session issue is tracked separately. Browser passwords, cookies, OTP, tab-audio and unrestricted filesystem access remain protected; `click_snapshot` cannot submit forms.


## 2 December 2026 — One-click Chrome access, 0.7.35 attended beta

The Chrome extension now has one primary button: **🔓 Разрешить Browser Core — без звука**. One user click requests Chrome's optional HTTPS and tab-group permissions, grants **only the exact selected tab** and automatically enables access to HTTPS tabs that Browser Core creates itself. The virtual cursor and cyan **🤖 Browser Core** group are enabled; manually opened tabs are still not shared automatically. Audio capture and Mac file folders require separate owner consent. Pause, human takeover and revoke remain visible; advanced toggles are collapsed.

[Mac 0.7.35 installer](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.35-beta.zip) · [Chrome 0.7.35 extension](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.35.zip) · [Permissions and security guide](docs/one-click-grants-0735.md).

QA: 237 Python tests passed on a complete rerun, 158 JavaScript tests across twelve suites, and real Chromium popup layout checks. **The beta has not yet been installed or confirmed on the owner's Mac.** Published packages and SHA-256 manifests were verified on two public download mirrors. The Mac app is unsigned/unnotarized, the production signed updater remains at 0.7.27-beta, and the known macOS 13 isolated Playwright error is separate.


## 1 December 2026 — Browser Core 0.7.34: cross-window transfer and owner-approved files

**Attended Mac beta** adds direct in-browser `transfer_text` and `move_text` actions between two independently granted Chrome tabs/windows. The source text remains within the local Chrome extension; password/private fields are rejected, and an uncertain or partially completed move is not retried. Agent-created tabs become active and visible and can join an opt-in cyan `🤖 Browser Core` Chrome tab group; ordinary user tabs remain unchanged.

On the Mac, the menu can create or select a **single owner-approved file-exchange folder**. The worker may list/read/write/copy/move within that folder, save an approved tab's visible text to a file, and select files **up to 256 KiB** in an authorized site's HTML file input. Larger uploads still need the human file picker; selected input is not proof of server-side upload. No arbitrary disk or clipboard access is granted.

[Mac 0.7.34 attended preview](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.34-beta.zip) · [Chrome extension](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.34.zip) · [Linux BYO](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.34-beta.tar.gz) · [User guide and MCP action examples](docs/cross-window-files-0734.md).

**QA:** 232 Python tests, 143 JavaScript tests and 8 real Chromium checks passed in staging. Public archives and checksums were verified on two HTTPS mirrors. **Owner Mac installation and live transfer/file acceptance are still pending.** Manual beta is unsigned; production signed auto-update v3 stays at **0.7.27-beta**. The separate isolated-browser Playwright issue is not fixed by this feature release.


## 1 December 2026 — attended Mac 0.7.32: Chrome worker no longer waits for Playwright

After upgrading the owner's Mac to 0.7.31, launchd reported a running process and the status PID matched, but the worker remained **starting** for 319+ seconds, without a network heartbeat. Startup used to block on Playwright before initializing native Chrome-tab control. That is a plausible cause, not a confirmed on-device trace.

A separate **0.7.32 attended beta** defers the Playwright driver and local proxy until an isolated browser or web fetch is requested. The user-shared Chrome bridge can connect independently, even if Playwright fails. It also includes private metadata-only support diagnostics instead of displaying raw stderr logs. All existing user grants and pairing are designed to remain intact. **211 Python, 125 JS and 5 isolated Chromium checks passed**; real owner-Mac installation and reconnect are still to be verified.

[Mac 0.7.32 download](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.32-beta.zip) · [Chrome 0.7.32](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.32.zip) · [Linux BYO 0.7.32](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.32-beta.tar.gz) · [Release guide and limitations](docs/mac-lazy-headless-start-0732.md).

**Version boundaries:** This is an unsigned/unnotarized manual beta, not production. The signed automatic-update feed remains at **0.7.27-beta**; the live hosted MCP service has not changed. The 0.7.32 Mac's actual connection status must be checked after attended installation.


## 1 December 2026 — privacy-safe support diagnostics (source-only staging)

Browser Core connects the Chrome tabs you authorize to ChatGPT or Claude. An audit of its Mac error-reporting workflow identified that **the currently available 0.7.31 preview still opens a raw `agent-errors.log`**, which may expose the macOS account name and potentially sensitive exception text if shared. A user-provided historical log (ending at 0.7.12) showed no obvious secrets but did show local path metadata and old connection/module errors. It **does not** diagnose a new 0.7.31 connection failure.

A private staging patch replaces the raw menu-log view with a **strictly allowlisted, private (0600) support summary**, and logs only exception classes rather than raw traceback/message data. **197 Python tests passed**, including seven new privacy-focused checks. **This patch has not been installed, published as a new binary or pushed to signed auto-update; existing releases are unchanged.**

**Current recommendation:** for Mac connection issues, share only **Browser Core → Сведения о подключении**, not the raw `agent-errors.log`, cookies or `device.json`. [Status, known risk and staging patch](docs/privacy-safe-diagnostics-20261201-staging.md).


## 30 November 2026 — attended preview 0.7.31: automatic access to agent-created tabs

Browser Core lets ChatGPT or Claude act in Chrome tabs the owner authorizes. **New 0.7.31** can attach tabs on **other public HTTPS websites automatically when Browser Core itself explicitly creates them**. The owner must first share one starting tab, then enable **🌐 Автодоступ к новым вкладкам агента** in the extension and approve **Chrome's broad all-HTTPS optional host permission once**. This is a genuine broad technical Chrome permission, but Browser Core's implementation attaches only explicitly agent-created tabs. Tabs opened manually or by unrelated site popups remain unshared.

The user can pause, revoke the parent, or turn the setting off to revoke globally delegated child handles. HTTP, IP literals, localhost, internal pages and incognito are not auto-attached. Automatic file access, publication, payments or logins are not implied.

[Mac 0.7.31 preview](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.31-beta.zip) · [Chrome 0.7.31](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.31.zip) · [Linux BYO 0.7.31](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.31-beta.tar.gz) · [Setup, security and tests](docs/agent-created-auto-access-0731.md).

**Status:** immutable separately installed preview; 190 Python and 125 JS checks passed. Real owner-Mac/Chrome acceptance, Apple signing and production update/rollback are outstanding. The **signed automatic-update feed remains at 0.7.27-beta**. This preview also carries the source-level 0.7.30 version-reporting correction, but physical audio testing is still pending. No production service or installed browser was changed.


## 30 November 2026 — attended preview 0.7.30: visible browser actions + Google Flow diagnosis

**Known issue — 30 November 2026 (0.7.30 attended preview):** The extension's audio path reports version 0.7.30 while its tab announcement reports 0.7.29. The local agent rejects the mismatched audio payload (`CAPTURE_EXTENSION_MISMATCH`). Do not rely on audio capture in this preview. A private staging source fix now uses the installed manifest version for both; synthetic protocol checks and regression tests pass. No corrected package has been published, real Mac/audio acceptance is pending, and the signed update channel is unchanged. Do not weaken the version or consent check. [Scope and status](docs/visible-workspace-flow-0730.md#known-issue--audio-version-consistency).


Browser Core connects the Chrome tabs you **explicitly authorize** to ChatGPT or Claude for website actions. The new **0.7.30** attended beta adds an **opt-in virtual cursor** which visually marks agent commands inside those tabs, and optional **🤖 Browser Core** colored grouping for tabs explicitly created by the agent. This does **not** operate the system mouse, show passwords, read unshared tabs, or prove that a website accepted a submission. Groups require a separate Chrome `tabGroups` permission granted by the owner in the extension popup.

Google Flow adds a **read-only availability diagnosis on a separately shared Flow tab**; it does **not** bypass Google's geographic policy, replace a VPN/proxy, change the IP or guarantee generation.

[Mac preview 0.7.30](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.30-beta.zip) · [Chrome extension preview 0.7.30](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.30.zip) · [setup, safety, QA and limitations](docs/visible-workspace-flow-0730.md).

**Version boundaries:** This is a separate **unsigned/unnotarized attended technical preview**, source-tested but **not yet installed or accepted on the owner's Mac**. The production signed automatic updater remains **0.7.27-beta**, and earlier private RC2 reliability corrections are **not implied to be shipped or production-tested** by this independently staged preview. Neither production server nor live payments were changed.




## 29 November 2026 — private RC2 portal final draft readback

Browser Core connects the Chrome tabs you explicitly authorize to ChatGPT or Claude for website actions. When copying form data, a later edit may reset an earlier field. In the private RC2 candidate, all mapped destination values are checked again at completion; disagreement or unavailable verification requests human review without automatic retry or submission. This is a point-in-time draft check, not proof of persistence or server-side saving. The private unsigned consolidated Mac archive includes this and the earlier page-summary correction; 170 Python, 21 recovery and 84 JavaScript checks passed on isolated Linux, and the archive inventory matches. No new public capability, permission, download or signed update. Real macOS installation and full rollback remain unverified. Do not install on a working profile.

[Staging status and limits](docs/mac-0729-rc2-preflight-staging.md#29-november-2026--private-rc2-portal-final-draft-readback).


**28 November 2026 — safety guidance:** Browser Core connects Chrome tabs you authorize to ChatGPT or Claude for website actions. In existing attended previews, leave automatic child-tab access/recovery disabled and authorize each intended tab separately until a verified update is available. Private RC2 testing requires separate authorization for browser-created tabs; the opt-in explicit same-site creation path remains under test. This is not a public release or a change to the signed update channel. [Details and limits](docs/mac-0729-rc2-preflight-staging.md#28-november-2026--private-rc2-independent-tab-authorization).

**Private RC2 source-only QA — 28 November 2026:** Browser Core connects user-authorized Chrome tabs to ChatGPT or Claude for website actions. A private installer change prevents an attended update from proceeding while the automatic updater holds the same lock, and vice versa, in isolated Linux tests. Seven new cases passed; 156 Python, 21 recovery and seven JavaScript suites passed. No new public package, permission or capability. Full rollback and real macOS acceptance remain unverified. [Details and FAQ](docs/mac-0729-rc2-preflight-staging.md#28-november-2026--private-rc2-installer-update-coordination-source-only).

**Private RC2 staging — 28 November 2026:** Browser Core connects user-authorized Chrome tabs to ChatGPT or Claude. Its test snapshot now distinguishes the main page from uninspected embedded forms, without reading those forms or changing permissions. 149 Python tests and 7 Node suites passed in Linux; Mac acceptance and installer rollback remain open. Not released. [Scope and limitations](docs/embedded-frame-scope-staging.md).

**Private RC2 package acceptance (26 November 2026):** Browser Core connects user-authorized Chrome tabs to ChatGPT or Claude for website actions. Private Mac RC2 packaging now rejects mismatched payload inventories before writing an archive. A consolidated unsigned candidate has passed exact payload verification and 139 Python tests, seven JS suites and 37 isolated Chromium scenarios; it is not a public download or signed update. Real Mac acceptance and complete installer rollback remain open. Do not install it on an active profile. [Details and limitations](docs/mac-0729-rc2-preflight-staging.md#consolidated-private-rc2-package-acceptance-26-november-2026).

**Unreleased RC2 — conservative tab recovery (26 November 2026):** Browser Core connects user-authorized Chrome tabs to ChatGPT or Claude for website actions. In private RC2 staging, recovery now stops when the original tab cannot be identified unambiguously. Select and authorize the intended tab again instead of continuing in another one. Same-browser reload and full restart have separate checks. No new permissions; not part of 0.7.28 or the signed channel. 134 Python tests and 76 JavaScript cases (7 suites) passed in isolated fixtures. Installed Chrome/Mac and full installer rollback remain unverified. [Details](docs/p1-portal-context-staging.md#26-november-2026--conservative-tab-recovery-private-rc2).

**Private staging only — Portal Bridge record guard (26 November 2026):** Browser Core connects user-authorized Chrome tabs to ChatGPT or Claude for website actions. A portal can change the displayed order without changing its URL. The RC2 prototype can check an explicitly confirmed visible order/record label before preparing a text draft and stop on a mismatch. This is not in 0.7.28 or the signed channel. No submission, files, payment, or new permissions; real Mac/native acceptance and full installer rollback are still pending. [Evidence, example and limits](docs/p1-portal-context-staging.md).

**Unreleased Mac 0.7.29 RC2 release identity (26 November 2026):** Browser Core connects user-authorized Chrome tabs to ChatGPT or Claude for website actions. The private staging installer rejects same-version directories with different or missing source/assets, unexpected files or symlinks before activation; it does not overwrite the previous code. 124 Python tests and seven JavaScript suites passed in Linux fixtures. No new archive, no real Mac acceptance; full post-activation rollback and installer/updater coordination remain pending. Not released. [Details and limits](docs/mac-0729-rc2-preflight-staging.md).

**ChatGPT and Claude** can automate individually authorized Chrome tabs, a personal Linux VPS or limited Hosted Cloud via [Browser Core MCP](https://m2g.pro/browser-core/mcp). Users may intervene for logins, CAPTCHA and 2FA.

**Current status: technical beta.** Paid checkout and browser-to-server credential provisioning are not yet enabled. Free beta access is not a promise of unlimited or permanently free Local/BYO usage.

## Historical attended preview: 0.7.28 — P0 reliability + P1 Portal Bridge

**Unreleased Mac 0.7.29 RC2 follow-up (26 November 2026):** Browser Core connects authorized Chrome tabs to ChatGPT or Claude. The private staging installer now asks before switching an existing installation; Later or a failed dialog defers activation, and an unverified post-restart connection no longer reports success. 120 Python tests and seven JS suites passed in isolated fixtures; no new archive, full rollback or real Mac acceptance. [Details and limits](docs/mac-0729-rc2-preflight-staging.md).

**Unreleased Mac 0.7.29 RC2 (26 November 2026):** [Installer preflight](docs/mac-0729-rc2-preflight-staging.md) preserves the active release until candidate dependency and smoke checks pass in isolated tests. 115 Python and 66 JS tests pass; post-activation rollback and real Mac acceptance are pending. Historical three updater test failures were addressed in the consolidated candidate without relaxing the permission gate. Do not install RC2 on a working profile.

**Unreleased P0 confirmed pause (25 November 2026, staging only):** [Pause acknowledgement after grant refresh](docs/p0-pause-reannounce-staging.md) blocks subsequent queued fills in the simulated native bridge. Not in 0.7.28; installed Chrome/Mac unverified. Three historical updater tests still fail.


**Unreleased P0 native grant scope (25 November 2026, staging only):** [Queued-command binding](docs/p0-native-grant-scope-staging.md) prevents queued actions crossing a changed grant and treats late results as uncertain. Three pre-existing historical updater tests still fail; real Chrome acceptance pending. Not in 0.7.28.

**Unreleased P0 tab access withdrawal (25 November 2026, staging only):** [Immediate withdrawal guard](docs/p0-revoke-atomic-staging.md) prevents new commands during access cleanup and stale grant announcements; already dispatched actions may still finish. Not in 0.7.28; installed-extension verification pending.

**Unreleased P0 native connection isolation (25 November 2026, staging only):** [Connection-bound commands and results](docs/p0-native-port-isolation-staging.md) reject stale messages after reconnect. Mocked tests passed; installed-extension restart and uncertain-outcome reconciliation remain pending. Not in 0.7.28.

**Unreleased P0 browser command overlap guard (25 November 2026, staging only):** [Same-tab command isolation](docs/p0-native-single-flight-staging.md) rejects overlapping remote commands while a previous handler is active. Installed-extension timeout/restart verification pending; not in 0.7.28.

**Unreleased P0 tab queue lifecycle (25 November 2026, staging only):** [Idle lock cleanup](docs/p0-tab-lock-lifecycle-staging.md) eliminates retained queue locks in isolated churn tests. Not in 0.7.28; Mac endurance test pending.

**Unreleased P0 dropdown safety (25 November 2026, staging only):** [Safe dropdown selection](docs/p0-select-guard-staging.md) stops on ambiguous or disabled options and checks that the requested option remains selected. Not in public 0.7.28; installed-extension acceptance pending.

**Unreleased P0 — staging only:** [DOM edit guard](docs/p0-dom-edit-staging.md) refuses unsafe writes after editability/focus changes or native value rejection. Isolated Chromium tests passed; live acceptance pending, not included in 0.7.28.

**Unreleased P0 Portal Bridge replay safety (25 November 2026):** [Replay scope and verification](docs/p0-portal-replay-staging.md) — current grants and document context checked before cached apply; status is historical. Staging only, not in 0.7.28.

**Unreleased P0 receipt safety correction (25 November 2026):** [Receipt scope and verification](docs/p0-receipt-scope-staging.md) — current grant and lineage required for cached replay; failed records cannot claim verified success. Staging only, not in 0.7.28.

**Unreleased P1 safety correction — staging only (25 November 2026):** [Portal Bridge context binding](docs/p1-portal-context-staging.md) rejects stale previews after document/URL changes and handles revoked grants during preview. Synthetic tests passed; not included in 0.7.28. Live acceptance pending.

**Next P0 correction — staging only (25 November 2026):** [Delegated-tab pause/revoke isolation](docs/p0-delegated-tab-isolation-staging.md) preserves a manual child pause during a parent resume and rejects missing ancestor grants. Mocked tests passed; live Chrome acceptance and packaging are pending. This is not included in the 0.7.28 download.


**New attended preview 0.7.28 (25 November 2026):** [Mac](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.28-beta.zip) · [Chrome extension](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.28.zip) · [Linux](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.28-beta.tar.gz).

The P0 stage adds local, redacted operation receipts and reconnect diagnostics; the P1 Portal Bridge stage can preview and fill selected text fields between **two independently user-authorized tabs** with fingerprint validation and verified draft readback. No automated submit, file transfer, media upload, or payment. [Implementation, limitations, and exact tool usage](docs/p0-p1-portal-bridge-preview.md).

The latest **signed automatic-update feed is 0.7.27**. This newer 0.7.28 build is an unsigned/notarized-by-Apple **attended technical preview**, not yet installed on the owner's Mac or tested end-to-end on two live business portals. Existing browser tabs and production services are unaffected.

## Historical attended preview: 0.7.26

**0.7.26** introduces delegated same-origin child-tab access, available as a separately installed beta for [Mac](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.26-beta.zip), [Chrome](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.26.zip), and [Linux](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.26-beta.tar.gz). This release requires explicit, per-site browser permission. The owner Mac has not completed real acceptance. **At the time of that preview, the legacy v2 feed offered 0.7.23.**

## Signed beta package inventory (legacy v2 desktop packages; see v3 updater below)

| Component | Version | Package |
|---|---|---|
| Hosted MCP server | 0.8.4-beta | [Endpoint](https://m2g.pro/browser-core/mcp) |
| Mac agent and OneClick installer | 0.7.23-beta | [Mac ZIP](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.23-beta.zip) |
| Chrome extension | 0.7.23 | [Extension ZIP](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.23.zip) |
| Linux BYO worker | 0.7.23-beta | [Linux TAR.GZ](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.23-beta.tar.gz) |
| Windows standalone | 0.8.5-beta | [Windows ZIP](https://browser.m2g.pro/downloads/BrowserCore-Windows-Standalone-0.8.5-beta.zip) |

[Current release manifest](RELEASE.json) · [SHA-256 checksums](RELEASE_SHA256.txt) · [Release verification](docs/current-release.md)

## Signed automatic updates (new)

**Mac and Linux:** a compatible installation enables a user-level updater. The signed v2 feed currently offers 0.7.23; v3 offers 0.7.27. Both signatures were verified on 25 November 2026. The attended 0.7.28 preview and unreleased P0 isolation correction are not distributed through those feeds. It checks the fixed Browser Core HTTPS origin every two hours, verifies a pinned **Ed25519 signature**, checks exact ZIP/TAR SHA-256 and size, validates source paths/permissions and stages the next immutable version. It applies only when the worker reports no active sessions, no shared tabs and no in-flight jobs; otherwise the update is deferred. Mac shows auto-update on/off and a manual check in its menu bar. Linux uses a `systemd --user` timer.

The unpacked Chrome extension includes a local version-file watcher. After the updater installs a signed release, it reloads its own files. **Older extensions cannot install this watcher themselves**: the one-time bootstrap is required. An older installed extension may remain loaded from Downloads instead of the managed folder. Do not interrupt a live task just to align version numbers.

**Windows** still has manual updates. It is an unsigned separate-Chromium beta without native existing-Chrome-tab attachment, a bundled runtime, or Windows unattended updater. Do not promise background updates on Windows yet.

Signing public key (Ed25519, hex): `ad1f40ce4961e1c512793a6a101bea4f7a3a1201d6e3983de65bc11adadc0b70`. No private signing key is included in an installer. [Update protocol](docs/auto-updates.md).

> **Grant recovery (0.7.23):** The extension now persists explicitly granted tab state across extension worker restarts; manual Pause and Revoke remain authoritative. Restoration across a full browser restart when tab IDs change is not yet automatic, and will require separately approved site permissions. The managed Chrome extension must be loaded from the Mac installation folder.

## Existing Chrome tab experience

Only tabs explicitly connected in Browser Core are visible to the agent. The extension panel lists only those connected tabs, including paused ones; it hides empty usage cards, unrelated tabs and window IDs. No broad `tabs` permission is requested. A duplicate-site indicator does not close tabs or limit how many a user may open.

The browser checks that DOM actions actually change a field or page state before reporting success. A successfully entered draft is **not** proof of sending. Ordinary sends within an authorized task do not require repeated per-message confirmation; explicit draft-only/no-send instructions remain binding. Operation IDs prevent accidental duplicate submission after uncertain results.

Per-tab counters show measured calls and text volume; bytes/4 is an approximation, **not** actual ChatGPT/Claude token usage or a charge.

## Installation

1. Add `https://m2g.pro/browser-core/mcp` as an OAuth MCP connector to ChatGPT or Claude.
2. Sign in through [@OpsTetherBot](https://t.me/OpsTetherBot?start=browsercore). Account OAuth codes and one-time worker pairing codes are separate.
3. Install the Mac/Linux worker or select limited Cloud. For existing Chrome tabs, use **Load unpacked** on the Chrome extension folder containing `manifest.json`; then grant the tab.
4. Reuse suitable live sessions and the same verified account across both AI clients. Avoid duplicate workers and hidden switches to Cloud.

[Detailed setup](docs/getting-started.md) · [Claude](docs/claude.md) · [Windows](docs/windows-beta.md)

## Security and limits

Browser Core is not independently security-audited or certified to SOC 2/ISO. Passwords, tokens, cookies and chat content must not be logged or pasted into AI messages. The new beta updater signs packages and refuses unexpected permissions, paths and files; it does not make downloaded binaries notarized or guarantee a malicious operating system cannot read secrets.

Hosted Cloud is a separate ephemeral two-slot beta, with 30 minutes per session and 120 minutes per account daily; no commercial autoscaling. Desktop workers require the user's hardware. The Mac build is unsigned/unnotarized and needs Python 3.10–3.13. No universal browser-website guarantee or commercial SLA is claimed.

Merchant credentials for YooKassa are configured, but live Browser Core purchases, receipts, paid-entitlement delivery and Stars settlement are **off** pending acceptance tests. The private credential receiver and consented Chrome beta channel are deployed, but real-owner Mac acceptance and installing a provider key remain outstanding. Only registered destinations are supported; the current pilot target is a dedicated Community Pilot Telegram bot. [Roadmap](docs/roadmap.md).

Website: [browser.m2g.pro](https://browser.m2g.pro) · [Support](https://browser.m2g.pro/support) · [Privacy](https://browser.m2g.pro/privacy) · [Terms](https://browser.m2g.pro/terms)

The public repository contains release metadata, docs and CI; the backend remains proprietary.

## Protected credential handoff (new beta)

Browser Core 0.7.19 introduced a popup-only **Connect API credential** flow for a registered server destination. The user must choose a destination and select the secret directly in an authorized browser tab; it is encrypted before transport and is not returned to the model. The private server receiver verifies the destination identity and stores the credential under private file permissions. For now only the Community Pilot Telegram destination is registered. The feature has passed synthetic Chromium and native IPC tests, but **real Mac approval and provider setup remain to be verified**. Do not paste keys in ChatGPT/Claude; do not confuse a saved credential with activation of billing or the target service.

Commands to the *same* authorized tab now execute sequentially; commands to different tabs may run concurrently. A bounded per-tab queue protects resources, not a website-wide tab limit. Pause and revoke block queued work; operation IDs remain idempotent.

## Mac 0.7.22 audio beta acceptance

The owner confirmed agent and Chrome extension **0.7.22** on the same Mac, including an explicitly granted Instagram tab, connected tab audio, and a 20-second audio fragment at the ready state. Server-side speech transcription through this MCP client is **not yet verified**. The user's video must be unmuted in the webpage; the Mac output volume can be zero. No microphone or passive recording is used. 

Automatic updating remains separate from the latest attended preview: **v2 advertises 0.7.23 and v3 advertises 0.7.27**. See [current release](docs/current-release.md).

## Pricing and free beta roadmap — 19 November 2026

**Not yet an active billing offer.** The planned free tier is **100 one-time starter browser automation steps per verified account**, with free rate-limited page search and reading. User-approved tab audio is planned free for **one tab at a time**, up to **20 minutes of actual recorded audio per UTC day**; idle time does not count. Failed operations do not consume steps.

Based on TinyFish's published 19 November 2026 rates ([pricing](https://www.tinyfish.ai/pricing)), Browser Core targets **$0.008 per comparable automation step** versus TinyAgent $0.016, and **$0.001 per hosted-browser minute** versus TinyBrowser $0.002, *subject to verified unit economics*. These are targets, not currently purchasable prices or guarantees of feature parity: TinyAgent bundles model inference, residential proxies and anti-bot infrastructure, while our Local/BYO package does not.

The prior 149/399 RUB Local/BYO package amounts remain a separate unactivated preview and should not be interpreted as equivalent to per-step USD rates. Checkout is currently disabled; active free quotas are not yet enforced through the public MCP endpoint. The staged starter/audio ledger passed bounded quota checks, but full end-to-end payment and audio enforcement are incomplete.

[Pricing](https://browser.m2g.pro/pricing) · [Offer](https://browser.m2g.pro/offer)

## 0.7.24 attended recovery preview (20 November 2026)

An **attended 0.7.24 preview**, with optional persistent per-site Chrome permissions, is available: [Mac](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.24-beta.zip), [Chrome extension](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.24.zip), [Linux BYO](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.24-beta.tar.gz). SHA-256 checksum files accompany each package.

The new implementation accepts only an authenticated server release hint, checks a fixed-origin Ed25519-signed update manifest and applies the package after actions drain. Existing Chrome tab grants are restored from trusted local extension storage only when **each origin was individually opted in** (Instagram, TikTok, YouTube, or YouTube Studio). Revoked permissions, ambiguous tab matches, active managed browser sessions, manual takeover, queued writes and audio capture prevent an automatic restart. A changed Chrome optional-permission allowlist means **0.7.24 requires an attended bootstrap** from older clients.

**Not live as a signed push update:** the new v3 signed feed is pending authorized release signing, and the owner's Mac was last verified at agent/extension 0.7.22. The existing signed v2 channel remains at 0.7.23. The preview passed source, packaging, isolated update/rollback and grant-recovery tests; real Mac unattended update/recovery acceptance is still pending. This documentation does **not** assert that the server-signalled rollout is enabled.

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


### 26 November 2026 — private RC2: exact native draft values
Browser Core connects user-authorized Chrome tabs to ChatGPT or Claude for website actions. When transferring a reference into a form, an invisible character can make a different identifier. In private staging commit `1467926c44fbaee875cf5debcaf2af2edf9d66fd`, native inputs and textareas require exact value equality before declaring a draft unchanged or verified; if a page rewrites the value, review is required. Rich-text editors retain visual normalization. Browser validity constraints, server acceptance, autosave and actual submission are not verified by this correction. Eight new isolated Chromium cases passed (45 total DOM cases); 139 Python tests and seven JavaScript suites passed. Unsigned private Mac RC2, 526732 bytes, SHA256 `ad785c241e67449eea14b86ba4cccc5a7b70a1cbdc47c4801f50ebd73c4678f0`, reproducible twice. Prior private archive retained separately; signed feed and attended preview unchanged. No public download, additional permissions or new MCP tools. Isolated Mac installation and full rollback remain pending. See [RC2 staging notes](https://github.com/ShuhLab/BrowserCore/blob/main/docs/mac-0729-rc2-preflight-staging.md).


**Private RC2 staging correction (27 November 2026):** [Unicode-safe page summary](docs/snapshot-unicode-staging.md) prevents malformed UTF-16 in descriptive snapshot output and flags repaired text. 140 Python tests and seven Node test files passed in isolation. Exact draft values unchanged; included in a later private unsigned RC2 candidate, not the earlier archive, public downloads or production. Mac end-to-end validation pending.

**Private RC2 staging correction (28 November 2026):** Browser Core connects authorized Chrome tabs to ChatGPT or Claude for website actions. [Bounded snapshot coverage](docs/snapshot-coverage-staging.md) reports text/action-reference/shadow-root limits and labels the rendered DOM scope; a false truncation flag never proves complete records. 141 Python tests and seven Node suites passed. Private unsigned candidate only, not a public release or attended preview; Mac installation and rollback unverified. Exact Portal Bridge transfer is unchanged.

**Private RC2 staging safety correction (28 November 2026):** Browser Core connects authorized Chrome tabs to ChatGPT or Claude for website actions. [Safer target resolution](docs/target-resolution-staging.md) stops an incomplete search before acting instead of guessing the target. 142 Python tests and seven Node suites passed; Mac installation and rollback unverified. Private unsigned candidate only, not a public release or attended-preview update. Public capabilities and signed channel unchanged.

## 28 November 2026 — RC2 private installer integrity QA (not released)

Browser Core connects the Chrome tabs you authorize to ChatGPT or Claude for website actions. When updating the local browser integration, the installer must preserve existing files and reject incomplete candidate assets before copying them. The consolidated private RC2 candidate includes an internal installer-write hardening correction. Six new regression cases, 148 Python tests total, 21 recovery QA cases and seven JavaScript suites passed in isolated Linux fixtures; all 40 packaged payload files match the source inventory. The private archive is unsigned and unnotarized. Full transactional rollback, service recovery and real macOS acceptance remain unverified. Do not install on a working profile. No new public capability, permission, download or signed update; technical details remain private pending safe release.

[Private staging status and limitations](docs/mac-0729-rc2-preflight-staging.md).


## 29 November 2026 — private RC2 page-summary reliability (source only)

Browser Core connects the Chrome tabs you authorize to ChatGPT or Claude for website actions. When checking a complex page, the assistant should receive a bounded summary rather than lose its connection. A private source-only correction marks omitted descriptive metadata; 157 Python, 21 recovery and 82 JavaScript checks passed on isolated Linux. The summary is not a full export. If incomplete, inspect the page manually or use a supported export. No new permissions or tools. Existing unsigned archive, public preview and signed update are unchanged; no macOS acceptance or complete installer rollback. This correction is not available for installation. Technical details remain private pending safe release.

[Private staging status](docs/mac-0729-rc2-preflight-staging.md).
