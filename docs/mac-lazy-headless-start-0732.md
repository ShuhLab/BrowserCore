# Browser Core 0.7.32 — prevent Mac startup from waiting on Playwright

**Attended technical preview, 1 December 2026.** Browser Core connects only the user's explicitly shared Chrome tabs to ChatGPT or Claude. This release attempts to correct the local Mac agent remaining red/offline after an upgrade to 0.7.31, while preserving all current user-authorized tabs, device pairing and existing browser profiles.

## Observed Mac symptoms

On the owner's Mac after installing the 0.7.31 beta:
- the `pro.m2g.browser-core` launchd service is registered and the process is **running**;
- the status record has the **same PID** as the running launchd process;
- Python can successfully `import hybrid.agent`;
- `state=starting` remained unchanged for **319 seconds** and `transport=none`, with no authenticated server heartbeat;
- the Browser Core server and other independent workers were online, and the worker pairing was not revoked.

This places the stall between writing the initial startup status and the first network connection. The old code called `await async_playwright().start()` **before** starting the Chrome Native Messaging bridge or attempting the network heartbeat. A stuck Playwright driver is a **plausible cause**, not a confirmed on-device stack trace.

## Fix in the 0.7.32 beta

- `Core.start()` now schedules the local expiry/reaper task only; it **does not spawn Playwright or bind the local egress proxy during worker startup**.
- The extension-to-agent native bridge has a bounded **8-second** startup timeout. Once it is ready, the agent can send WebSocket/HTTP heartbeats and serve already-authorized Chrome tabs.
- On `browser_start` (an isolated browser) the worker launches its local egress proxy and Playwright **on demand**, with 5-second and 15-second limits respectively. `web_fetch` starts the proxy on demand without Playwright. Failures return fixed categories such as `ISOLATED_BROWSER_RUNTIME_UNAVAILABLE`, not sensitive raw Python exception messages. Other connected Chrome tabs remain usable.
- The Mac menu's connection details and metadata-only support summary now distinguish headless engine states: deferred, starting, online, unavailable.
- The earlier [privacy-safe diagnostics staging change](privacy-safe-diagnostics-20261201-staging.md) is bundled: the menu offers a private 0600 safe support summary rather than opening raw `agent-errors.log`. Historical raw logs are **not** erased automatically.
- Prior [0.7.31 agent-created HTTPS tabs auto-access](agent-created-auto-access-0731.md) remains available only after the owner's explicit Chrome HTTPS permission and extension setting.
- This is not a request for access to new tabs, passwords, cookies, or any device pairing code.

## Downloads (manual attended beta)

- [Mac OneClick 0.7.32-beta](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.32-beta.zip): SHA-256 `5c0a42797f3a3a2dd4efbfde7316bef20cd0f47b54668e1d146c572cee09b3f6`
- [Chrome extension 0.7.32](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.32.zip): SHA-256 `52a3da2b5aebf65aaa79ad9ad526ffde92636bfc966e953e7f43ad27b9e4b86e`
- [Linux BYO 0.7.32-beta](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.32-beta.tar.gz): SHA-256 `4f5195ac2f3cfdd547a103c03fbdeed64ac189cb1707819eee7c65adbb41e24a`

The files and SHA-256 manifests were verified on both HTTPS download mirrors. The Mac app is currently **unsigned and not notarized by Apple**; users should **not disable Gatekeeper or system protections**.

For an existing Mac installation, unpack the Mac archive and run `Install Browser Core.app`; explicitly approve an attended upgrade. Do **not** delete `~/.browser-core-agent`, the existing Chrome extension profile, or the `BrowserCore` application support directory. The installer uses a shared updater lock and a source inventory gate, preserves device pairing, and attempts a fresh post-install WebSocket health check. If it reports unverified connection, do not claim success.

## Validation and release boundary

**Passed in isolated Linux QA:** 211 Python tests (including 9 lazy-start and 7 privacy tests), 125 JS checks, 5 headless Chromium visual tests, separate real Playwright-on-demand start/stop, and signed-update / rollback-fixture checks. An isolated real local worker started its extension bridge and reached a synthetic `online` status without launching Playwright. No real account data or saved Mac credentials were accessed in these tests.

**Not yet verified:** installing 0.7.32 on the owner's Mac, return of the Mac worker to online, actual Mac Chrome native messaging/recovery, macOS Apple signing/notarization and complete physical rollback. These must be checked before elevating the beta to a signed stable release.

**Production signed auto-update v3 stays at 0.7.27-beta.** The hosted MCP server has not changed. The 0.7.32 package is an independent opt-in attended preview, not automatic production rollout.

Support: [Browser Core support](https://browser.m2g.pro/support). For troubleshooting, use the menu's safe connection details or privacy-filtered report; never share passwords, session tokens or raw log files.
