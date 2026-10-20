# Privacy Policy — Reqorder

_Last updated: 2026-10-21_

Reqorder ("the extension") is a developer tool that captures the
fetch and XMLHttpRequest traffic of browser tabs the user explicitly opts into,
so the user can inspect, diff, and export those captures.

## Data the extension handles

When the user turns recording on for a tab, the extension captures, for each
request issued by that tab:

- the request URL, method, and timing;
- the request headers and request body;
- the response status, headers, and response body;
- the referring page URL.

Optionally — and only when the user ticks "Capture extra info" in the popup —
the extension additionally observes Cookie and Set-Cookie headers via the
`chrome.webRequest` API and stores them alongside the captured request. This
option is off by default.

## Where the data is stored

Captured data is stored locally in the browser's IndexedDB on the user's
device. Request-editor drafts are kept locally in the history tab's session
storage; settings are kept in browser extension storage. File-upload bytes
remain in memory and are not included in saved history or exports.

When the user sends a new request, replays a request, or sends a next LLM turn,
the extension sends the configured URL, headers, body, and selected files to
the endpoint chosen by the user. Browser cookie rules may apply to these
requests. When an LLM request editor has credentials and its JSON body is
visible, it may query that endpoint's models API to populate the model menu.
Model queries send the configured authentication and applicable headers to
that endpoint, omit cookies, and do not follow redirects. Model lists are
cached in memory for the open editor.

There are no analytics, telemetry, or background uploads to a Reqorder
service. Exported files and clipboard copies are created at the user's
request. Export settings control whether sensitive headers are masked.

The data remains until the user deletes it via the extension's history page or
clears the browser's site data for the extension.

## Permissions

The extension requests the minimum permissions required to operate. Each is
used solely for the feature described:

- `tabs` — associate captures with the originating tab and update the toolbar
  badge per-tab.
- `scripting` — inject the page-level fetch/XHR interceptor when the user
  turns recording on.
- `storage`, `unlimitedStorage` — persist captures and preferences in IndexedDB
  on the user's device.
- `downloads` — export captures as a ZIP file when the user clicks Export.
- `clipboardWrite` — copy URL / cURL / PowerShell / fetch snippets to the
  clipboard from the request detail menu.
- `webRequest` — only when the user opts in via "Capture extra info": observe
  outgoing requests so that Cookie / Set-Cookie headers (which the fetch / XHR
  APIs hide from JavaScript) can be merged into the captured record. The
  extension never blocks or modifies requests.
- host permissions `<all_urls>` — the user can choose to record any page,
  so the interceptor must be injectable into any URL the user explicitly opts
  in to. These permissions also allow the history editor to send requests
  and query model lists at the endpoints the user configures. Page recording
  is only enabled when the user turns it on.

## What the extension does not do

- It does not upload captures to a Reqorder server. User-initiated sends,
  replays, exports, clipboard copies, and configured model-list queries are
  the visible data-transfer features described above.
- It does not include any analytics, telemetry, or tracking.
- It does not sell or share user data.
- It does not block, modify, or redirect any network request.
- It does not use captured data for purposes beyond the inspection, diff,
  export, reuse and request-sending features the user can see in the UI.

## Contact

Questions or concerns: ryan.tian.cn@gmail.com
