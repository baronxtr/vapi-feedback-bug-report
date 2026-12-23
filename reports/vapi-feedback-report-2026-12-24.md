# vAPI Feedback Challenge — Bug Report

Device/client: Desktop web browser, task page https://api.vapinetwork.ai/tasks/8b13b9cc-d8d5-4ddf-82f3-a0a014cbfc6e, viewed 2026-12-24 WIB.

## Bug 1: Deadline shown inconsistently on the same task
Steps: Open the task page and read the description, then the Details panel.
Expected: One consistent deadline.
Actual: The description says "Submit by January 5, 2027 at 23:59 UTC", while the Details panel shows "Deadline Jan 6, 2027, 12:00 AM UTC". These differ by one minute and by calendar day, which matters for last-minute on-chain entries that need confirmation before close.
Suggested improvement: Render both from a single source of truth and show the deadline in the viewer's local timezone as well as UTC.

## Bug 2: Submissions list exposes raw wallet addresses with no report context
Steps: Scroll to Submissions (166) on the task page.
Expected: Entrants can see whether a similar report already exists, since the rules say duplicates are judged by clearest reproduction.
Actual: The list shows only raw wallet addresses, no titles, links, or timestamps, so a new entrant cannot check for duplicates before writing a report.
Suggested improvement: Show each submission's report title/link and submission time, or at least a searchable list of report titles, so duplicate effort is avoided.

## Bug 3: Questions section never finishes loading
Steps: Open the task page and scroll to Questions.
Expected: Questions load or an empty state is shown.
Actual: It stays on "Loading questions…" with no error or retry, so entrants cannot tell whether clarifications exist.
Suggested improvement: Add a timeout with an error state and retry button, and cache the questions response.

## Suggested improvement (general)
Add a pre-submit checklist on the task page (report link accessible, redacted, wallet is the vAPI ID account wallet, "Put entry on chain" selected) because the entry flow mixes an off-chain report link with an on-chain confirmation, which is easy to get wrong.
