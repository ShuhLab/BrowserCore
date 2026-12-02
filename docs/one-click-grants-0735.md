# Browser Core 0.7.35 — One-button Chrome permissions (attended beta)

**2 December 2026 — available as a manual preview, not installed on the owner's Mac yet.** The signed production auto-update feed is unchanged. This release simplifies granting access in the existing Chrome extension; it does not change remote MCP credentials, the cloud backend or the separate macOS Playwright isolated-browser limitation.

## How to enable

1. Open a Chrome tab that the user wants Browser Core to control.
2. Open the **Browser Core** Chrome extension and press **🔓 Разрешить Browser Core — без звука**.
3. If Chrome presents the optional permissions dialog, approve its request for HTTPS hosts and tab groups. This is a **single button click plus Chrome's own standard permission prompt**.
4. The selected tab is granted. New **HTTPS tabs explicitly created through Browser Core's `open_tab` operation** inherit permission automatically, including tabs on other domains. They are focused and can join a teal/cyan tab group named **🤖 Browser Core**.
5. The extension's regular **Pause (manual takeover)** and **Revoke access** buttons remain always visible. The previous five detailed toggles are in the collapsed **Дополнительные настройки доступа (необязательно)** section.

The HTML5 tab **audio** action is **not** authorized by this click. Sound capture still requires pressing the separate **Подключить звук** button in the extension and the browser's separate tabCapture permission. Reading local files and uploading their content still requires a separate user-approved Mac exchange folder, as described in [0.7.34 file workspace](cross-window-files-0734.md).

## Permission model — what «full» means and does *not* mean

- The Chrome permissions request includes `https://*/*` and `tabGroups`. The broad host permission is a **technical prerequisite** for agent-created cross-origin tabs. **It is not a request for the assistant to access every existing browser tab.**
- The extension still manages only (a) the exact active tab deliberately approved by the owner, and (b) tabs proven to be created by an explicit Browser Core command, with the original user-granted lineage. Existing tabs opened independently by the owner or by websites never receive a grant automatically.
- The extension verifies the selected physical tab ID and origin **before and after** the Chrome permission prompt. A tab switch, page navigation or consent rejection fails closed.
- The one-click event is accepted only from the actual extension popup; a model/native MCP tool cannot trigger it.
- Automatic authorizations do not reveal hidden passwords, OTPs, API keys, cookies, browser profiles, clipboard contents or arbitrary local disk paths. Browser automation actions remain subject to normal operation receipts and human takeover.
- Same-site restoration is enabled only on supported HTTPS origins. Manually navigating the original tab to an unrelated origin is not silently allowed to expand its grant. Instead, agent-created new HTTPS tabs can be opened across sites under the agreed scope.
- Explicit granted root tabs can be **upgraded in place** without losing the root handle and already-consented child tabs.
- Disabling global auto-access in advanced settings revokes its globally delegated child permissions; revoking a manually granted root revokes that root and all of its descendants. Manual tab pause, 2FA and sensitive flows remain protected.
- Chrome's own permissions still require owner approval. If the owner declines, the extension does not create a partial implicit grant.

## Downloads (manual beta)

- [Mac OneClick 0.7.35-beta](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.35-beta.zip) — SHA-256 `774603cd9c4bf32355c451fa15eec0fa1cb0d7dd612e83b5bb51bc67ca42542b`
- [Chrome extension 0.7.35](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.35.zip) — SHA-256 `2ff7be44642218070874e2ba63c8f97107dd38cf57f6e38bce204e5cde3c1b20`
- [Linux BYO 0.7.35-beta](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.35-beta.tar.gz) — SHA-256 `dc3b28997d0a200cbbcd48642d5ae81836f7e5b67e649b27c1af895a1ff0db34`

All artifacts and checksum manifests were verified at both `browser.m2g.pro/downloads/` and `m2g.pro/browser-core/downloads/`. The Mac app is currently **unsigned and not notarized by Apple**. Never disable Gatekeeper or macOS security controls to install an untrusted artifact.

## Testing and rollout boundary

**Staging QA:** 237 Python tests passed on a complete rerun, 158 JavaScript tests across twelve suites, including 40 extension permission/inheritance tests and seven popup gesture-specific tests, plus real isolated Chromium popup layout checks at 360, 430 and 440 pixels. Existing Chrome file transfer, manual takeover, click safety, session persistence and signed update/rollback fixtures passed. A Linux Chromium headless test occasionally failed to launch on the first full suite run but passed separately and the full rerun succeeded.

**Not verified:** owner Mac's 0.7.35 installation and its first actual Chrome one-button permission prompt. This is an opt-in manually installed beta. The live Mac worker and signed automatic updater were not modified by publishing these downloads. The macOS 13 isolated Playwright session issue is tracked separately in [Mac isolated browser incident](mac-isolated-playwright-incident-20261201.md).

**Source:** Private isolated staging branch `staging/one-click-grants-0735`, commit `90bb98d`. Public GitHub contains documentation, not the private worker source code.
