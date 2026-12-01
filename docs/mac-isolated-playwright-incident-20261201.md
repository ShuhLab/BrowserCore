# Mac Intel: isolated Playwright driver fails only inside the Browser Core worker (1 Dec 2026)

**Status: isolated browser failure reproduced; root cause unresolved; separate Chrome-tab control online. This is not a production fix announcement.**

## Grounded facts

- Owner's Mac: macOS **13.7.8**, **x86_64**, Playwright **1.59.0**.
- From the installed Browser Core virtualenv in Terminal, a direct `async_playwright().start()` and `p.chromium.launch(channel="chrome", headless=True)` both returned **OK**. Neither executable is inherently missing or unusable.
- On the same Mac, the authenticated Browser Core local worker **0.7.32-beta** is online over WebSocket; its Chrome extension **0.7.32** successfully enumerates owner-approved tabs.
- Independently reproduced isolated session failure: created a new empty local test profile on the Mac worker, called `browser_start`, then polled the original job (never replayed an unknown action). The job finished with **`ISOLATED_BROWSER_RUNTIME_UNAVAILABLE`**. The test profile was deleted after it was verified inactive. No user passwords, session content or cookies accessed.
- The problem is specifically within the long-lived agent's `Core.ensure_playwright()` path (or its launchd environment). It is **not established** that macOS 13 or the installed Chrome is incompatible.
- The owner can continue using visible authorized Chrome via `existing_tabs_list` → `existing_tab_status` / `existing_tab_snapshot` / `existing_tab_action` (including `open_tab` for explicitly agent-created public HTTPS tabs after consent). This is distinct from an isolated profile-based browser and should not be described as such.

## Code issue and staging mitigation

Source 0.7.32 used `asyncio.wait_for(async_playwright().start(), 15)`. A slow startup is forcibly cancelled by `wait_for`; Playwright explicitly warns that cancelling running asynchronous Playwright operations is unsupported and can result in undefined behavior. All exception types were collapsed to `ISOLATED_BROWSER_RUNTIME_UNAVAILABLE`, masking the underlying issue.

Private source branch **`staging/playwright-startup-observability-20261201`**, commit **`f7bef47`**, stages:
- `asyncio.shield` around an asynchronous driver initialization task so a bounded **30-second caller wait** does not cancel the underlying Playwright operation.
- On a slow start, respond with `ISOLATED_BROWSER_DRIVER_INITIALIZING`. Subsequent attempts can reuse the same task after it completes; Chrome native bridging remains online.
- Report **fixed allowlisted** diagnostic codes only: `DRIVER_INIT_SLOW`, `DRIVER_PERMISSION_DENIED`, `DRIVER_CONNECTION_LOST`, `DRIVER_OS_ERROR`, `DRIVER_RUNTIME_ERROR`, `DRIVER_OTHER_ERROR`, `DRIVER_CANCELLED`, or `NONE`. No exception message, username, URL, token or raw stack trace is copied into remote diagnostics.
- Clean up late-initialized driver on worker shutdown.

**QA:** 212 Python tests passed on a complete rerun, including slow-then-success and late-stop tests. A transient Linux Chromium launch failure in an earlier run passed when isolated, then the full suite passed. These checks are on Linux staging, not proof of macOS success.

**Release boundary:** No Mac deployment, no new signed auto-update, no live backend change; running Mac version remains 0.7.32. The exact launchd-specific failure cause requires a safe background-process diagnostic before claiming the isolated browser is repaired.

## Safety and support

The known macOS 13 deprecation statement from Playwright 1.58 concerns **WebKit**; it does not by itself prove a Chrome/Chromium incompatibility. Do not instruct users to disable Gatekeeper, lower OS security, upload `device.json`, copy raw logs or reveal tokens. The existing private `support-summary.json` in 0.7.32 cannot distinguish all underlying Playwright error types; the separate safe error-code improvement is still in staging.

Original [0.7.32 attended Mac release](mac-lazy-headless-start-0732.md) and [privacy-safe diagnostics notice](privacy-safe-diagnostics-20261201-staging.md).
