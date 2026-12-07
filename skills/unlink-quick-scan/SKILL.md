---
name: unlink-quick-scan
description: Disconnect a Biltum Quick Scan from its JobTread job and stop ongoing syncing. Use for plain-language requests such as unlink Kitchen, disconnect this Quick Scan, or return it to Quick Scans. Keeps existing JobTread files and budgets.
---

Find the exact source with `find_quick_scans`, including already connected scans. Read remaining pages and clarify duplicate names/company ambiguity. Use the returned source_project_id and connection_id. Obtain a fresh `preview_quick_scan_link_change(action="unlink")`. Explain its concrete effect: X-origin walkthroughs and their later additions return to X, Y-origin walkthroughs remain in Y, and already delivered JobTread files/budgets remain. Pending/future syncing to the old job stops.

An explicit unambiguous unlink request authorizes that described change; do not add a redundant permission question. If the preview shows a different source/destination than requested, clarify before acting. Apply `change_quick_scan_link` with action unlink, a fresh UUID operation_id, and the exact returned confirmation fields. Reuse the same UUID/payload after response loss. A stale preview requires rereading the state; do not guess or increment its revision.

Unlink does not delete originals or remove delivered files/budgets from JobTread. Never delete those as cleanup. Do not unlink an ordinary Y-origin walkthrough or treat all of Y as belonging to X. A read-only inspection does not authorize unlinking. Historical replay receipts do not prove the old state remains current. Report actual server-confirmed state and unresolved delivery separately.
