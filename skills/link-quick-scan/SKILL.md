---
name: link-quick-scan
description: Connect or move a saved Biltum Quick Scan to a JobTread job for ongoing photo and floor-plan syncing. Use for plain-language requests such as connect Kitchen to job 123, link this Quick Scan, or move a Quick Scan to another job. This skill does not write a budget.
---

For an explicit connect request, find the original source with `find_quick_scans` (it includes already connected sources) and the exact destination with `find_jobs`. Read remaining pages; clarify ambiguous names or companies. Use returned IDs and the source's company connection, never guessed identifiers. Biltum and official JobTread must have the intended account/company access; @ text alone does not enable a connector.

Call `link_quick_scan` using one fresh UUID operation_id per intended connection, reused unchanged on retry. An unlinked source or same-target retry can connect without another redundant question. A different existing destination requires the fresh verified preview and user confirmation of old/new destinations, then `change_quick_scan_link` with the exact preview confirmation and a fresh operation UUID. Do not guess revisions or apply a stale preview. Read-only requests never authorize a connection.

The app shows the same intact X-origin walkthroughs under Y and hides X from unlinked Quick Scans; originals, IDs and X's original title remain. Future additions follow the fixed walkthrough origin. Report connection success separately from queue/delivery state. Queued is not delivered. Never claim all photos were uploaded without destination receipts. Linking never authorizes a budget rewrite.

After response loss, retry the exact operation/payload. A replay is a historical receipt; if is_current_binding is false, read the current state and do not silently reactivate its former destination. Preserve existing budgets and already delivered files.
