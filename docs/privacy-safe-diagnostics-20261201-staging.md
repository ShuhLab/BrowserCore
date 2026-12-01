# Browser Core: privacy-safe diagnostics — source-only staging (1 December 2026)

**Status: not yet shipped.** Browser Core connects only user-authorized Chrome tabs to ChatGPT or Claude. Its current attended Mac/Chrome 0.7.31 preview still has a menu option **Показать технический журнал** that opens a raw Python stderr log. Raw logs can include OS account paths and potentially error messages containing secrets, so **do not share raw logs, screenshots showing tokens, URLs with authentication parameters, or unredacted credential files.**

## Safety audit

A user-supplied historical error log contained old `502 Bad Gateway`, `ModuleNotFoundError: hybrid.liveview` (0.7.9) and a 0.7.12 `BrokenPipeError`. No Bearer token, API key, JWT, password assignment or authorization header was detected by the inspected patterns, but the Mac account name was exposed in Python stack-trace paths. **The file ends at 0.7.12, so it does not explain the currently offline 0.7.31 Mac agent.** The server-side worker heartbeat is offline while the Browser Core backend is running.

## Fix in private staging

- Source branch `staging/privacy-safe-diagnostics-20261201` on the existing staging VPS; commit `f7592ab`. This is **not** the documentation-only GitHub repository's source tree.
- The extension/agent remains consent-based. New `safe_support_summary()` creates only fixed, allowlisted values (state, transport, known error category, UTC last-success timestamp, bounded counts, installed code version). No page content, account username, cookies, tokens, credentials, URLs, request headers, raw exception strings, stack traces, IDs or process arguments.
- The menu's log item is changed to **Безопасный отчёт для поддержки**. It writes a private support summary (mode 0600) instead of opening raw `agent-errors.log`. It leaves historical logs untouched.
- The supervisor, launcher and unexpected asynchronous exception handler now log exception **class names only**, and launchctl raw stderr is no longer included in output.
- Seven new privacy tests plus all existing tests passed: **197 Python tests** on isolated staging Linux.
- **No new public archive, Mac installer, signed auto-update, production service or installed browser was changed.** Physical Mac acceptance must precede release.

## What users should do now

Until the fix ships, use **Browser Core → Сведения о подключении** to share state, version, connection channel and error category. Avoid sending `agent-errors.log`, `device.json`, `preferences.json`, terminal environment dumps, browser cookies or one-time pairing/authorization codes. If any real secret was publicly disclosed, revoke/rotate that secret at its issuing service.

The remaining Mac connection failure requires a *current* safe status report; an old 0.7.12 file does not establish a fresh root cause.

[Browser Core support](https://browser.m2g.pro/support).
