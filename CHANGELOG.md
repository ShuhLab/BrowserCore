## 23 December 2026 — Browser Core 0.7.67 / Windows standalone 0.8.7

**Dedicated work window, without automatic focus stealing.** Opening or reusing authorized tabs and ordinary file transfers run in the background. Use the explicit `focus` command with selector `bc:window` only when foreground work is required; check `foreground_confirmed`. Actions that genuinely need an active screen do not silently take over the owner's window. Existing tab consent and local file-folder restrictions continue to apply.

[Mac 0.7.67](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.67-beta.zip) · [Chrome extension 0.7.67](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.67.zip) · [Linux BYO 0.7.67](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.67-beta.tar.gz) · [Windows standalone 0.8.7](https://browser.m2g.pro/downloads/BrowserCore-Windows-Standalone-0.8.7-beta.zip) · [Release manifest / SHA-256](https://browser.m2g.pro/downloads/browser-core-release.json).

Signed beta update v3 publishes 0.7.67-beta for Mac and Linux. Update both the Mac agent and extension; automatic checks are every 8 hours when enabled. The Windows standalone package remains 0.8.7-beta. Chromium focus tests passed; the package sizes and SHA-256 values were independently verified on both HTTPS mirrors. Physical Mac acceptance of this new version is still pending; the earlier file-workflow acceptance does not prove installation of 0.7.67.

## 3 December 2026 — Mac 0.7.38 / Windows standalone 0.8.6 attended beta

[Mac OneClick 0.7.38](https://m2g.pro/browser-core/downloads/BrowserCore-Mac-OneClick-0.7.38-beta.zip) · [Chrome extension 0.7.38](https://m2g.pro/browser-core/downloads/BrowserCore-Extension-0.7.38.zip) · [Windows standalone 0.8.6](https://m2g.pro/browser-core/downloads/BrowserCore-Windows-Standalone-0.8.6-beta.zip)

- Agent-created tab grants persist across permitted HTTPS redirects; ordinary user tabs remain explicitly scoped. Wider popup and DOM-dialog handling.
- Mac experimental native file picker: observed upload control, user-approved folder, scoped Accessibility permission, verified selection in the same document. No file bytes over MCP.
- Windows standalone: observed upload controls and Chromium file chooser with a local approved folder; **not** native automation of normal Chrome/Edge or Explorer dialogs.
- Shared draft recipes: authenticated server catalog deployed, opt-in contributions of standardized field types only, live DOM matching and verified draft-only replay. No raw page URLs, field values or files in shared recipes. This is not universal self-learning.
- QA: 75 targeted JavaScript permission tests and 30 Python tests, including a real Chromium 16 MiB file-selection test; both download mirrors checked. Physical macOS Accessibility and Windows acceptance remain pending. Website upload completion is separate from file selection.
- Manual unsigned beta; signed automatic update remains 0.7.27. No new Linux package in this release.


## 0.7.36-beta — verified draft batching and faster Chrome workflow (2 December 2026)

- **`existing_tab_action(action="batch_draft")`**: 2–12 previously observed, draft-only fill/select/focus/scroll operations in one MCP request. Short per-field provisional checks plus one final 500 ms readback across all fields. Requires a snapshot of the same document within 90 seconds; no clicks, submissions, payments, OTP or arbitrary JS.
- **`click_snapshot` / `scroll_snapshot`**: action and updated DOM returned together. No automatic form submission; unknown/partial result cannot be replayed automatically.
- **WebSocket worker**: up to four independent-tab jobs at once, with explicit per-tab serialization, safe transport failure handling and bounded shutdown.
- **Hosted MCP server deployed separately**: compact `execution_status` retains all verified live sessions plus up to eight recent inactive sessions. Synthetic 202-session response compressed by 16.6×. MCP descriptions now recommend fast actions only when both worker and extension are at least 0.7.36.
- **QA:** 253 Python tests, 168 JavaScript tests, and real Chromium benchmark on 10 draft fields around 4.7 s old / 1.25 s new, with async reversion and implicit submission blocked. Installer/rollback fixture directly from 0.7.32 passed.
- **No universal 10–15× claim.** End-to-end owner Mac acceptance is still pending; Mac release unsigned/unnotarized, signed auto-update v3 unchanged.
- [Complete command examples, safety constraints and benchmark scope](docs/fast-browser-workflows-0736.md).

## 0.7.35-beta — one-button Chrome tab permissions (2 December 2026)

- Replace the multi-toggle onboarding path with **🔓 Разрешить Browser Core — без звука**: one trusted popup click requests optional Chrome HTTPS and `tabGroups` permissions and grants only the current tab.
- Agent-created HTTPS tabs on new sites inherit the root's consent automatically and are opened visible/active in an optional cyan group. User-opened tabs never auto-grant.
- Virtual cursor and eligible same-site restoration automatically enabled for newly permitted roots. Old per-site, grouping and visual switches are in collapsed advanced settings.
- No audio auto-connection, local-file access without an owner's separate folder grant, clipboard scraping or permission bypass; human takeover and revocation remain explicit.
- Permission prompt denial, selected tab ID/URL changes, unsafe sender and storage errors fail closed. Existing authorized tab upgrades preserve their previously granted children.
- Staging QA: **237 Python and 158 JavaScript checks**, plus Chromium popup layout smoke. Packages mirror/checksum verified. Manual unsigned Mac beta only, no live Mac acceptance yet; signed v3 updater still 0.7.27-beta.
- [Complete scope, consent model and downloads](docs/one-click-grants-0735.md).

## 0.7.34-beta — attended cross-window and file exchange preview (1 December 2026)

- Direct `transfer_text` / `move_text` across independently authorized Chrome tabs and windows; no global clipboard, no transfer contents in MCP result, verified target value before optional source clear, conflicts reported without automatic retries.
- Mac menu enables an explicit single-folder file workspace. New `existing_tab_action` operations: `file_status`, `file_list`, `file_read`, `file_write`, `file_copy`, `file_move`, `file_save_tab`, `file_upload`. Bounded size, no overwrite, private receipts, safe path and symlink guard.
- Small direct HTML file-input selection up to 256 KiB; no claim of server upload success. Video-scale uploads still need user selection.
- Agent-created tabs open active/foreground and can be grouped in opt-in cyan `🤖 Browser Core` tab group after Chrome permission. No grouping of ordinary user tabs.
- Staging QA: **232 Python, 143 JavaScript, 8 Chromium DOM checks**, Mac packaging inventory and simulated rollback.
- **Not installed on the owner's Mac yet**. No production service or signed auto-update feed changes; v3 stays 0.7.27.
- [Complete scope, safety model, examples and downloads](docs/cross-window-files-0734.md).

## 0.7.32-beta attended Mac preview — 1 December 2026

- **Startup fix:** worker's initial native Chrome bridge/WebSocket connection no longer waits for Playwright or the proxy. The headless browser starts on demand with bounded timeouts, so the existing-tab mode can remain available even if Playwright fails.
- **Diagnostics:** allowlisted headless-engine state, private support report rather than raw `agent-errors.log`, exception class names without raw content.
- **Preserves:** previous 0.7.31 explicit Chrome HTTPS grant for agent-created tabs, manual takeover, consent and login separation.
- **Automated QA:** 211 Python, 125 JS and 5 Chromium checks passed. Mac installer inventory, previous-version update and rollback fixtures verified. Linux Playwright-on-demand started and stopped in isolation.
- **Release:** manually installed unsigned beta only; no signed auto-update, no live Mac acceptance yet. Signed v3 remains 0.7.27.
- [Mac download and release notes](docs/mac-lazy-headless-start-0732.md).

## Unreleased — privacy-safe Mac support summaries (staging, 1 December 2026)

- Existing attended 0.7.31 may open **unfiltered raw Python stderr** from its menu; do not share raw logs until inspected.
- Private staging now produces a 0600 safe support summary from **fixed allowlisted status fields only**, and avoids raw supervisor/launcher/asyncio exception messages or launchctl stderr.
- Historic local logs are not automatically deleted, signed updates remain at 0.7.27, and no new installer is published.
- **197 Python tests passed** on isolated staging Linux, including seven new privacy regression tests.
- [Read what changed and what has not shipped](docs/privacy-safe-diagnostics-20261201-staging.md).

## 0.7.31-beta — agent-created tabs auto-access (attended preview, 30 November 2026)

- Optional **one-time Chrome HTTPS site consent** plus a separate extension-popup toggle enables Browser Core to automatically attach only tabs explicitly created by the agent, including across public HTTPS domains. A first root tab is still manually shared.
- Existing manually opened tabs, arbitrary site popups, incognito, IP literals, internal Chrome pages and HTTP sites are never auto-attached; the agent cannot grant itself site permissions.
- Pause, revoke, global-mode disable, permission removal and reconnection fail closed for dependent child grants. Cross-origin native-bridge scope is validated against the original parent and extension connection.
- Uses the latest 0.7.30 staging source with corrected manifest-version announcement; real Mac/audio acceptance still pending.
- **Verification:** 190 Python and 125 JS cases passed, plus 5 isolated Chromium visual tests. Preview artifacts tested on both mirrors. **Production signed v3 remains 0.7.27**.
- [User setup, security and limitations](docs/agent-created-auto-access-0731.md).

## 0.7.30-beta attended preview — 30 November 2026

**Known issue — 30 November 2026 (0.7.30 attended preview):** The extension's audio path reports version 0.7.30 while its tab announcement reports 0.7.29. The local agent rejects the mismatched audio payload (`CAPTURE_EXTENSION_MISMATCH`). Do not rely on audio capture in this preview. A private staging source fix now uses the installed manifest version for both; synthetic protocol checks and regression tests pass. No corrected package has been published, real Mac/audio acceptance is pending, and the signed update channel is unchanged. Do not weaken the version or consent check. [Scope and status](docs/visible-workspace-flow-0730.md#known-issue--audio-version-consistency).


- **Visible agent workspace (opt-in):** display an ephemeral virtual cursor/halo for supported browser actions on individually authorized Chrome tabs. No system pointer movement, form-text/password capture or guarantee of remote submission. Extension popup toggles on/off; existing manual takeover remains authoritative.
- **Optional agent tab grouping:** user-approved Chrome `tabGroups` permission allows only Browser Core-created same-site child tabs in a separate colored group. Existing personal tabs and other origins never join automatically.
- **Google Flow diagnostic:** read-only classification of visible Flow sign-in/region page states on an approved tab. **Not a VPN, IP routing change or regional restriction bypass.**
- **Verification:** 175 Python tests, 10 JS suites and 5 isolated Chromium visual tests passed. Real installed owner-Mac UX and rollback acceptance are outstanding.
- **Publishing:** immutable Mac/Chrome attended preview packages verified on two public HTTPS mirrors; full support and landing copy in 10 locales. Signed auto-updates remain on **0.7.27-beta**, not this version.
- [User guide and restrictions](docs/visible-workspace-flow-0730.md)


## Unreleased — RC2 installer coordination (source only)


## 29 November 2026 — private RC2 portal final draft readback

Browser Core connects the Chrome tabs you explicitly authorize to ChatGPT or Claude for website actions. When copying form data, a later edit may reset an earlier field. In the private RC2 candidate, all mapped destination values are checked again at completion; disagreement or unavailable verification requests human review without automatic retry or submission. This is a point-in-time draft check, not proof of persistence or server-side saving. The private unsigned consolidated Mac archive includes this and the earlier page-summary correction; 170 Python, 21 recovery and 84 JavaScript checks passed on isolated Linux, and the archive inventory matches. No new public capability, permission, download or signed update. Real macOS installation and full rollback remain unverified. Do not install on a working profile.

[Staging status and limits](docs/mac-0729-rc2-preflight-staging.md#29-november-2026--private-rc2-portal-final-draft-readback).


**28 November 2026 — safety guidance:** Browser Core connects Chrome tabs you authorize to ChatGPT or Claude for website actions. In existing attended previews, leave automatic child-tab access/recovery disabled and authorize each intended tab separately until a verified update is available. Private RC2 testing requires separate authorization for browser-created tabs; the opt-in explicit same-site creation path remains under test. This is not a public release or a change to the signed update channel. [Details and limits](docs/mac-0729-rc2-preflight-staging.md#28-november-2026--private-rc2-independent-tab-authorization).

**Private RC2 source-only QA — 28 November 2026:** Browser Core connects user-authorized Chrome tabs to ChatGPT or Claude for website actions. A private installer change prevents an attended update from proceeding while the automatic updater holds the same lock, and vice versa, in isolated Linux tests. Seven new cases passed; 156 Python, 21 recovery and seven JavaScript suites passed. No new public package, permission or capability. Full rollback and real macOS acceptance remain unverified. [Details and FAQ](docs/mac-0729-rc2-preflight-staging.md#28-november-2026--private-rc2-installer-update-coordination-source-only).

## Unreleased — RC2 private packaging acceptance (26 November 2026)

**Private RC2 staging — 28 November 2026:** Browser Core connects user-authorized Chrome tabs to ChatGPT or Claude. Its test snapshot now distinguishes the main page from uninspected embedded forms, without reading those forms or changing permissions. 149 Python tests and 7 Node suites passed in Linux; Mac acceptance and installer rollback remain open. Not released. [Scope and limitations](docs/embedded-frame-scope-staging.md).

Browser Core connects user-authorized Chrome tabs to ChatGPT or Claude for website actions. Private Mac RC2 packaging now rejects mismatched payload inventories before writing an archive. A consolidated unsigned candidate has passed exact payload verification and 139 Python tests, seven JS suites and 37 isolated Chromium scenarios; it is not a public download or signed update. Real Mac acceptance and complete installer rollback remain open. Do not install it on an active profile. [Evidence and limitations](docs/mac-0729-rc2-preflight-staging.md#consolidated-private-rc2-package-acceptance-26-november-2026).

## Unreleased — RC2 conservative tab recovery (26 November 2026)

Browser Core connects user-authorized Chrome tabs to ChatGPT or Claude for website actions. In private RC2 staging, recovery now stops when the original tab cannot be identified unambiguously. Select and authorize the intended tab again instead of continuing in another one. Same-browser reload and full restart have separate checks. No new permissions; not part of 0.7.28 or the signed channel. 134 Python tests and 76 JavaScript cases (7 suites) passed in isolated fixtures. Installed Chrome/Mac and full installer rollback remain unverified. [Details](docs/p1-portal-context-staging.md#26-november-2026--conservative-tab-recovery-private-rc2).

## Unreleased — RC2 Portal Bridge record guard (26 November 2026)

**Private staging only — Portal Bridge record guard (26 November 2026):** Browser Core connects user-authorized Chrome tabs to ChatGPT or Claude for website actions. A portal can change the displayed order without changing its URL. The RC2 prototype can check an explicitly confirmed visible order/record label before preparing a text draft and stop on a mismatch. This is not in 0.7.28 or the signed channel. No submission, files, payment, or new permissions; real Mac/native acceptance and full installer rollback are still pending. [Evidence, example and limits](docs/p1-portal-context-staging.md).

## Unreleased — Mac 0.7.29 RC2 activation guard (26 November 2026)

**Unreleased Mac 0.7.29 RC2 release identity (26 November 2026):** Browser Core connects user-authorized Chrome tabs to ChatGPT or Claude for website actions. The private staging installer rejects same-version directories with different or missing source/assets, unexpected files or symlinks before activation; it does not overwrite the previous code. 124 Python tests and seven JavaScript suites passed in Linux fixtures. No new archive, no real Mac acceptance; full post-activation rollback and installer/updater coordination remain pending. Not released. [Details and limits](docs/mac-0729-rc2-preflight-staging.md).

- Ask before selecting candidate or rewriting native/launchd assets; defer on cancellation or dialog failure. Do not report installation success after unverified transport. [Tests and limits](docs/mac-0729-rc2-preflight-staging.md). Private staging only; full rollback and Mac acceptance pending.

## Unreleased — Mac 0.7.29 RC2 installer preflight (26 November 2026)

- Check existing dependencies without mutating the shared runtime, and run candidate platform/browser checks before switching the active symlink. [Tests and limitations](docs/mac-0729-rc2-preflight-staging.md). No real Mac acceptance or complete rollback yet. No release.

## Unreleased — P0 confirmed pause after grant refresh (25 November 2026)

- Apply a confirmed pause to the current entry of the original grant, not an obsolete object. [Tests and limitations](docs/p0-pause-reannounce-staging.md). Staging only; no new permissions or automatic retry.

## Unreleased — P0 native grant scope (25 November 2026)

- Bind queued commands and late results to the original native grant scope; no automatic retries. [Tests, including three pre-existing updater failures, and limitations](docs/p0-native-grant-scope-staging.md). Staging only, not in 0.7.28.

## Unreleased — P0 immediate tab access withdrawal (25 November 2026)

- Invalidate tab consent before asynchronous cleanup; reject stale verification. [Tests and limitations](docs/p0-revoke-atomic-staging.md). Staging only, not in 0.7.28.

## Unreleased — P0 native connection isolation (25 November 2026)

- Bind requests and late results to the original native connection; ignore stale disconnects and stop dispatch if the connection changes during verification. [Tests and limitations](docs/p0-native-port-isolation-staging.md). Staging only; not in 0.7.28.

## Unreleased — P0 browser command overlap guard (25 November 2026)

- Refuse overlapping remote commands on the same physical Chrome tab while the earlier handler has not settled; no automatic retry or cancellation. [Tests and limits](docs/p0-native-single-flight-staging.md). Staging only; not in 0.7.28.

## Unreleased — P0 tab queue lifecycle (25 November 2026)

- Release idle per-tab command locks when the last queued command exits; preserve serialization. [Tests and limitations](docs/p0-tab-lock-lifecycle-staging.md). Staging only.

## Unreleased — P0 dropdown safety (25 November 2026)

- Reject ambiguous, hidden and disabled choices; verify selected option identity after events; report uncertain results instead of false success. [Tests and limits](docs/p0-select-guard-staging.md). Staging only.

## Unreleased — P0 DOM edit guard (25 November 2026)

- Reject protected or changed inputs, maxlength overflow and native value rejection before live writes. [Tests and limitations](docs/p0-dom-edit-staging.md). Staging only.

## Unreleased — P0 Portal Bridge replay scope (25 November 2026)

- Require active consent and ancestor lineage on both tabs for cached apply and status; recheck document identity and stop on uncertainty after final fill. [Tests and limitations](docs/p0-portal-replay-staging.md). Staging only.

## Unreleased — P0 receipt scope (25 November 2026)

- Cached replay and receipt lookup respect current consent, pause, credential handoff and parent lineage. Corrupt or failed results cannot claim verified success. [Tests and limitations](docs/p0-receipt-scope-staging.md). Staging only.

## Unreleased — P1 Portal Bridge context binding (25 November 2026)

- Prevent stale draft writes after a changed document or URL, including query/fragment changes. Recheck grants and connection after asynchronous reads, block concurrent cancellation and expired queued applies. [Tests and limitations](docs/p1-portal-context-staging.md). Staging only; not included in 0.7.28.

## Unreleased — P0 delegated-tab isolation (25 November 2026)

- Preserve manually paused children across root resume and restart; reject operations with invalid ancestors and cascade native revocation. Wait for authoritative extension state before resuming. Staging tests passed; not included in released packages. [Verification and limitations](docs/p0-delegated-tab-isolation-staging.md).

## 0.7.28-beta (attended preview) — 25 November 2026

- **P0:** Metadata-only local action/event journal and operation receipt lookup. Unknown outcomes are never automatically retried. Native child-tab pause state is synchronized with parent takeover; reconnect and disconnect counters are available on an already shared tab.
- **P1 Portal Bridge phase 1:** Two independently user-shared HTTPS tabs can exchange up to 12 explicitly mapped visible text fields. Preview returns a short-lived plan with field lengths, no field contents. Apply rechecks the source fingerprint and uses existing idempotent, verified field filling. Submission is never performed.
- **P1 files (inspection only):** Read-only file picker status returns count, total selected bytes and broad image/video/other categories; no filenames, file contents or uploads.
- **Safety and limitations:** Does not copy binary photo/video, select files, publish forms, bypass CAPTCHA or switch sites without consent. Real Mac two-portal acceptance is still outstanding.
- [Public preview packages and documentation](docs/p0-p1-portal-bridge-preview.md). The signed auto-update channel remains at 0.7.27-beta.

## 0.7.26-beta (attended preview) — 20 November 2026

- Same-origin child tabs opened by an agent action inherit the parent's explicitly approved site scope, including a new child handle for subsequent MCP work.
- Historical preview behavior: automatic link-popup association was experimental; see the current safety guidance above.
- Root pause/revoke/site-permission removal propagates to children; cross-origin navigation does not inherit rights.
- Optional HTTPS host permission is requested for the **current exact origin**, not enabled for all websites. Audio is always separately consented.
- Direct child opens now retain URL query/fragment for navigation while persisting only sanitized origin/path.
- Signed feed is still 0.7.23; this is a verified attended preview, not an automatic user deployment.

## Browser Core 0.7.22-beta — 19 November 2026

- Published full Mac installer and Chrome unpacked extension 0.7.22, plus an extension-only ZIP and checksums at both download mirrors.
- Fixed Chrome tab-audio stream-ID creation by moving capture earlier in the popup flow and adding a scoped fallback; added diagnostic details to the popup.
- On the owner's Mac, agent and extension 0.7.22 connected, an Instagram tab was granted, tab audio became enabled, and the user confirmed a completed 20-second capture. Server-side transcription via this connected MCP client is not yet verified.
- Mac package includes local SSL certificate store fix and the complete inventory for future updates. Linux remains 0.7.21-beta and Windows remains 0.8.5-beta.
- Signed automatic-update feed v2 still advertises 0.7.21-beta. Mac 0.7.22 uses an attended installer and future-version unattended updating remains unverified.
- No changes to billing; paid checkout is still disabled.

## Browser Core 0.7.19-beta — 18 November 2026

- Added a registered-destination, popup-confirmed, encrypted API-key handoff channel, isolated from ordinary MCP snapshots and action arguments. Private UNIX-socket receiver authenticated by owner/worker identity and signed local approval. Only synthetic secrets were used in tests; first real Mac/provider transfer remains pending.
- Added per-tab FIFO-style serial execution and atomic operation-ID admission. Different approved tabs remain independently runnable; paused and revoked tabs cannot execute waiting actions; duplicate submissions are not dispatched twice.
- Kept exactly the 0.7.18 signed-updater package file set to preserve unattended compatibility. Mac and extension 0.7.19 and Linux 0.7.19 published, Windows standalone 0.8.5 requires a new CI acceptance run.
- Improved commerce preview ledger handling: partial refunds now require review rather than automatically canceling all access; early renewals require fiscal policy review. Checkout remains disabled.
- Private receiver and payment-preview services are running; browser runtime was not restarted and no user credentials were read or copied.

## 0.7.19-beta signed updater bootstrap — 18 Nov 2026

- Added pinned Ed25519 manifest verification, exact SHA-256/size checks, allowlisted files and atomic user-scoped Mac/Linux release switching; update source and signature are public.
- Added an hourly-cadence-independent two-hour Mac launchd and Linux user-systemd timer. Owner Stop, disabled updates, active sessions/tabs and in-flight jobs defer automatic restart.
- Added local Chrome extension update watcher that reloads unpacked extension after the signed local updater has installed new files; old versions need one bootstrap.
- Added Mac menu controls for checking and disabling updates, and update-state diagnostics without page contents.
- Fixed same-second fractional heartbeat timestamp validation; added regression coverage.
- Published Mac/Linux 0.7.19-beta, Chrome extension 0.7.19 and Windows standalone 0.8.5-beta artifacts. Windows updater remains unfinished.
- Checkout and secure credential handoff remain disabled. Real Mac unattended update and new Windows CI result still require acceptance.

# Release notes

## Coordinated distribution: server 0.8.4-beta / agents 0.7.14 / Windows 0.8.1

- Synchronized the ten-language website, documentation, extension-only ZIP and full Mac installer.
- Mac 0.7.14 contains the exact extension 0.7.14 bytes; Linux 0.7.14 and Windows standalone 0.8.1 use current reviewed agent modules.
- Extension panel shows connected tabs only, including paused tabs. Removed unconnected placeholders, internal window IDs, empty usage cards and broad optional tabs permission.
- Retained verified DOM editing and per-operation deduplication; ordinary sends within an authorized task do not require a physical click per message. Explicit draft-only requests remain binding.
- Documented the confirmed owner Claude connection and shared account/device identity.
- Added RELEASE.json, all current SHA-256 digests and a public-distribution consistency workflow covering both mirrors, all ten landing pages and Mac/extension byte equality.
- Repointed Windows CI to the exact new archive and digest. Package imports and Chromium smoke checks passed on Linux; native Windows result must be verified independently.
- Public downloads verified over HTTPS. Existing user devices, sessions, profiles and other projects were not restarted or migrated by publication.
- Checkout and secret handoff remain disabled. Unsigned installer and Windows existing-tab limitations remain.

Historical notes below describe their release dates, not current availability. See docs/current-release.md and RELEASE.json for installation choices.

## macOS Local v0.7.9-beta — 2026-11-16
- LaunchAgent watchdog runs every 90 seconds, recovering absent or stale agents while the gateway is reachable; restart cooldown prevents loops
- Grace period extends for active browser sessions to avoid unnecessary loss of live state
- Explicit Stop persists across macOS login and reinstall until the owner chooses Start or Repair
- Existing device pairing, encrypted local profiles and browser extension permissions remain preserved during upgrade
- SHA-256 verified hosted download and simulated watchdog/launchd unit tests passed; live macOS E2E verification is still required
- The unsigned, non-notarized beta cannot remain connected while macOS is asleep or powered off

## v0.7.8-beta — November 2026
- Mac extension animated button states: pressed, busy, success and failure
- Explicit per-tab authorization for existing Chrome, native messaging bridge
- Outbound WebSocket worker and reconnect
- Separate Local and personal BYO execution
- Manual remote intervention for password, CAPTCHA, 2FA
- Persistent encrypted worker profiles

Known at that release: unsigned/notarized Mac app, Python prerequisite, manual extension installation, invite-only access, zero hosted commercial Cloud slots.

## Public Local/BYO onboarding — 2026-11-15
- Verified Telegram self-service OAuth without operator invitations
- 10-language website with sourced competitor comparisons
- Anonymous website view and CTA counters, IndexNow submission
- Hosted Cloud and merchant checkout remained disabled pending verification

## Public Linux worker and mobile QA — 2026-11-15
- User-level Linux Local/BYO installer with pinned SHA-256 archive, Playwright browser smoke test and systemd --user service
- Ten translated landing pages checked at 390px and 1280px widths (20 browser viewport cases); comparison table and RTL overflow fixed
- Hosted Cloud and payment checkout remained unavailable pending isolation and merchant approval

## Windows standalone preview — 15 November 2026
- Experimental Windows standalone Chromium agent ZIP published with verified SHA-256
- Microsoft Windows runner successfully completed real Chromium automation smoke test
- No Windows native existing-Chrome-tab attachment, code signing, bundled Python or public auto-update yet
- Cloud beta, Linux, Mac and MCP continue to work independently

## v0.8.1-beta — 15 November 2026
- Owner-scoped persistent FIFO queue for free Hosted Cloud, maximum 200 entries
- MCP tools cloud_queue_join, cloud_queue_status, cloud_queue_cancel
- Ten-minute no-poll expiry and two-minute ready-to-claim window
- Two live isolated Chromium workers passed fairness and cleanup verification
- 10-language site showed live aggregate queue size and public limitations
- Multi-node autoscaling and paid checkout remained unavailable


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
