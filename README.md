# Biltum

## Managed installation

Claude's user-installed marketplace flow is available on paid personal and Team accounts, subject to organization policy. Add `RenoFriend/biltum-plugins` through Claude's Add marketplace flow and install Biltum. Previously uploaded ZIPs do not automatically become marketplace installations. Verify the managed copy before disabling a duplicate ZIP; preserve working Biltum and JobTread connections.

Team-wide distribution is a separate owner-controlled workflow. Organization GitHub sync requires a private/internal repository; this public repository is not that organization source. Owners can use Claude's supported central upload/update path instead. Individual marketplace installation and organization-wide sync must not be treated as the same feature.

For a GitHub marketplace you personally added, turn on **Sync automatically** in its marketplace controls, or use **Check for updates** to request a sync. Claude documents that installed plugins receive the new version on your account after the source syncs, without accepting each update. After syncing, start a fresh chat or task and verify the installed version and Skill content. See [Claude's plugin update instructions](https://claude.com/docs/plugins/overview#manage-installed-plugins).

No fixed refresh interval is documented. Organization-managed marketplaces have separate settings. Personal and Team automatic refresh still require a real two-version acceptance test for Biltum.

Bring your saved Biltum job into Claude or ChatGPT without attaching Job Files. Find a job, read its scan narration, measurements, photos and documents, and consult its saved Company Profile. Ask to save a scope correction as a job note or rename a scan. Original capture evidence stays intact.

Connect Biltum and sign in through JobTread using your existing Biltum account. Then ask, for example, “Summarize the Biltum scans for job #66” or “Save a note on that job: keep the existing vanity.” Update actions require Biltum update access and your existing job permissions.

Follow [the current setup guide](https://mcp.biltum.com/) for your Claude account. Use `https://mcp.biltum.com/mcp`. Adding the connector may open Biltum sign-in automatically; otherwise choose Biltum → Connect in your own Connectors list. On Claude Team, a workspace owner adds the connector once, then each person signs in individually. Organization “Set up auto-connect” is not required; OAuth automatic registration is a different setting. Keep an existing working Biltum connection.

On supported accounts, the connector also provides workflow Skills. Availability depends on Claude’s beta, client and workspace settings; Team owners may need to enable connector-delivered Skills. The plugin ZIP is a separate way to install the bundled Skills in supported Claude clients. A ZIP does not bypass organization connector access or approval policies.

For budget writing, also connect JobTread's official connector. Ask to write the budget for the exact job using its Biltum scans. Biltum supplies the saved job evidence and the same budget and measurement-report instructions used in Job Files. The separate JobTread connector performs authorized budget changes and reads back their result. The workflow includes the measurement report when the chat has working file-generation tools.

With the updated Biltum walkthrough app, say “Use Quick Scan Kitchen to write the budget for JobTread job #123.” Claude resolves the exact source and destination, connects the Quick Scan for ongoing photo/floor-plan syncing, and uses its saved walkthroughs and budget exclusions. Duplicate names or a missing destination require clarification. A different existing destination requires confirmation; a retry must keep its original selection. Existing budgets must be checked before changes.

You can also say “Connect Quick Scan Kitchen to job #123” or “Unlink Quick Scan Kitchen.” The named skills are `/link-quick-scan`, `/unlink-quick-scan`, and `/job-budget`; ordinary requests can load them automatically. Unlink returns the original walkthroughs and their later additions to Quick Scans, keeps already delivered JobTread files/budgets, and stops future sync to the old job. A connection or queued upload is not a completed delivery. Older saved Quick Scans remain supported. A current, explicit budget request chooses the destination after live company/job verification; exporting Job Files does not require a link.

Current authorized customer consultations are read separately from scan files, so their own permissions and deletion state remain effective. Recording times are used when the saved source supplies them; unknown chronology is disclosed. Where supported, original Apple text-model heights/elevations are matched to the saved numerical plan and supplied as optional JSON evidence. Unmatched objects, unsupported models and original video playback remain unavailable; saved images/frames can be read instead. Unsupported files are reported rather than treated as inspected.

The connector sends the requested job evidence and tool results to the chat provider you connect. Its encrypted server state holds the account session used to enforce your current Biltum permissions. Account credentials and private storage access keys are never included in this plugin package or tool results. Disconnect the connection to revoke its Biltum credentials.

## Help in chat

Ask Biltum how to capture a job, use Quick Scans, export Job Files, or set up Claude and JobTread. The bundled biltum-help Skill explains product use and Team approval settings without starting job work. For a job request, Claude should acknowledge the requested action and supplied sources/destination, then report the evidence it actually finds and any missing or unread files. CSV/read-only requests stay in the chat.

## Updates

Release 0.4.62 packages the exact five Skills served by hosted connector 0.4.62, including Biltum write rules 0.4.25. Claude can begin supported provisional drafting and pricing from readable selected evidence while other inputs arrive, show a read-only CSV or table, and recheck the same request within a one-hour/twelve-check bound. JobTread writes still require accepted evidence and the user's authorization. This update preserves connector endpoints, access grants and personal approval settings.

Before calling a release available to users, verify the hosted server, published package, and an actually refreshed Claude installation. Confirm the installed job-budget Skill contains rules 0.4.25 and permits supported provisional drafting while preparation is pending or failed. For an existing GitHub marketplace installation, use **Check for updates** and enable **Sync automatically** where available. Verify the new installed version and actual Skill text, then use a fresh chat. A manually uploaded ZIP must be replaced through its supported update flow; it cannot receive GitHub updates. Organization-managed installations need their owner's update or sync. Preserve working connections and permissions throughout.

Hosted connector fixes reach subsequent tool calls. An uploaded ZIP keeps the Skills packaged when it was installed; server updates do not rewrite that copy. Already-open chats can retain earlier context, so use a fresh chat after updating.

Marketplace and organization-managed installations have their own update controls and policies. Verify the installed version and current Skill content after an update; automatic refresh has not yet been qualified for both personal and Team accounts. Keep working connections while changing the installation source.

Public directory review and publication are pending. Scheduled automatic budgeting is a future feature.

Support: mitch@biltum.com

Privacy: https://biltum.com/privacy-policy

Terms: https://biltum.com/terms-of-service
