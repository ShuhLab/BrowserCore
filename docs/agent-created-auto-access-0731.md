# Browser Core 0.7.31 — automatically authorize tabs created by the agent

**Attended technical preview, 30 November 2026.** Browser Core is an extension and native worker connecting Chrome tabs chosen by their owner to ChatGPT or Claude. This release adds a separately enabled **Auto-access for agent-created tabs** mode. It is not a new AI model, not an unrestricted Chrome tab crawler, and not a way to control every tab just because the extension is installed.

## What changes

Before this preview, the `open_tab` operation could only attach a child on the original HTTPS origin after per-site consent. Now the owner can **approve Chrome's broad optional access to HTTPS sites once**, and thereafter the agent can explicitly open a new tab on another public HTTPS domain from an already shared tab. Browser Core attaches **only the new tab returned by that exact `chrome.tabs.create` call**, and the existing-tab MCP tools can read and act on its returned `child_tab_handle` without another per-tab grant.

**The Chrome permission is broader than Browser Core's application-level policy.** It gives the extension technical HTTPS host access. Browser Core uses that capability to authorize only its explicitly created tabs; manually opened tabs, ordinary site popups, unrelated existing tabs, Chrome internal pages, localhost, local/private hostnames, raw IP addresses, and incognito are not automatically attached.

## Enable it (once)

1. Install the matching **Mac agent 0.7.31** and **unpacked Chrome extension 0.7.31** as an attended preview. This installer is unsigned/unnotarized by Apple; do not disable Gatekeeper. Preserve the existing worker identity and do not interrupt active tasks.
2. Open one intended browser tab yourself and click **Allow this tab** in Browser Core. This is the initial explicit root authorization.
3. In the extension popup, click **🌐 Автодоступ к новым вкладкам агента: выключено**.
4. **Chrome asks for access to all HTTPS sites.** Review the scope carefully and approve if you want this behavior. The popup should then display **включено**.
5. The assistant may now call `existing_tab_action` with `action="open_tab"`, the root's authorized `tab_handle`, `value="https://another-public-site.example/path"` and a unique `operation_id`. It receives a new `child_tab_handle`, already shared.
6. To stop: switch the same option off. Browser Core revokes globally delegated child handles and asks Chrome to remove the broad optional HTTPS permission. You may also pause/revoke the parent. **An already dispatched browser operation cannot be reliably cancelled.**

**No additional popup prompts per agent-created public HTTPS tab after step 4** while the broad Chrome grant remains valid. If Chrome removes the permission, Browser Core fails closed and cannot reopen or restore those global descendants without renewed consent. Same-origin child tabs with separate site-specific authorization remain supported independently.

## Security and behavior

- The remote MCP client **cannot turn on the mode**. Only a genuine click in the extension's own popup can request Chrome's HTTPS permission. A Chrome permission alone is insufficient without the explicit Browser Core toggle.
- The extension rejects cross-origin access to manually opened new tabs and arbitrary popup windows; `window.open` side effects from a click are not treated as an explicitly created Browser Core tab.
- The native worker verifies that child and parent share the same extension-native connection and that the parent reports the owner-enabled global mode. An unsupported or unproven child is rejected.
- The parent/child relationship is preserved for permitted same-session reconnects. Full browser restart never blindly reassigns a child to an unrelated page: safe recovery depends on unambiguous original-tab evidence and the existing grant constraints.
- Pausing the parent blocks descendants. Parent revocation cascades; turning the global mode off removes globally delegated lineages but leaves independently user-shared tabs intact.
- Existing safeguards for form edits, uncertain outcomes, user credential handoff, audio recording and publication still apply. Cross-site auto-access is **not** automatic file upload, publication, payment, logging in or CAPTCHA bypass.
- Optional site permission covers HTTPS only. `http://`, `chrome://`, `file://`, loopback, IP literals, internal domains and incognito are excluded from this auto-attachment mode.

## Packages and verification

- [Mac OneClick 0.7.31-beta](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.31-beta.zip): SHA-256 `c290de77fab5dfa3c19b46f78d84a1ed7f84e6bb291327f84de6af06db923aa6`
- [Chrome extension 0.7.31](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.31.zip): SHA-256 `3d7cf3694430602f0cb790ad4187efff3d04384e3ce1cda65c3bbc3d7c862e0b`
- [Linux BYO 0.7.31-beta](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.31-beta.tar.gz): SHA-256 `065703a1b9839af2920b2d2f9c843b91ae55262799890242cc4000fdeb6f5f1c`

Both public HTTPS mirrors and their individual `.sha256` files were checked. Staging QA: **190 Python tests passed**, including native child-grant and installer/update/rollback cases, and **125 JavaScript tests passed**, including 15 new cross-origin consent and recovery tests. A transient headless Chromium startup failure in one earlier combined run passed in isolation and on the subsequent full run. Five real isolated headless Chromium visual DOM checks also passed.

**Still pending:** hands-on installation, real Mac/Chrome end-to-end testing with the new user permission prompt, and signed release/rollback acceptance. The production signed automatic-update feed remains **0.7.27-beta**. The pre-existing 0.7.30 visual workspace, Portal Bridge draft verification and Google Flow read-only diagnostic remain separate preview features.

Feedback: [Browser Core support](https://browser.m2g.pro/support). Do not send passwords, account tokens or session cookies.
