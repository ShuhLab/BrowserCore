# Browser Core 0.7.36 attended beta — faster, safer Chrome automation

**2 December 2026.** This is an unsigned, manual Mac/Chrome beta, not a measured 10–15× universal performance claim. The actual owner Mac may still be on 0.7.32; no installer was silently deployed. The separate macOS 13 Playwright isolated-browser issue is still unresolved, but the explicit existing-tab extension path is working.

## Grounded baseline

In an isolated Chromium QA form with ten draft fields, the previous sequential DOM settling took about 4.65 s; the verified batch path took about 1.25–1.33 s (approximately 3.5–4× faster page-side). Exact page-side improvement depends on the website. End-to-end ChatGPT task-speed ratios must be measured after installing the Mac worker.

## Three verified speed changes

1. **`execution_status` response compaction (already deployed to hosted MCP server).** All verified live sessions remain visible. At most eight inactive sessions appear in the initial response; `total_session_count`, `hidden_inactive_session_count`, and `session_list_truncated` disclose omitted history. The `session_list` tool still returns detailed history on explicit request. Synthetic QA with 202 sessions reduced response size from **50,259 to 3,027 bytes (16.6×)** without losing live sessions or cross-tenant isolation. This reduces context bloat; it is not an end-to-end page-action acceleration figure. The service restarted safely with no queued/claimed recent jobs or verified active browser sessions, and the Mac reconnected.
2. **Up to four independent WebSocket jobs per Mac worker.** The previous worker awaited every job inline in the receive loop; a slow tab could delay other tabs and WebSocket heartbeat ACK processing. The new receive loop schedules at most four concurrent jobs with per-tab locking and durable operation receipts retained. A fake WebSocket integration test completes four independent 120 ms jobs in under 270 ms, and confirms a capacity bound of four across twelve jobs. No concurrent mutation of the same physical tab; ambiguous results never retry automatically. Requires installed Mac agent 0.7.36.
3. **Draft batching and fused actions.** Avoid separate MCP/AI requests for each simple form field, click+snapshot, or scroll+snapshot. Requires Chrome extension and local Mac agent 0.7.36.

## Fast draft fill — single call, recent snapshot required

First, inspect an explicitly approved Chrome tab using `existing_tab_snapshot`, noting its exact returned tab URL and selectors. In the next 90 seconds, call the existing `existing_tab_action` tool:

```json
{
  "tab_handle":"TAB_HANDLE_FROM_EXISTING_TABS_LIST",
  "action":"batch_draft",
  "operation_id":"fill_draft_20261202_unique_01",
  "value":"{\"expected_url\":\"https://example.com/draft\",\"steps\":[{\"op\":\"fill\",\"selector\":\"#title\",\"value\":\"Draft heading\"},{\"op\":\"fill\",\"selector\":\"#description\",\"value\":\"Draft text\"}]}",
  "worker_id":"OWNER_SELECTED_LOCAL_WORKER_ID"
}
```

Rules: between **2 and 12** steps; only **`fill`**, **`select`**, **`focus`**, **`scroll`**. No click, Enter, form submit, payment, publication, file transfer, credential entry, arbitrary JavaScript or navigation in a batch. For `focus` and `scroll`, use `"value":""`. Each field is checked immediately, then **all fields** are checked again after one shared 500 ms stability window. Every operation requires a unique `operation_id` for durable idempotency. On any failure, return the number of completed steps and a partial/uncertain result: **do not automatically retry** without inspecting the page. Secret/OTP fields remain blocked by existing edit guards. The fast mode never alters ordinary single-field safety waits.

## Combined action + snapshot

Use `existing_tab_action` with `action="click_snapshot"` or `"scroll_snapshot"`, `selector` from a current snapshot, `value="3500"` (maximum page text characters, 200–7000), unique `operation_id` and explicit `tab_handle`. The extension performs an observed single action and immediately reads its now-current DOM in the same native command. The returned `page` includes text and selectors while only metadata is stored in the persistent dashboard/receipt. `click_snapshot` **forces `confirm_submission=false`** and cannot be used to send a message, place an order, publish or submit a form. For a submission, use the normal separately authorized `click` tool and verify afterward. If the action succeeded but the snapshot failed, the result reports an uncertain partial outcome; never repeat the click automatically.

A common safe workflow is `existing_tab_snapshot` → `click_snapshot` (open form) → `batch_draft` (fill up to twelve observed draft fields) → `existing_tab_snapshot` (review) → separately authorized submit, if actually needed.

## Visible cursor, workspace, privacy

Browser Core foregrounds tabs that it creates and supports cyan grouped agent tabs after the owner's Chrome permission. To avoid dozens of redundant injections in a batch, it shows the visual cursor at the first action and after the final verified action, while the form edits remain visible. Existing owner-approved local file workspace and cross-window transfers from 0.7.34 and one-click grants from 0.7.35 remain supported. No new access to browser passwords, cookies, audio, system clipboard or unrestricted files is introduced.

## Staging QA and release boundary

Actual isolated Chromium timings: 10 draft fields baseline 4.6–4.75 s, batched 1.2–1.33 s, with all values verified, password unchanged, implicit submit blocked, and delayed asynchronous reversion caught on final readback. The server response test achieved 16.6× byte reduction; the synthetic WebSocket test confirmed four independent jobs in parallel. **This does not establish 10–15× completion speed for arbitrary websites.** Run a repeatable scenario on the owner's updated Mac to determine full end-to-end improvement.

Code tested in an isolated private staging branch; the hosted MCP compact status path has been deployed with rollback protection. The Mac 0.7.36 package and extension must be installed manually and tested with the user's own browser consent. Signed v3 auto-update feed remains at 0.7.27-beta unless separately upgraded through the verified signed channel.
