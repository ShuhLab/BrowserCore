# Browser Core 0.7.30 — visible agent workspace and Google Flow diagnosis

**Attended technical preview, 30 November 2026.** Browser Core connects only the Chrome tabs you deliberately share with ChatGPT or Claude, so the assistant can interact with websites under your control. This preview adds an optional visual representation of those actions. It is **not** an independent AI model or a replacement for Chrome.

## Known issue — audio version consistency

**Known issue — audio version consistency (30 November 2026):** The immutable 0.7.30 preview contains a version mismatch: Chrome and the audio payload report 0.7.30, but the tab announcement reports 0.7.29. The local agent correctly rejects such a payload (`CAPTURE_EXTENSION_MISMATCH`). Do not rely on audio capture in this preview. The source-only fix derives the version from the running Chrome manifest, without changing any permissions, consent, or verification checks. Original source fails the new regression; fixed staging passes for 0.7.30 and a hypothetical future version, including child tab grants and action results. A synthetic protocol fixture reproduced the original rejection, accepted matching versions, and still rejected absent audio consent. **175 Python tests, 21 recovery tests and 10 JS suites passed in isolation.** Private staging commit `167bc75adedd409542952262229290e5305c7658`; no corrected public package, no actual audio recording or real Mac installation/rollback test. Existing 0.7.30 downloads and signed production update feed are unchanged.

## Installation and versions

- [Mac OneClick 0.7.30-beta](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.30-beta.zip) — SHA-256 `8242c1df0602e596d14f223df326030e54c2fdae5ff84e631e88b62f632798ad`.
- [Chrome extension 0.7.30](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.30.zip) — SHA-256 `dc838efc1da798f05ee8aeccec9fc38580468401efbd2442da2ca32996e728e9`.

Both immutable preview artifacts and their `.sha256` files have been verified on the official HTTPS mirrors. The Mac app is **unsigned and not notarized by Apple**; do not disable Gatekeeper or other system protections. These packages require an attended upgrade and have **not** completed acceptance on the owner's installed Mac. The production signed automatic-update feed continues to offer **0.7.27-beta**; the website's older default manifest is separate. Neither feed was modified for this preview.

Do not switch the working Mac until the user can safely stop ongoing jobs and approve an attended test/rollback.

## 1. Show an agent's actions

1. Open the intended website in Chrome, then click the Browser Core extension's **Allow this tab** button. Nothing is granted for unrelated tabs.
2. Select **👁 Виртуальный курсор**. It is off by default. The current tab is the only one initially affected; explicitly authorized agent-created same-site child tabs can inherit the preference.
3. When ChatGPT or Claude issues a supported click, focus, form fill, selection, scroll or key action on this tab, a pointer halo appears near the addressed element with a short neutral status label. Green only indicates a verified DOM-level effect; it is **not proof** of an email being sent, an order accepted, or a file uploaded.
4. Use **⏸ Я управляю вкладкой вручную** whenever you want to take over, sign in, solve CAPTCHA or review a draft. Resuming remains under user control. Turn off the cursor with the same button.

The annotation is **not** the real operating-system mouse: Browser Core still drives the page via approved Chrome DOM actions. No keylogging, password values, field text, screenshots, browser cookies, or clickstream are collected for this visual feature. Sensitive password, OTP and file controls are not targeted, and overlays use `pointer-events:none` and automatically disappear.

## 2. Group only tabs created by Browser Core

- Click **🤖 Группа вкладок агента** in the extension popup.
- Chrome will request the optional **tabGroups** permission. Decline to leave grouping off.
- Only child tabs opened explicitly by Browser Core's `open_tab` operation may enter the colored **🤖 Browser Core** group. A site-specific optional HTTPS host grant and explicitly authorized parent are still required. Existing personal tabs, arbitrary popup windows and other origins are not automatically attached.
- Disabling it stops future grouping. Grouping a tab does not expand access rights, and it does not mean Chrome is streaming the entire desktop.

The extension does **not** add the broad required `tabs`, `debugger`, cookies or proxy permission. The optional `tabGroups` permission is requested in response to a user gesture.

## 3. Google Flow: honest availability diagnosis

On an explicitly shared `https://flow.google.com` tab (or `https://labs.google/fx/tools/flow`), use the **Проверить доступность Flow** button. The read-only check recognizes some *visible* states: a region-unavailable page/message, possible login requirement or visible Flow interface.

It does **not** test generation, plan eligibility, account country, Google billing or network routing. It does **not** rewrite Google API responses, patch a region flag, change the IP, act as a VPN/proxy, or guarantee access from an unsupported region. Google Flow's [official availability policy](https://support.google.com/flow/answer/16353333) still applies. References to third-party FlowFix/flowix extensions are not a guarantee of matching functionality or permission to defeat regional controls.

## Scope of verification

**Source / automated staging passed:** 175 Python tests, 10 JavaScript regression suites, and 5 real isolated headless Chromium visual DOM scenarios, including no page mutation, optional-consent gating, single-site child inheritance, refusal to group personal tabs, safe removal of the overlay, and no credentials/field text in annotations.

**Not yet verified:** installing on the user's actual Chrome/Mac, end-to-end video evidence of a cursor moving during live MCP tasks, real Chrome-group UX on the owner's computer, Google Flow sign-in or generation, and production notarization/signing/rollback. This preview is opt-in and should not be advertised as a general-availability replacement for Claude in Chrome.

For feedback, use [Browser Core support](https://browser.m2g.pro/support). Describe the task, selected site, extension version and observed result, never passwords, cookies or access tokens.
