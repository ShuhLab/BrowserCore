# Mac 0.7.29 RC2 installer preflight — unreleased (26 November 2026)

**28 November 2026 — safety guidance:** Browser Core connects Chrome tabs you authorize to ChatGPT or Claude for website actions. In existing attended previews, leave automatic child-tab access/recovery disabled and authorize each intended tab separately until a verified update is available. Private RC2 testing requires separate authorization for browser-created tabs; the opt-in explicit same-site creation path remains under test. This is not a public release or a change to the signed update channel. [Details and limits](mac-0729-rc2-preflight-staging.md#28-november-2026--private-rc2-independent-tab-authorization).

Browser Core connects Chrome tabs explicitly authorized by their owner to ChatGPT or Claude to perform actions on websites; it is not a separate AI or a replacement browser. When updating Browser Core on a Mac, a failed dependency or browser check should not switch the active installation to an unready candidate.

Local staging branch `consolidated-0729-rc2-preflight`, commit `1aa94149fb3e6a9a78531d1bbaf953d89c26f661`, parent `d98ea57`. Existing shared runtime requirements and pip consistency are checked without installing dependencies or downloading browser binaries. Candidate platform and isolated local browser smoke checks run before switching the current symlink; an incompatible runtime blocks activation and may require separately approved repair. Fresh installation still provisions dependencies before activation.

Verification on Linux: five new unittest methods, 14 synthetic shell scenarios (including failure injections); 115 Python tests, 66 JS tests, including 27 real isolated Chromium fixture checks in Python discovery. The new tests use fake dependency and browser commands and real temporary symlink operations. Unsigned Mac archive SHA256 `f2cc20b4b8014b6ba638bef43c703f96b89d0136ed30ca771a5d48d05c7e2d48`, held in private staging. RC1 untouched.

**Not a full rollback solution.** Native messaging registration, pairing, launchd and live health failures after activation still require transactional recovery. Concurrent installer/updater coordination and actual Mac compatibility remain unverified. Do not install on the owner's live account or publish this candidate. No new public capability or permission. Latest attended preview remains 0.7.28, signed automatic-update channel 0.7.27.

FAQ: If the candidate checks fail, the simulated pre-activation path leaves the old release selected; do not interpret this as proven live Mac recovery. An existing incompatible runtime is deliberately not modified. No user tabs, credentials or files were accessed.


## Activation consent follow-up (26 November 2026, private staging)
Local branch `consolidated-0729-rc2-activation`, commit `f23a9a1cb742a29a912b51dc043c9adc563f84ea`, parent `1aa9414`. The previous installer asked about deferral after changing the active pointer and native assets. The new gate asks before these changes; cancellation, unknown output and dialog failure defer activation. Health check failure after an approved restart exits 9 instead of showing the final success dialog. Five new unittest methods cover five deferral variants and four health outcomes. 120 Python tests and seven JS suites pass (27 isolated Chromium cases included); the first run had missing archive fixtures, resolved without relaxing tests. No new archive. Full rollback after activation, concurrent installer/updater coordination, same-version artifact identity and real Mac acceptance remain blocked. No production change or new public capability.

FAQ: Does Later activate the new build? In this staging test, no. Does a successful launchd call prove connection? No; a fresh versioned heartbeat is required. This is not yet an available release.


## Release identity follow-up (26 November 2026, private staging)

**Unreleased Mac 0.7.29 RC2 release identity (26 November 2026):** Browser Core connects user-authorized Chrome tabs to ChatGPT or Claude for website actions. The private staging installer rejects same-version directories with different or missing source/assets, unexpected files or symlinks before activation; it does not overwrite the previous code. 124 Python tests and seven JavaScript suites passed in Linux fixtures. No new archive, no real Mac acceptance; full post-activation rollback and installer/updater coordination remain pending. Not released.

Local commit `a8157dc1bcb305f7bfbf30eaa32601210dca350f`, parent `f23a9a1`. Four new test methods cover eight synthetic scenarios: fresh install, identical reuse, generated Python cache, modified or missing source, extra source, file symlink and release-directory symlink. A mismatch stops before user consent, active pointer change or registration; the existing directory is left untouched. Example: two different 0.7.29 candidate payloads must not be treated as interchangeable. Full rollback and concurrent install safety are not established. No package was rebuilt.


## Consolidated private RC2 package acceptance (26 November 2026)

Browser Core connects user-authorized Chrome tabs to ChatGPT or Claude for website actions. Private Mac RC2 packaging now rejects mismatched payload inventories before writing an archive. A consolidated unsigned candidate has passed exact payload verification and 139 Python tests, seven JS suites and 37 isolated Chromium scenarios; it is not a public download or signed update. Real Mac acceptance and complete installer rollback remain open. Do not install it on an active profile.

Local staging commit `b5cfffd0b22ed8357a72d6c036819ce075ece449` on `staging/rc2-package-acceptance-20261126`, based on `b58a284`. Five stale manifest entries were corrected; five new regression tests check exact content, missing rows, symlinks, wrong release and preservation of existing output on rejection. Actual unsigned archive: 526525 bytes, SHA256 `300445c2d2416f4b30e591ec453feedefe12f87bfaa854ccde8edbb96c169c0f`; 40 payload files checked against source and the updater validator, two identical builds. Simulated signatures used ephemeral keys only. No production access, new permissions, file-transfer capability or publication. The older archive references above are historical. This is an internal build-process correction, not another user-facing operation. FAQ: can I install this version now? No: the signed channel and attended preview are unchanged, and the same version number does not make different payloads interchangeable.


### 26 November 2026 — private RC2: exact native draft values
Browser Core connects user-authorized Chrome tabs to ChatGPT or Claude for website actions. When transferring a reference into a form, an invisible character can make a different identifier. In private staging commit `1467926c44fbaee875cf5debcaf2af2edf9d66fd`, native inputs and textareas require exact value equality before declaring a draft unchanged or verified; if a page rewrites the value, review is required. Rich-text editors retain visual normalization. Browser validity constraints, server acceptance, autosave and actual submission are not verified by this correction. Eight new isolated Chromium cases passed (45 total DOM cases); 139 Python tests and seven JavaScript suites passed. Unsigned private Mac RC2, 526732 bytes, SHA256 `ad785c241e67449eea14b86ba4cccc5a7b70a1cbdc47c4801f50ebd73c4678f0`, reproducible twice. Prior private archive retained separately; signed feed and attended preview unchanged. No public download, additional permissions or new MCP tools. Isolated Mac installation and full rollback remain pending. See [RC2 staging notes](https://github.com/ShuhLab/BrowserCore/blob/main/docs/mac-0729-rc2-preflight-staging.md).

## 28 November 2026 — RC2 private installer integrity QA (not released)

Browser Core connects the Chrome tabs you authorize to ChatGPT or Claude for website actions. When updating the local browser integration, the installer must preserve existing files and reject incomplete candidate assets before copying them. The consolidated private RC2 candidate includes an internal installer-write hardening correction. Six new regression cases, 148 Python tests total, 21 recovery QA cases and seven JavaScript suites passed in isolated Linux fixtures; all 40 packaged payload files match the source inventory. The private archive is unsigned and unnotarized. Full transactional rollback, service recovery and real macOS acceptance remain unverified. Do not install on a working profile. No new public capability, permission, download or signed update; technical details remain private pending safe release.


## 28 November 2026 — private RC2 installer update coordination (source only)

Browser Core connects the Chrome tabs you authorize to ChatGPT or Claude for website actions. Starting a manual update while an automatic update is in progress must not switch the same installation concurrently. Local private staging commit `b5410d31d14436cde078b78f5bfa3b62cb3f5636` adds a shared lock before release or service mutations. A busy or unsafe lock defers the installation; no automatic retry. Seven isolated Linux tests passed, including both directions of exclusion; total 156 Python, 21 recovery fixture cases and seven JavaScript suites (76 checks). A temporary unsigned archive passed the build audit and was not retained or distributed. The prior RC2 archive, public preview and signed feed are unchanged.

FAQ: Can I install this now? No. Full transactional rollback, watchdog/repair coordination and actual Mac installation/restart remain unverified. This is a private source-only partial fix, not a released capability. Do not install on a working profile.


## 28 November 2026 — private RC2 independent tab authorization

Private consolidated source `dcf8a6c`: isolated Linux checks passed (156 Python, 21 recovery fixtures, seven Node suites including 22 child-tab checks). Browser-created tabs require separate owner authorization in this private candidate; explicit same-site creation remains opt-in. The candidate is unsigned and has not passed owner-Mac installation or full rollback acceptance. No public binary, signed feed, permissions or tool schema changed. For existing previews disable child delegation and manually authorize each intended tab. Never install an unaccepted candidate on a working profile.


## 29 November 2026 — private RC2 page-summary reliability (source only)

Browser Core connects the Chrome tabs you authorize to ChatGPT or Claude for website actions. When checking a complex page, the assistant should receive a bounded summary rather than lose its connection. A private source-only correction marks omitted descriptive metadata; 157 Python, 21 recovery and 82 JavaScript checks passed on isolated Linux. The summary is not a full export. If incomplete, inspect the page manually or use a supported export. No new permissions or tools. Existing unsigned archive, public preview and signed update are unchanged; no macOS acceptance or complete installer rollback. This correction is not available for installation. Technical details remain private pending safe release.

FAQ: Can I try the correction now? No; it has not been packaged or accepted on a Mac.

## 29 November 2026 — private RC2 portal final draft readback

Browser Core connects the Chrome tabs you explicitly authorize to ChatGPT or Claude for website actions. When copying form data, a later edit may reset an earlier field. In the private RC2 candidate, all mapped destination values are checked again at completion; disagreement or unavailable verification requests human review without automatic retry or submission. This is a point-in-time draft check, not proof of persistence or server-side saving. The private unsigned consolidated Mac archive includes this and the earlier page-summary correction; 170 Python, 21 recovery and 84 JavaScript checks passed on isolated Linux, and the archive inventory matches. No new public capability, permission, download or signed update. Real macOS installation and full rollback remain unverified. Do not install on a working profile.

FAQ: Can I try it now? No. For existing previews, authorize each intended tab separately, inspect every destination value after filling, and submit manually only when ready. The private archive is not an accepted release.
