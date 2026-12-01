# Browser Core 0.7.34 — Transfer between Chrome windows and local file workspace

**Attended beta · 1 December 2026.** The current installed owner-Mac release may still be 0.7.32 until the owner runs the new Mac installer. The hosted MCP server and signed auto-update channel have **not** been upgraded, and the known macOS isolated Playwright issue is **not** fixed by this release. These actions run through the existing `existing_tab_action` MCP tool after both the Mac agent and extension are upgraded to 0.7.34.

## Downloads (manual beta)

- [Mac OneClick 0.7.34-beta](https://browser.m2g.pro/downloads/BrowserCore-Mac-OneClick-0.7.34-beta.zip) — SHA-256 `6537e5b4c7981270240ab53eef2fe52deedb21bbc376e74866124f8835ddae9d`
- [Chrome extension 0.7.34](https://browser.m2g.pro/downloads/BrowserCore-Extension-0.7.34.zip) — SHA-256 `3f0666cf95c123619d7da39802feaa9d938e367a816cab59608faa6b1236fd33`
- [Linux BYO 0.7.34-beta](https://browser.m2g.pro/downloads/BrowserCore-Linux-BYO-0.7.34-beta.tar.gz) — SHA-256 `f7b3eba7b0d9336472fb51493d6d6ba5849120fed6b3b0df7721269538b61e27`

Both HTTPS download mirrors verified identical archive checksums. The Mac app is currently **unsigned and not notarized by Apple**. Do not disable macOS Gatekeeper or lower system protection. For existing installations, use the included **Install Browser Core.app** and approve the attended update; do not remove your paired device data or Chrome profile.

## A. Copy and move text between explicitly approved tabs/windows

The agent may read a single visible text element in one approved Chrome tab and write it into a visible editable control in another independently approved tab. The two tabs may be in different Chrome windows or at different HTTPS origins. The destination window is brought forward for visible activity.

Use `existing_tabs_list` to obtain actual current handles. Call `existing_tab_action` with:

**Copy**:
```json
{
  "tab_handle": "DESTINATION_APPROVED_TAB_HANDLE",
  "action": "transfer_text",
  "selector": "#destination-field",
  "value": "{\"source_tab_handle\":\"SOURCE_APPROVED_TAB_HANDLE\",\"source_selector\":\"#source-field\"}",
  "operation_id": "copy_visible_text_20261201_01",
  "worker_id": "YOUR_CONNECTED_LOCAL_MAC_WORKER_ID"
}
```

**Move**: use `action="move_text"` with the same arguments and a *new* unique operation ID. The source is cleared only after destination readback and a fresh check that the source value is unchanged. If the second part fails, the result explicitly reports that the destination was written and the source retained; **do not auto-retry a partial move**.

Passwords, hidden fields, OTPs, API key fields and marked private DOM regions are rejected. The agent will not silently grant access to new manually opened tabs. **Transferred text stays inside the local Chrome extension**; the MCP result contains verification status and character count, not the transferred content. The system clipboard is untouched. Independent `existing_tab_snapshot` commands still return user-authorized page text when explicitly requested.

## B. Work with files in one explicitly approved Mac folder

After installing 0.7.34, click the macOS menu bar **Browser Core → 📁 Создать папку обмена Browser Core**. This creates a private `~/Documents/BrowserCore Exchange` directory and grants the agent access to **that directory only**. Alternatively use **📁 Разрешить другую папку…** and choose a specific owned folder in Finder. Home, entire Downloads/Desktop/Documents, Library/system directories, symlink traversal, hidden paths and credential extensions are blocked. The local folder grant can be revoked at any time using **Отозвать доступ к папке**, without deleting the user's files.

File actions use the **same existing-tab MCP action interface**: supply one currently approved `tab_handle`, `action` below, `value` containing a JSON object, and an `operation_id` for every mutating action. File operations run on the Mac; the general ChatGPT MCP server receives only the file operation arguments and the resulting safe receipt (except `file_read`, which intentionally returns requested text to ChatGPT).

| Action | JSON in `value` | Limit |
|---|---|---|
| `file_status` | `{}` | Directory permission status, no content |
| `file_list` | `{"path":""}` | Up to 80 visible allowed entries |
| `file_read` | `{"path":"notes.txt"}` | UTF-8 text up to 64 KiB returned to the assistant |
| `file_write` | `{"path":"draft.md","text":"Hello"}` | Create only, no overwrite, 128 KiB |
| `file_copy` | `{"source":"draft.md","destination":"backup.md"}` | No overwrite, up to 128 MiB |
| `file_move` | `{"source":"backup.md","destination":"archive.md"}` | No overwrite, same filesystem, up to 2 GiB |
| `file_save_tab` | `{"path":"page.txt"}` | Save an approved tab's visible text snapshot to a new file (12k characters) |
| `file_upload` | `{"path":"report.pdf"}` and `selector="input[type=file]"` | Select a local file in one approved site's input, up to 256 KiB |

**Upload scope:** Browser Core verifies that the file appears in the HTML `input[type=file]` control. This is **not** proof the website actually uploaded, published or accepted it. A site may initiate upload on change; respect the user's authorized workflow. For larger files (including most videos), the site file picker must still be used manually; no broad access to Downloads or Chrome debugger is silently enabled.

**Supported file formats:** Text reading/writing includes TXT, Markdown, CSV, TSV, JSON, XML, YAML, SRT, VTT, HTML, CSS, JS and Python source (size-limited). PDF, DOCX, XLSX, PPTX, common images, audio, video and ZIP can be listed, copied, moved and (when small enough) put into a site file input, but their contents are **not parsed or converted**. No arbitrary deletion command is provided. A successful `file_move` removes the source pathname as an expected part of moving the file.

Every mutating operation must have a unique ID for duplicate protection; unknown outcomes are never automatically retried. File contents are not stored in logs or operation receipts.

## C. Visible work and tab colors

The 0.7.34 extension carries the previous foreground change: agent-created tabs open as active Chrome tabs and bring their Chrome window to the front. The extension also offers a global **🎨 Цветные вкладки Browser Core** toggle. Once the owner grants Chrome's optional `tabGroups` permission, **only tabs explicitly created by the agent** join the teal/cyan `🤖 Browser Core` group. Ordinary manually opened user tabs are not recolored or silently added.

## Validation and release boundary

**Passed in staging:** 232 Python tests, 143 JavaScript tests across 11 suites, 8 local Chromium cross-tab/file-input DOM checks, packaging SHA-256 audits on both mirrors, simulated update/rollback, local filesystem scope, overwrite, symlink, invalid path, credential-field and no-content-in-dashboard tests.

**Not yet verified:** first live Mac 0.7.34 install, actual Finder folder picker, full copy/move of private real user data, site-specific large uploads or end-to-end remote MCP calls after upgrade. The already-running Mac 0.7.32 was not modified.

The signed v3 automatic-update feed continues to point to **0.7.27-beta**. The private source code is maintained in isolated staging branch `staging/crosswindow-files-0734`, latest commit `f6fdbd1`; this public GitHub repository contains release documentation, not the private codebase.

Other limitations: [Mac isolated Playwright incident](mac-isolated-playwright-incident-20261201.md) · [Privacy-safe diagnostics](privacy-safe-diagnostics-20261201-staging.md).
