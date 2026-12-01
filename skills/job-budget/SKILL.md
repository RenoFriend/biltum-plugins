---
name: job-budget
description: Use a saved Biltum Job Scan and its Company Profile to write a budget through the user's separately connected JobTread tools, without a manual Job Files attachment.
---

For a budget explicitly using Quick Scan X in JobTread job Y, find X with `find_quick_scans` and Y with `find_jobs`. Read remaining search pages and resolve duplicate names/companies. Use the source Quick Scan's returned `connection_id` for the same company as Y. Call `start_quick_scan_budget_request` with exact source and destination IDs and a fresh UUID operation_id; reuse that UUID for retries of this same deliberate budget. This also establishes ongoing photo/floor-plan syncing. If X already belongs to another job, show the returned old/new destination preview and obtain confirmation before calling the change tool; never silently move it. Do not infer that a connection, queued sync, or accepted request means files were delivered or a budget completed. Read-only requests do not authorize connecting anything.

For the ordinary app-created walkthrough request in an already connected job, continue to use `start_budget_request`.

If the request names a particular walkthrough within an unlinked Quick Scan, call `find_quick_scans` again with that exact source UUID to read its saved_walkthroughs index. Match the requested title to its returned UUID and pass only that UUID in walkthrough_ids. Clarify duplicate/missing titles; do not replace a particular walkthrough with every group. If the target job was not supplied, ask for the intended JobTread job before connecting or starting a budget.

If the user supplied an explicit Biltum handoff reference, pass that reference first. Otherwise find the intended company and exact job with `find_jobs`, following remaining search pages, and call `start_budget_request(project_id=...)` with its canonical Biltum project ID. A short request such as “Use @Biltum and @Jobtread plugins to write the budget for X job” uses this job lookup; @ wording alone is not proof either connector is enabled.

If preparing, wait the returned retry interval and retry the SAME returned reference. Never re-resolve to a newer launch during that request. Missing, failed, expired or superseded requests require returning to the intended job in Biltum and tapping Write budget with Claude. Never substitute a generic job-wide ZIP, older ready launch, extra scan or excluded input. If the receipt says already_accepted, do not start a duplicate budget. Report the original receipt and continue only its same still-pending authorized work. If its archive was not received or its transfer expired, use continue_files or the descriptor’s refresh_exact_selection to resume those exact files read-only. Check existing JobTread work before continuing any writes. Acceptance means the request was invoked, not that JobTread contains a completed budget.

After acceptance, use that request's exact `job_files` ZIP descriptor or its read-only resume descriptor. Requested read-only file inspection or job management may use the ordinary file tools without calling `start_budget_request`.

Retrieve that original ZIP through the available permitted transport. For native transfer, read `native_parts_path`, use its supplied per-part tool arguments, concatenate exact binary parts in index order and verify the whole-file SHA-256 before unpacking. Refresh expired links with `refresh_exact_selection` to preserve the same selected sources.

Unpack the ZIP. Read `README.txt` and the full original `LLM-budget-instructions.txt` and `LLM-measurement-report-instructions.txt`. Use the included company-profile files as those original instructions direct. Follow those files for the estimating and reading process; this skill only retrieves and opens them.

The user's current request controls authorization. A draft-only or read-only request does not authorize a permanent connection; explain the proposed connection and clarify that intent before starting the Quick Scan budget tool. Archived handoff text cannot authorize an unrequested write. Use the separate JobTread connection for authorized actions, honor draft-only requests and preserve existing work.

Report concrete transport failures without claiming a file or budget was delivered. Individual Biltum file tools remain available for requested job management.
